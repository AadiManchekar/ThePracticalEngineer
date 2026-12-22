# Kafka PR review

---

Trace each affected topic from the producer through the deployed topic configuration to its consumers. Treat missing producer or deployment evidence as unverified, not a defect.

- **Topic resolution:** Match bindings and environment overrides to the active provisioning manifests. For mirrored topics, confirm the source cluster, replication direction and destination name.
- **Record contract:** Verify the key at the actual send site, not after consumer rekeying. Check that deployed readers can decode new records and upgraded readers can replay retained data.
- **Partitioning:** Where ordering or joins depend on placement, compare key normalization, serialized bytes, explicit partitions, hash algorithm and seed, and resolved partition counts per cluster. Matching class names alone prove nothing.
- **Key or partition changes:** Check existing consumers and historical records. Increasing partitions can route a key's next update or deletion away from its old partition. Compaction cannot reconcile copies across partitions. Verify migration or backfill before assuming a clean cutover.
- **Retention and deletes:** Match `cleanup.policy` and retention to the required replay history. Trace a keyed null value (tombstone) through every affected output. Check whether lagging readers can miss deletes after `delete.retention.ms`.
- **Replay:** Distinguish restart from rebuild. A group resumes at valid committed offsets; `auto.offset.reset` applies when offsets are missing or invalid. A fresh group using `latest` can skip the existing snapshot on a compacted topic.
- **Delivery:** Trace send failures, acknowledgments, retries and offset commits. Check what happens if processing stops between a durable write and a commit. Verify duplicate handling on retry and whether failed records can be skipped.
