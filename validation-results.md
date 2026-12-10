# Validation evidence

This document separates recorded execution evidence from tests that were run individually.

## Recorded 15-stage pipeline runs

The uploaded recovery notebook contains two completed master pipeline outputs. Both show 15 successful stages and all five Gold validation checks passing.

| Run | Master run ID | Batch ID | Stages |
|---|---|---|---:|
| Run 1 | `b0cf6bdc-9ecc-4e5b-846d-6c3b435340a3` | `36dc1e3c-fe34-4d6b-8bb5-87febea781a8` | 15 |
| Run 2 | `64c569bb-df20-454e-8b11-5781ca146f8d` | `49d71a96-ddad-4e77-acd8-3cfdae755027` | 15 |

Recorded outputs:

| Table | Rows |
|---|---:|
| `workspace.gold.dim_customer` | 10 |
| `workspace.gold.dim_product` | 6 |
| `workspace.gold.fact_order_items` | 10 |
| `workspace.gold.gold_daily_sales` | 2 |
| `workspace.gold.gold_product_sales` | 6 |
| `workspace.gold.gold_customer_sales` | 7 |

Recorded fact revenue and all aggregate revenue totals were `268900.0`.

Gold checks recorded as `PASS`:
- `duplicate_facts`
- `invalid_customer_keys`
- `invalid_product_keys`
- `revenue_reconciliation`
- `gold_tables_non_empty`

**Qualification:** The stored full-pipeline outputs predate some later notebook cells containing the final incremental Silver and CDC-ledger function definitions. Therefore, they are historical run evidence, not proof that the exact consolidated GitHub source has passed a fresh end-to-end run. Re-run the consolidated source in Databricks before describing that exact source revision as fully regression-tested.

## Individually validated incremental processing

The project work log records the following tests:

- Bronze customers/products/orders/order_items: 8 / 6 / 10 / 11 rows; zero null hashes and zero duplicate business keys.
- Silver customers/products/orders/order_items: 8 / 6 / 10 / 11 valid rows; zero quarantine rows in the demo dataset.
- Re-running unchanged Silver inputs returned zero new/changed rows.
- A simulated customer city change was detected and then restored.
- A simulated product parent-hash change caused order items `1`, `5`, and `11` to be reprocessed; the original product hash was restored afterward.
- A controlled failure test logged `FAILED` and propagated `TEST_FAILURE_RECOVERY`. This validates failure logging/exception propagation, not automatic retry or restart.

## Latest SCD2 integrity check

The latest user-provided validation output showed:

| Check | Result |
|---|---:|
| Dimension rows | 10 |
| Current rows | 8 |
| Historical rows | 2 |
| Customers with more than one current row | 0 |
| CDC ledger rows | 2 `APPLIED` |
| Historical events without assigned keys | 0 |

A retry of the two historical events returned:
- Events examined: 2
- Events applied: 0
- Events skipped: 2
- Dimension records: 10

These checks confirm idempotent handling of those two already-applied sample events.
