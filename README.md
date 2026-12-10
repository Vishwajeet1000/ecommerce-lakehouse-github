# E-Commerce Lakehouse on Databricks

An end-to-end batch lakehouse portfolio project built with **Databricks, PySpark, Delta Lake, and Unity Catalog**. It demonstrates incremental ingestion, data-quality quarantine, a Medallion architecture, customer CDC processing, SCD Type 2 history, Gold facts/aggregations, and pipeline audit logging.

> **Project status:** Portfolio release. Core transformations and the recorded demo pipeline runs are documented below. The consolidated GitHub source still requires a fresh end-to-end execution in the target Databricks workspace before it should be treated as a verified deployment artifact.

## Architecture

```mermaid
flowchart LR
    A["CSV source files<br/>Unity Catalog Volume"] --> B["Bronze<br/>Delta tables"]
    B --> C["Silver<br/>Incremental transforms"]
    C --> D["Quarantine<br/>Invalid records"]
    C --> E["Gold<br/>Dimensions and facts"]
    F["Customer change events"] --> G["CDC event ledger"]
    F --> H["Customer SCD Type 2"]
    H --> E
    E --> I["Gold sales aggregates"]
    J["Pipeline orchestrator"] --> B
    J --> C
    J --> H
    J --> E
    J --> K["Pipeline audit"]
```

See [`docs/architecture.md`](docs/architecture.md) for the layer responsibilities and table map.

## Technology

- Databricks Free Edition-compatible notebook workflow
- Apache Spark / PySpark
- Delta Lake `MERGE`
- Unity Catalog schemas and Volumes
- Python
- Power BI is a planned downstream integration, not part of this release

## Implemented capabilities

### Bronze
- Reads CSV files from a Unity Catalog Volume.
- Validates primary keys and rejects null or duplicate source keys.
- Computes SHA-256 hashes from business columns.
- Uses Delta `MERGE` to insert new rows and update changed rows.
- Preserves ingestion metadata including source file, timestamp, batch ID, and source system.

### Silver
- Detects new or changed records by comparing business keys and hashes.
- Standardizes customer, product, and order attributes.
- Applies entity-specific validation rules.
- Separates valid rows from quarantined rows.
- Upserts changed records into Silver and removes records from the opposite valid/quarantine table.
- Tracks parent order/product hashes for order items so changes to an existing parent can trigger dependent item reprocessing.

### Gold
- Builds a product dimension.
- Builds an order-item fact table with a temporal join to the customer SCD2 dimension.
- Produces daily, product, and customer sales aggregates.
- Validates duplicate facts, surrogate-key references, non-empty outputs, and revenue reconciliation.

### CDC / SCD Type 2
- Uses deterministic event IDs and a Delta event ledger.
- Stores assigned customer surrogate keys in the ledger.
- Uses `PENDING`, `APPLIED`, and `FAILED` ledger states.
- Expires the previous current row and inserts the new version in one Delta `MERGE` against the customer dimension.
- Skips previously applied events on retry.

### Orchestration and audit
- Runs 15 named pipeline stages.
- Generates a run ID and batch ID per execution.
- Logs stage start, success, and failure to a Delta audit table.
- Propagates stage exceptions to the caller.

## Repository layout

```text
ecommerce-lakehouse/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── ecommerce_lakehouse_pipeline.py
├── docs/
│   ├── architecture.md
│   ├── setup.md
│   ├── validation-results.md
│   └── known-limitations.md
└── tests/
    └── validation_queries.sql
```

## Databricks setup

1. Create or select the Unity Catalog catalog and schemas used in the configuration:
   - `workspace.bronze`
   - `workspace.silver`
   - `workspace.gold`
2. Upload the four CSV entity folders to the Volume path:
   `/Volumes/workspace/ecommerce_lakehouse/source_files/`
   - `customers/`
   - `products/`
   - `orders/`
   - `order_items/`
3. Ensure the Silver valid/quarantine tables and Gold target tables exist. The current transformation functions use their schemas as target contracts. The CDC source table `workspace.gold.customer_change_events` and SCD2 dimension `workspace.gold.dim_customer` must also exist.
4. Import [`notebooks/ecommerce_lakehouse_pipeline.py`](notebooks/ecommerce_lakehouse_pipeline.py) into Databricks as a source notebook.
5. Review the catalog, schema, and Volume settings at the top of the notebook.
6. Run the definition cells.
7. Execute these commands explicitly, in order:

```python
initialize_metadata_tables()
preflight_pipeline()
run_master_pipeline_scd2()
```

`initialize_metadata_tables()` creates the audit V2 and CDC ledger tables if missing, and adds the assigned-key column if needed. It does not create the business Silver/Gold tables or load source data.

For a clean workspace, the initial customer dimension and change-event source must be seeded before the pipeline can run. The demo event examples used by this project are documented in [`docs/setup.md`](docs/setup.md).

**Important:** Do not run an older Type 1 `build_dim_customer()` implementation over the SCD2 dimension. It is intentionally excluded from the consolidated source.

## Recorded demo results

The uploaded notebook records two successful 15-stage pipeline runs. The recorded Gold results were:

| Output | Rows |
|---|---:|
| `dim_customer` | 10 |
| `dim_product` | 6 |
| `fact_order_items` | 10 |
| `gold_daily_sales` | 2 |
| `gold_product_sales` | 6 |
| `gold_customer_sales` | 7 |

- Fact revenue: **268,900**
- Daily, product, and customer aggregate revenue each reconciled to **268,900**.
- Recorded Gold checks: duplicate facts, invalid customer keys, invalid product keys, revenue reconciliation, and non-empty Gold tables all passed.
- The latest SCD2 integrity check showed 10 dimension rows, 8 current rows, 2 historical rows, and no customer with multiple current rows.
- The CDC retry check examined 2 events, applied 0 new events, skipped 2 already-applied events, and retained 10 dimension rows.

See [`docs/validation-results.md`](docs/validation-results.md) for the distinction between historical run evidence and tests of the latest individual transformations.

## Known limitations

This is a portfolio-scale batch implementation, not a production-certified platform. In particular:

- Source deletes are not propagated to Bronze or Silver.
- Silver valid and quarantine writes are separate Delta transactions.
- CDC events are collected to the driver and are intended for small demo batches.
- The 28-bit event-hash-derived surrogate key has a limited key space; collision checks reduce risk but do not make it suitable for high-volume production key allocation.
- The CDC processor assumes a single active writer. It does not provide a distributed lock for concurrent processors.
- Backdated/out-of-order events are rejected; historical interval restitching is not implemented.
- CDC recovery currently identifies an already-created version using customer ID, new city, and effective date; the event ID is not stored on the dimension row.
- Gold fact and aggregate tables are rebuilt with overwrite operations.
- Some global ranking windows have no partition and produce Spark performance warnings on larger data.
- Automated retry/resume, CI/CD deployment, and Power BI integration are future work.

See [`docs/known-limitations.md`](docs/known-limitations.md).

## Next improvements

1. Add explicit source-delete handling.
2. Persist event IDs on SCD2 dimension versions and strengthen late-event processing.
3. Implement orchestrated retry/checkpoint/resume.
4. Replace demo surrogate-key allocation with a production-safe key service or serialized allocator.
5. Tune global ranking windows and validate at larger scale.
6. Add automated tests and CI/CD.
7. Connect Gold outputs to Power BI.

## License

No license is included yet. Add a license only after deciding how you want others to reuse this project.
