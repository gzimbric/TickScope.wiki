# Metrics reference

TickScope uses Prometheus text exposition format 0.0.4. Every series carries a `server` label populated from `server-id`.

Metric names, labels, types, and meanings follow the project's [metric stability policy](Metric-Stability).

## Build information

| Metric | Labels | Description |
|---|---|---|
| `mc_tickscope_info` | `version`, `paper`, `java`, `platform` | TickScope and runtime build information. Value is always 1. |

## Tick timing

| Metric | Labels | Description |
|---|---|---|
| `mc_tick_duration_seconds` | `statistic` = avg, min, max, p50, p95, p99 | Duration of one server tick in seconds. |
| `mc_tps` | `window` = 1m, 5m, 15m | Ticks per second, capped at 20. |
| `mc_tick_samples` | | Number of populated tick samples in the current window. |
| `mc_folia_region_tps` | `window` = 5s, 15s, 1m, 5m, 15m; `statistic` = min, avg, max | TPS across player-active regional samples. |
| `mc_folia_region_tps_samples` | `window` | Number of player-location samples in the regional TPS summary. |
| `mc_folia_region_tick_duration_seconds` | `window` = 5s, 15s, 1m, 5m, 15m; `statistic` = min, avg, max | Average tick duration in seconds across player-active regional samples, when the server exposes regional tick times. |
| `mc_folia_region_tick_duration_samples` | `window` | Number of player-location samples in the regional tick-duration summary. |

One tick has a 50 ms budget. TPS cannot show headroom above 20, so MSPT is the more useful early-warning signal. On Paper, percentiles are calculated directly from the raw tick-duration array rather than estimated from histogram buckets.

Folia does not have one truthful server-wide tick loop. TickScope therefore omits `mc_tick_duration_seconds`, `mc_tps`, and `mc_tick_samples` on Folia-compatible servers and samples the regions containing online players. Regional tick duration is an average, not a percentile. It is present only when the server exposes the regional average-tick-time API; Canvas 26.2 does. With no online players, regional series are absent.

## Server and players

| Metric | Labels | Description |
|---|---|---|
| `mc_players_online` | | Connected players. |
| `mc_players_max` | | Configured player slots. |
| `mc_plugins` | | Loaded plugins. |
| `mc_player_ping_seconds` | `statistic` = avg, max | Mean or worst connected-player ping in seconds. |
| `mc_events_total` | `event` = login, join, quit, chat, death | Monotonic player-event counters since process start. |

Ping is aggregated. Player names are never exported.

## Worlds

| Metric | Labels | Description |
|---|---|---|
| `mc_world_entities` | `world` | Entities per world. |
| `mc_world_tile_entities` | `world` | Tile entities per world. |
| `mc_world_chunks` | `world` | Loaded chunks per world. |
| `mc_world_players` | `world` | Players per world. |
| `mc_world_entities_by_type` | `world`, `type` | Entities broken down by stable Minecraft registry type. |

Chunk and player counts come from server counters. Entity totals, tile-entity totals, and the
by-type breakdown scan loaded chunks on Paper. The scan inspects a configured maximum number of
chunks per tick and publishes its results when complete. Totals are approximate if chunks change
while the scan runs. The scan is disabled on Folia because a world-wide walk would cross region
ownership boundaries.

### Missing entity-type series

`mc_world_entities_by_type` reports only types loaded at collection time. When the last zombie unloads, the zombie series disappears instead of becoming zero. This avoids retaining hundreds of permanent zero-valued series.

Request an explicit zero in PromQL when a panel should remain visible:

```promql
mc_world_entities_by_type{type="zombie"} or vector(0)
```

The label-less zero from `vector(0)` is used only while the real series is absent.

## JVM and process

| Metric | Labels | Description |
|---|---|---|
| `mc_jvm_memory_used_bytes` | `area` = heap, nonheap | Memory in use. |
| `mc_jvm_memory_committed_bytes` | `area` | Memory committed by the OS. |
| `mc_jvm_memory_max_bytes` | `area` | Memory ceiling; `-1` means unbounded. |
| `mc_jvm_memory_init_bytes` | `area` | Memory requested at startup. |
| `mc_jvm_threads_current` | | Live threads. |
| `mc_jvm_threads_daemon` | | Live daemon threads. |
| `mc_jvm_threads_peak` | | Peak live threads since startup. |
| `mc_jvm_threads_started_total` | | Threads started since JVM startup. |
| `mc_jvm_classes_loaded` | | Classes currently loaded. |
| `mc_jvm_gc_collections_total` | `gc` | GC cycles by collector. |
| `mc_jvm_gc_seconds_total` | `gc` | Time spent in GC by collector. |
| `mc_process_cpu_load_ratio` | | Server-process CPU load from 0 to 1. |
| `mc_system_cpu_load_ratio` | | Whole-host CPU load from 0 to 1. |
| `mc_process_cpu_seconds_total` | | CPU seconds consumed by the process. |
| `mc_process_start_time_seconds` | | Process start time in Unix seconds. |
| `mc_uptime_seconds` | | JVM uptime. |

## TickScope self-observability

| Metric | Description |
|---|---|
| `mc_collection_duration_seconds` | Time taken by the last scheduled snapshot collection. |
| `mc_entity_collection_duration_seconds` | Time taken by the last entity-by-type scan. |
| `mc_collection_enabled` | Whether each `main`, `world`, or `players` collection stage is enabled. |
| `mc_collection_last_success_timestamp_seconds` | Last successful collection time for each stage. |
| `mc_collection_failures_total` | Failed collections or incomplete Folia player batches since the last configuration activation. |
| `mc_folia_player_samples_completed` | Successful player ping samples in the last batch. |
| `mc_folia_player_samples_expected` | Players requested in the last batch. |

These make collection overhead directly measurable on each server instead of relying on a generic performance estimate.
