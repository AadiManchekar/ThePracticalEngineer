# Kafka provisioning review (CNX and Central)

Use when a PR touches topic names, partitions, mirrored topics or replication. Verify against the target repos before writing a finding.

---

## CNX-native topics

- Manifests: `kafka-operator/cnx-kafka-provision/topics/cloud/*.json`. Capacity: `cnx-operator/data/clusters.json`. Final replicas: `cnx-operator/data/scale.json` (suffix `_sts` for StatefulSets, `_deploy` for Deployments; `hpa_enabled` can suppress manual scaling).
- Resolve partitions by ceiling lookup:
  1. Flatten `device_limits + extension_limits`.
  2. Add `total_aps` and `total_fco_devices` (`c2c_aps + iaps`) and `total_devices` (existing, or `c2c_aps + c2c_gws + cx_switches + hps_switches + iaps`).
  3. Parse `partitionsMap` keys as numbers (`k` means thousand).
  4. Take the first bucket greater than or equal to the capacity value, else the largest tier.
  5. Exclude `central-lite` and `devenv` (forced to one partition).
- When reporting a partition flaw, include a per-cluster table: cluster, `capacityKey`, capacity value, resolved bucket, partitions for each topic, match.
- Replication factor: cloud topics are expected to resolve to 2 (verify explicit value or operator default). Changelog topics the repo creates should also use 2. Flag other values without a reason, unverifiable inherited values, and implicit joins across differing factors.

---

## Central and mirrored topics

- Do not treat `kafka-operator` as the source of truth for `central.` or mirrored topics. Check mirror direction and prefix in `init-mm2-topics`, base config in `kafka-provision/topics/Public/*.json`, and Central partitions from ADS `supported_devices_count.total`.
- Common path: topics in `init-mm2-topics/files/ce-publishing-to-cnx/central-to-cnx/topics.json` (after `${CLUSTER_NAME}` substitution and stripping a leading `central.`) plus `files/ce-io-topics.json`. Inspect other directions manually.
- MM2 copies the source partition count and maps partition i to i without rekeying. The mirrored topic's CNX partition count equals its Central-resolved count.
- Central resolution is a floor lookup over `clusterCapacity` tiers: exact total, else largest tier strictly below, else smallest. The real total comes from ADS `cluster-info.json` at provision time.

---

## Compacted topic resize

List compacted topics whose partition count differs across tiers. Compaction and tombstones are per partition and keys are pinned by hash, so a tier change can leave stale duplicates or lost deletes.
