# Kafka Streams PR review

---

Start at the bound Spring function, `StreamsBuilder` or Processor API entry point. Trace each changed input through branches, stores and sinks. Include manual lookups as implicit joins.

- **Locality:** For partitioned primary-key joins and shared task-local stores, prove matching keys reach the same task. `selectKey()` changes the logical key but does not move records before `process()`. Check the built topology for actual repartitioning. One instance can still own multiple isolated tasks.
- **Join timing:** A stream-table join emits on stream records; a later table update does not repair an earlier miss. Check both arrival orders. A `GlobalKTable` removes the co-partitioning requirement, not the risk of stale lookups. Do not assume sibling branches run in a required order.
- **Time:** Check timestamp extraction, join windows, grace and store retention against late events. For punctuators and suppressed results, verify what advances time when input goes idle. Wall-clock time alone does not advance stream time.
- **Deletes:** Follow an insert, update and tombstone through filters, aggregates and every derived key. Verify old rows disappear when a record changes key or stops matching a branch.
- **Recovery:** Compare `application.id`, store names, serializers and internal topics across upgrades. Verify restoration from changelogs or source replay after losing local state. Check deployed `state.dir` mounts and readiness while required stores restore or move.
- **Transactions:** Kafka Streams exactly-once processing covers participating Kafka outputs, state and offsets. Separate `KafkaTemplate` sends, database writes and HTTP calls need their own replay guarantees. Trace a failure after the side effect but before commit.
- **Verification:** Use `TopologyTestDriver` for record order, timestamps, deletes and resulting state. Use broker-backed tests for multi-partition routing, rebalances, transactions and restart recovery.
