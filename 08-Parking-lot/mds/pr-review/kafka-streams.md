# Kafka Streams

---

- Trace a record's key and serialized form through each grouping or join. Check partition counts and partitioning strategy where inputs must align. Inspect automatic repartitioning before requesting an explicit step.
- Compare application ID, store names, internal topics and stored formats across deployment. Establish whether existing state can be restored or the rollout intentionally rebuilds it.
- Follow null keys and deletion records through the specific operator. A null table value can mean deletion, so filtering it can leave stale state.
- Check timestamp extraction, window end and grace period against stream time. Test a late record after a newer timestamp advances the task, not merely after a wall-clock delay.
- Separate Kafka transaction guarantees from external writes. Check the configured processing mode and actual retry path.

Example: a database insert succeeds before the task commits offsets. A restart can repeat the insert. Replay the same event and check final rows. A stable event key with conflict handling may already prevent duplication. Use a broker-backed check for restart semantics, not just a topology unit test.