# Metric stability

Prometheus metric names and labels become an API as soon as dashboards and alerts depend on them. TickScope therefore treats metric compatibility separately from Paper API compatibility.

## Compatibility guarantee

Within a major TickScope version, the following are stable:

- metric names and Prometheus types;
- label names and their meanings;
- units and value semantics;
- whether a value is a gauge or a process-lifetime counter; and
- stable Minecraft registry-key values used by entity-type labels.

Removing or renaming a metric, adding or removing a label on an existing metric, changing units, or changing the meaning of a value requires a new major version. When practical, a replacement metric will be introduced before the old metric is removed.

New metric families may be added in a minor release. New values may appear for labels that represent open sets, including `world`, `type`, `gc`, `version`, `paper`, and `java`. Dashboards should not assume those sets are permanently fixed.

Patch releases may correct a value that contradicts its documented meaning. Such a correction is called out in the release notes even when preserving the incorrect behavior would otherwise be more compatible.

## Version 2 migration

TickScope 2 adopts Prometheus base units and canonical unit suffixes. These are intentional breaking
changes; the bundled Grafana dashboard is already updated for the new schema.

| TickScope 1.x | TickScope 2.x | Query change |
|---|---|---|
| `mc_mspt_ms{quantile="p99"}` | `mc_tick_duration_seconds{statistic="p99"}` | Rename the metric and label; divide alert thresholds by 1,000. |
| `mc_player_ping_avg_ms` | `mc_player_ping_seconds{statistic="avg"}` | Rename and divide thresholds by 1,000. |
| `mc_player_ping_max_ms` | `mc_player_ping_seconds{statistic="max"}` | Rename and divide thresholds by 1,000. |
| `mc_jvm_memory_bytes_used` | `mc_jvm_memory_used_bytes` | Rename only. |
| `mc_jvm_memory_bytes_committed` | `mc_jvm_memory_committed_bytes` | Rename only. |
| `mc_jvm_memory_bytes_max` | `mc_jvm_memory_max_bytes` | Rename only. |
| `mc_jvm_memory_bytes_init` | `mc_jvm_memory_init_bytes` | Rename only. |

TickScope 2.0 also replaces `mc_folia_region_mspt_ms` and
`mc_folia_region_mspt_samples` with `mc_folia_region_tick_duration_seconds` and
`mc_folia_region_tick_duration_samples`.

## Counter lifetime

Player-event counters remain monotonic for the life of the Minecraft server process and reset
when the process restarts. `/tickscope reload` does not reset them. The
`mc_collection_failures_total` counter resets when configuration is reactivated by a reload.

Use `rate()` or `increase()` with process restarts in mind. Prometheus automatically handles an ordinary counter reset when calculating those functions.

## Missing series

A temporarily absent series is not an API removal. In particular, `mc_world_entities_by_type` emits only entity types loaded at collection time. Label values can appear and disappear as chunks load and unload.

Use an explicit fallback when a panel needs a visible zero:

```promql
mc_world_entities_by_type{type="zombie"} or vector(0)
```

See the [metrics reference](Metrics#missing-entity-type-series) for the full behavior.

## Reporting an incompatibility

If an upgrade changes a metric contrary to this policy, file a [bug report](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml) with before-and-after exposition samples and the two TickScope versions.
