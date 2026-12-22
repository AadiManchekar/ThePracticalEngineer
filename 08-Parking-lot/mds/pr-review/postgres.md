# PostgreSQL

---

- Walk the migration against existing rows and concurrent old-version writers. Check defaults, backfill order, constraint validation and rollback compatibility.
- Check the server version and migration runner. `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. Distinguish lock acquisition from time spent rewriting rows.
- Trace joins with zero, one and multiple matches. Check null comparisons, uniqueness rules and stable ordering at page boundaries.
- For concurrent writes, identify the isolation level and the constraint or conditional update enforcing the invariant. Check affected row counts and transaction retry behavior.
- For query cost, compare predicates and ordering with existing indexes and representative plans. Do not infer latency from a sequential scan alone.

Example: adding a required column without a default fails on a populated table. Test the upgrade with one existing row and an old writer. Stage the column, compatible writes and backfill before enforcing the constraint.