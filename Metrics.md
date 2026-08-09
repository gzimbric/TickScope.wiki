# Metrics reference

TickScope uses Prometheus text exposition format 0.0.4. Every series carries a `server` label populated from `server-id`.

Metric names, labels, types, and meanings follow the project's [metric stability policy](Metric-Stability).

## Build information

| Metric | Labels | Description |
|---|---|---|
| `mc_tickscope_info` | `version`, `paper`, `java` | TickScope and runtime build information. Value is always 1. |

## Tick timing

| Metric | Labels | Description |
|---|---|---|
| `mc_mspt_ms` | `quantile` = avg, min, max, p50, p95, p99 | Milliseconds per tick. |
| `mc_tps` | `window` = 1m, 5m, 15m | Ticks per second, capped at 20. |
| `mc_tick_samples` | | Number of populated tick samples in the current window. |

One tick has a 50 ms budget. TPS cannot show headroom above 20, so MSPT is the more useful early-warning signal. Percentiles are calculated directly from Paper's raw tick-duration array rather than estimated from histogram buckets.

## Server and players

| Metric | Labels | Description |
|---|---|---|
| `mc_players_online` | | Connected players. |
| `mc_players_max` | | Configured player slots. |
| `mc_plugins` | | Loaded plugins. |
| `mc_player_ping_avg_ms` | | Mean ping across connected players. |
| `mc_player_ping_max_ms` | | Worst connected-player ping. |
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

The first four readings use counters Paper already maintains. The by-type metric is the only collector that walks the entity list, so it has a separate interval and can be disabled.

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
| `mc_jvm_memory_bytes_used` | `area` = heap, nonheap | Memory in use. |
| `mc_jvm_memory_bytes_committed` | `area` | Memory committed by the OS. |
| `mc_jvm_memory_bytes_max` | `area` | Memory ceiling; `-1` means unbounded. |
| `mc_jvm_memory_bytes_init` | `area` | Memory requested at startup. |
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
| `mc_collection_duration_seconds` | Time taken by the last main-thread collection. |
| `mc_entity_collection_duration_seconds` | Time taken by the last entity-by-type scan. |

These make collection overhead directly measurable on each server instead of relying on a generic performance estimate.
