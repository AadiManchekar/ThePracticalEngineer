# Kafka PR review

Trace each affected topic from producer to deployed topic configuration to every consumer. Treat missing producer or deployment evidence as unverified, not as a defect. For CNX topics, partition counts, MM2 mirroring and replication, also read [Kafka provisioning](kafka-provisioning.md).

---

## Per-topic checklist

For each incoming topic, fill in: stream/table/global/manual lookup/request role, whether it is joined (explicit or implicit), key and the producer code that sets it, partitioner, compaction, replay behavior, resolved partition count per cluster, and tombstone handling. Mark anything not verified.

---

## Checks

- **Entry point:** Start at the binding, function bean, `Topology`, consumer or `KafkaTemplate` sender. Confirm the default topic name against the real consumer's configuration before calling it wrong.
- **Key:** Read the key at the actual send site (`selectKey`, `Produced.with`, `ProducerRecord`, `KafkaTemplate.send`, Sarama `msg.Key`). Never infer an incoming key from consumer-side rekeying, which describes a different downstream topic. Flag drift when deterministic IDs are built from different raw strings (for example canonical UUID vs raw proto string).
- **Partitioner:** Do not write "no custom partitioner" unless `partitioner.class`, `StreamPartitioner`, `Murmur`, `DefaultPartitioner` and `*Partitioner*` were searched on the exact producer path. Matching class name and partition count are not enough. Compare hash function, constructor seed, key bytes and explicit partitions. A private copy of the same class with a different seed is not co-partitioned.
- **Implicit joins:** Every co-consumed topic must agree on key domain, partitioner and per-cluster partition count. Mixing mirrored (Central) and natively provisioned topics cannot be proven equal statically; warn.
- **Record contract:** Check that deployed readers can decode new records and upgraded readers can replay retained data.
- **Key or partition changes:** Increasing partitions can send a key's next update or tombstone to a different partition than its old value, and compaction cannot reconcile copies across partitions. Before recommending a rekey of a shared topic, list every consumer across the org, including ones that replay from offset 0 under a random group. If safety cannot be verified, prefer dual-publish: keep the old topic and key, add a new topic or compacted view with the new key.
- **Topic ownership:** Topics (except Streams changelogs) should be created only through the provisioning repos. Ignore other definitions when computing partitions and flag them. A local provisioning file nothing reads is a cleanup finding, unless its semantics (for example `delete` vs `compact`) contradict the authoritative manifest, which stays live-severity. A companion provisioning PR confirmed by the owner counts as evidence even if unmerged.
- **Manifest provenance:** Confirm `deployments/` is committed on the tracked remote branch, for example `git ls-tree -r --name-only origin/<branch> -- deployments`. Uncommitted local manifests are not deployed configuration.
- **Unverified semantics:** A field meaning taken only from a `.proto` comment or variable name is unverified until confirmed in the code that builds or maps it. Do not call a service "legacy" or low priority without owner confirmation.
- **Sibling conventions:** If every sibling service does it the same way, mention the convention with the finding and leave acceptance to the reviewers.

---

## Retention, compaction and deletes

For each compacted topic (`compact` or `compact,delete`), record and check:

- `cleanup.policy`: a state or reference topic that must keep the latest value per key should not carry `delete`, which can drop a key once it ages out.
- `delete.retention.ms`: independent of `retention.ms`. If shorter than the slowest consumer's lag or restart window, a reader can restore without ever seeing the delete.
- `segment.ms` and `segment.bytes`: only rolled segments are compacted, so large values delay compaction and tombstone removal.
- `min.compaction.lag.ms` and `max.compaction.lag.ms`: must not contradict the replay design.
- `min.cleanable.dirty.ratio`: a high ratio with low write volume leaves stale keys longer than assumed.
- A compact-only topic that also sets `retention.ms` is inert now but destructive if `delete` is added later. Compare with sibling compacted topics.
- A compacted topic whose partition count varies across capacity tiers is a resize risk: keys are pinned by hash, compaction is per partition, so a tier change can strand stale values and lose deletes. Compacted topics should hold one fixed partition count.
- Match retention to the required replay history. A short-retention, non-compacted topic must not be the only rebuild source for "current state" data.

---

## Replay

- Distinguish restart from rebuild. A group resumes at valid committed offsets. `auto.offset.reset` applies only when offsets are missing or invalid, so a fresh group on `latest` skips the existing snapshot of a compacted topic. Check per-source overrides such as `addSource(AutoOffsetReset.X, ...)` and `withOffsetResetPolicy(...)`.
- Document the application id or consumer group and what forces a rebuild (reset, new application id, group-version bump, partition-count input, backfill).
- Plain in-memory maps filled by side-effect consumers do not rebuild after a normal restart and do not scale. Flag them.

---

## Tombstones

Trace a keyed null value through input handling, rekeying and every output topic. Flag filters such as `value != null` placed before a rekey or sink. When one input feeds several outputs for the same entity, the tombstone must reach each of them.

---

## Delivery

Trace send failures, acknowledgments, retries and offset commits. Check what happens if processing stops between a durable write and a commit, how retries avoid duplicates, and whether failed records can be skipped.

---

## Findings

Report each as `Tn - Severity: title` with what goes wrong, evidence, and suggested fix. When re-validating, use `FIXED`, `RETRACTED`, `DOWNGRADED` or `RAISED`, `RE-VALIDATED OPEN`, or `CLOSED / MOOT` (with the superseding finding), and put a compact status table at the top of the refresh.
