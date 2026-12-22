# Kafka Streams PR review

Start at the bound Spring function, `StreamsBuilder` or Processor API entry point. Trace each changed input through branches, stores and sinks. Treat manual store lookups as implicit joins. Also read [Kafka](kafka.md) for keys, partitioning, compaction and replay.

---

## Topology and locality

- `selectKey()` or `map` to a new key changes only the logical key. Before a plain `process()`, `processValues()` or task-local store lookup it does not repartition. If one branch writes a store and another reads it after a key change, require an explicit `.repartition(...)`, a `GlobalKTable`/`addGlobalStore`, or upstream topics with the same key domain, partitioner and per-cluster partition count. Otherwise lookups miss even with one pod, because several tasks hold separate store instances. Report this separately from output-key correctness.
- A `GlobalKTable` removes the co-partitioning requirement but not stale-lookup risk. Check manual lookups made while a global store is still restoring.
- Do not assume sibling branches run in a required order. Flag a branch that gates on state written by another branch.
- Verify with the built topology (`Topology.describe()`) rather than reading the DSL alone.
- A service that mixes a Streams topology with a plain `KafkaTemplate` or Sarama producer for the same logical entity has guarantees only for the topology path. For each output topic, document whether it is written only inside the topology or also by a side producer, and what ordering or exactly-once boundary is assumed.

---

## Join timing

A stream-table join emits on stream records only, so a later table update does not repair an earlier miss. Check both arrival orders.

---

## Time

Check timestamp extraction, join windows, grace and store retention against late events. For punctuators and suppression, verify what advances time when input is idle. Wall-clock time does not advance stream time.

---

## Punctuators

Record the type (`STREAM_TIME` or `WALL_CLOCK_TIME`) and interval, and what each run scans. Flag a full-store scan on every tick once the store grows beyond test size, a documented scope that differs from the iterator actually used, and run cost not validated at the largest supported scale.

---

## Deletes

Follow insert, update and tombstone through filters, aggregates and every derived key. Old rows must disappear when a record changes key or stops matching a branch. A tombstone must reach every output that represents the same entity.

---

## State and recovery

- Compare `application.id`, store names, serializers and internal topics across upgrades. Changing the application id or group-version input forces a full rebuild from source.
- A persistent store normally restores from its compacted changelog. With a new application id it re-reads the source. A short-retention non-compacted internal topic is not a data-loss risk if the real rebuild source is compacted.
- Schema or format changes to a RocksDB store without an application-id bump need a volume cleanup or migration step. Otherwise a rollback can read incompatible data.
- Check the state directory property the app reads against what the rendered deployment sets (for example `KAFKA_STATE_STORE_DIR` vs `STATE_STORE_DIR`). Nested fallbacks are fine.
- Render the production overlay and check which volume backs the state path. A declared claim or `pvc.yaml` patch is not proof; the mount name at the state path must resolve to the claim. A PVC-backed store needs a `StatefulSet`, not a `Deployment`. If the host `kustomize` differs from team tooling, render in the project container and say where it was rendered.
- Check final replica count from the scale configuration, not only `spec.replicas`. Flag a service limited to one replica by a partitioner or group-id mismatch if scale-out is still allowed.
- Readiness and liveness must cover required stores and external config. A probe that reports ready while stores restore or config loads gives a false restart-safety signal. Prefer evidence that a rolling restart was exercised.

---

## Error handling

Check the four layers: deserialization handler, processing exception handler, production exception handler, and the uncaught-exception handler. Production should not rely on log-and-continue for data loss it cannot tolerate; check for a dead-letter path or explicit fail-fast. Serialization failures on output are usually bugs and should fail. Check that a thread-replacement policy cannot loop forever on an unrecoverable error.

---

## Transactions

Exactly-once processing covers participating Kafka outputs, state and offsets. Separate `KafkaTemplate` sends, database writes and HTTP calls need their own replay guarantees. Trace a failure after the side effect but before commit.

---

## Verification

Use `TopologyTestDriver` for record order, timestamps, deletes and resulting state. Use broker-backed tests for multi-partition routing, rebalances, transactions and restart recovery.

---

## Known patterns to verify, not assume

- Gravity Java services often use `Murmur3Partitioner` through `StreamsConfig.producerPrefix(ProducerConfig.PARTITIONER_CLASS_CONFIG)`, while other services use the Kafka default (murmur2). Both keying on the same UUID does not make them co-partitioned.
- A `config-watcher` sidecar can supply topic or env overrides at runtime that static kustomize output does not show.
