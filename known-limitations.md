# Known limitations and engineering trade-offs

This project is a small batch portfolio implementation. The following are not implemented or not proven production-safe.

1. **Source deletes:** Bronze upserts do not propagate deleted source records. Silver also has no source-delete reconciliation.
2. **Cross-table atomicity:** A Silver valid-table MERGE and its quarantine-table MERGE are separate Delta transactions.
3. **CDC batch size:** CDC events are collected to the driver. This is not suitable for a large event stream.
4. **Surrogate key allocation:** New CDC keys use the first seven hexadecimal characters of the event ID (28 bits) and check for collisions. The key space is finite and unsuitable as a high-volume production allocator.
5. **Concurrency:** The processor assumes a single active CDC writer. There is no distributed lock or serialized event coordinator.
6. **Late/out-of-order events:** Events whose effective date is not later than the current version start date are rejected. Historical interval restitching and downstream fact-key correction are not implemented.
7. **Event-to-dimension reconciliation:** Recovery checks for a matching customer ID, new city, and effective start date. The event ID is not persisted on the dimension row, so this is weaker than exact event-ID reconciliation.
8. **Ledger/dimension transaction boundary:** The dimension MERGE is atomic for the dimension table, but the ledger status update is a separate Delta transaction. `PENDING` and reconciliation support recovery but do not create a multi-table transaction.
9. **Gold rebuilds:** The fact and sales aggregate outputs are overwritten on each run; incremental Gold maintenance is not implemented.
10. **Window performance:** Product/customer revenue ranking uses global windows without partitioning, which can cause single-partition performance warnings on larger datasets.
11. **Retry/restart:** The stage runner logs failure and re-raises the exception. Automated retry, checkpointing, and restart-from-failed-stage are not implemented.
12. **CI/CD:** No automated GitHub Actions or Databricks deployment pipeline is included in this release.
13. **Power BI:** Gold tables are prepared for downstream consumption, but a Power BI semantic model/report and refresh integration are not included.
14. **Scale testing:** The demonstrated dataset is small. No large-volume, concurrency, or long-running performance benchmark is included.
