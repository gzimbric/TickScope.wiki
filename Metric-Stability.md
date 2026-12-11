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

New metric families may be added in a minor release. New values may appear for labels that represent open sets, including `world`, `type`, `gc`, `pool`, `version`, `paper`, and `java`. A minor release may also add values to the enumerated labels `event`, `stage`, and `reason`, as 2.1.0 added `command` and `kick` to `event`. Dashboards should not assume any of those sets is permanently fixed; a `sum(rate(mc_events_total[5m]))` without `by (event)` grows when a value is added.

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

## Version 2.1 additions

TickScope 2.1 adds metric families only; nothing is renamed or removed. The new families are the
`mc_tick_time_seconds` histogram, the `mc_server_*`, `mc_world_view_distance`, and
`mc_world_simulation_distance` configuration gauges, the `mc_world_chunk_*_total` counters,
`mc_jvm_memory_pool_*` and `mc_jvm_buffer_pool_*`, `mc_process_open_fds` and `mc_process_max_fds`,
and `mc_http_connections_rejected_total`.

Two values were corrected to match their documented meaning. `mc_tick_duration_seconds` is absent
until Paper's tick window holds samples instead of reporting 0 for every statistic after a restart,
and `mc_events_total{event="chat"}` counts every message a player sent, including ones another
plugin cancelled, where it previously counted only uncancelled messages and stayed at zero behind a
cancelling chat plugin.

## Counter lifetime

Player-event and rejected-connection counters, and the `mc_tick_time_seconds` histogram,
remain monotonic for the life of the Minecraft server process and reset when the process
restarts. Neither `/tickscope reload` nor disabling and re-enabling the plugin resets them.
The `mc_world_chunk_*_total` counters live as long as their world is loaded: they start at
zero when a world loads and are dropped when it unloads. The `mc_collection_failures_total` counter resets when configuration is reactivated by a
reload.

Use `rate()` or `increase()` with process restarts in mind. Prometheus automatically handles an ordinary counter reset when calculating those functions.

## Missing series

A temporarily absent series is not an API removal. In particular, `mc_world_entities_by_type` emits only entity types loaded at collection time. Label values can appear and disappear as chunks load and unload. `mc_tick_duration_seconds` is absent until Paper's tick window holds samples and `mc_tick_time_seconds` until the first tick has ended; `mc_process_open_fds` and `mc_process_max_fds` are absent where the JVM cannot report them; and `mc_jvm_memory_pool_collection_used_bytes` is absent for pools that do not report an after-collection value.

Use an explicit fallback when a panel needs a visible zero:

```promql
mc_world_entities_by_type{type="zombie"} or vector(0)
```

See the [metrics reference](Metrics#missing-entity-type-series) for the full behavior.

## Reporting an incompatibility

If an upgrade changes a metric contrary to this policy, file a [bug report](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml) with before-and-after exposition samples and the two TickScope versions.
