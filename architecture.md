# Architecture

## Logical flow

```mermaid
flowchart TB
    subgraph Source
      CSV["Customers / Products / Orders / Order Items CSV"]
      CDC["Customer change-event feed"]
    end

    subgraph Bronze
      B1["bronze.customers"]
      B2["bronze.products"]
      B3["bronze.orders"]
      B4["bronze.order_items"]
    end

    subgraph Silver
      S1["silver.customers"]
      S2["silver.products"]
      S3["silver.orders"]
      S4["silver.order_items"]
      Q["Entity quarantine tables"]
    end

    subgraph Gold
      CD["gold.dim_customer<br/>SCD Type 2"]
      PD["gold.dim_product"]
      F["gold.fact_order_items"]
      A1["gold.gold_daily_sales"]
      A2["gold.gold_product_sales"]
      A3["gold.gold_customer_sales"]
    end

    LEDGER["gold.customer_cdc_event_ledger"]
    AUDIT["gold.pipeline_audit_v2"]

    CSV --> B1
    CSV --> B2
    CSV --> B3
    CSV --> B4
    B1 --> S1
    B2 --> S2
    B3 --> S3
    B4 --> S4
    S1 --> Q
    S2 --> Q
    S3 --> Q
    S4 --> Q
    CDC --> LEDGER
    CDC --> CD
    S1 --> CD
    S2 --> PD
    S3 --> F
    S4 --> F
    CD --> F
    PD --> F
    F --> A1
    F --> A2
    F --> A3
    AUDIT -. stages .-> B1
```

## Layer responsibilities

| Layer | Responsibility | Processing pattern |
|---|---|---|
| Source | CSV entity files and customer change events | Batch files / event rows |
| Bronze | Preserve source attributes, lineage, batch metadata, and content hash | Delta upsert by business key |
| Silver | Standardize, validate, deduplicate, and isolate invalid records | Incremental hash comparison and Delta upsert |
| Gold | Customer/product dimensions, order-item fact, and sales aggregates | Rebuild / overwrite for selected outputs |
| CDC ledger | Track event identity, processing status, and assigned customer key | Delta `MERGE` |
| Audit | Track pipeline run and stage outcomes | Delta `MERGE` by run, stage, and batch |

## Key design choices

### Content-hash incremental processing

Bronze computes a SHA-256 hash over source business columns. Silver compares `(business_key, record_hash)` to the previously processed valid and quarantine records. An unchanged row is skipped; a changed row is revalidated and upserted.

### Parent dependency tracking

Order items carry a `parent_hash` derived from the referenced order and product hashes. If an existing order or product changes, dependent order items can be selected for reprocessing even when the order-item source row itself is unchanged.

### Customer SCD Type 2

The customer dimension stores:
- `customer_key`
- `customer_id`
- tracked customer attributes
- `effective_start_date`
- `effective_end_date`
- `is_current`

The fact table joins orders to the customer dimension using the order date within the dimension's effective date interval. This preserves the customer version applicable when the order occurred.

### CDC event ledger

The ledger stores the deterministic event ID, event attributes, status, processing timestamp, error text, and assigned customer key. The dimension transition is a single Delta `MERGE`; the ledger status update is a separate Delta transaction. A `PENDING` state and retry reconciliation reduce the risk of duplicate version creation after an interrupted run, but this is not a multi-table atomic transaction.

### Audit

The orchestrator logs `STARTED`, `SUCCESS`, and `FAILED` states per stage. A failed stage is logged and its exception is re-raised. This records failures; it does not by itself implement automatic retry or restart.
