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
| `mc_tick_duration_seconds` | `statistic` = avg, min, max, p50, p95, p99 | Duration of one server tick in seconds, exact over the current window. Absent until the window holds samples. |
| `mc_tps` | `window` = 1m, 5m, 15m | Ticks per second averaged over each window, as Paper reports it. It is not capped: it can read slightly above 20 after the server catches up, and it follows `/tick rate`. Absent until the first collection. |
| `mc_tick_samples` | | Number of populated tick samples in the current window. |
| `mc_tick_time_seconds` | histogram: `le` on the `_bucket` series | Cumulative histogram of every tick since server start, Paper only, fed by the end-of-tick event. Buckets at 5, 10, 20, 30, 40, 50, 75, 100, 150, 250, 500, 1000 and 2500 ms. `rate(mc_tick_time_seconds_count[1m])` is the uncapped tick rate. Absent until the first tick ends. |
| `mc_folia_region_tps` | `window` = 5s, 15s, 1m, 5m, 15m; `statistic` = min, avg, max | TPS across player-active regional samples. |
| `mc_folia_region_tps_samples` | `window` | Number of player-location samples in the regional TPS summary. |
| `mc_folia_region_tick_duration_seconds` | `window` = 5s, 15s, 1m, 5m, 15m; `statistic` = min, avg, max | Average tick duration in seconds across player-active regional samples, when the server exposes regional tick times. |
| `mc_folia_region_tick_duration_samples` | `window` | Number of player-location samples in the regional tick-duration summary. |

One tick has a 50 ms budget. TPS cannot show headroom above 20, so MSPT is the more useful early-warning signal. On Paper, the `statistic` percentiles are calculated directly from the raw tick-duration array rather than estimated from histogram buckets; they describe one five-second window per sample. The histogram aggregates across any window and across servers at the resolution of its buckets:

```promql
histogram_quantile(0.99, sum by (le, server) (rate(mc_tick_time_seconds_bucket[5m])))
rate(mc_tick_time_seconds_sum[5m]) / rate(mc_tick_time_seconds_count[5m])
```

Paper 1.21 and later pause ticking while nobody is online, which shows as a tick rate of zero rather than a stall.

Folia does not have one truthful server-wide tick loop. TickScope therefore omits `mc_tick_duration_seconds`, `mc_tps`, and `mc_tick_samples` on Folia-compatible servers and samples the regions containing online players. Regional tick duration is an average, not a percentile. It is present only when the server exposes the regional average-tick-time API; Canvas 26.2 does. With no online players, regional series are absent.

## Server and players

| Metric | Labels | Description |
|---|---|---|
| `mc_players_online` | | Connected players. |
| `mc_players_max` | | Configured player slots. |
| `mc_plugins` | | Loaded plugins. |
| `mc_server_view_distance` | | Server-wide view distance in chunks. |
| `mc_server_simulation_distance` | | Server-wide simulation distance in chunks. |
| `mc_server_online_mode` | | 1 when players are authenticated against Mojang, 0 otherwise. |
| `mc_server_whitelist_enabled` | | 1 when the whitelist is enabled. |
| `mc_server_whitelist_enforced` | | 1 when non-whitelisted players are disconnected on whitelist reload. |
| `mc_player_ping_seconds` | `statistic` = avg, max | Mean or worst connected-player ping in seconds. |
| `mc_events_total` | `event` = login, join, quit, chat, death, command, kick | Monotonic player-event counters since process start. |

Ping is aggregated. Player names are never exported. The configuration values are gauges rather than info labels, so a flag that flips does not start a new series.

Event semantics: `login` counts connections that passed `AsyncPlayerPreLoginEvent` with result ALLOWED, which precedes the whitelist, ban and player-limit checks, so `login` can exceed `join`. `chat` counts messages players sent, including ones another plugin cancelled, because chat-formatting plugins cancel and re-send every message. `command` counts player-typed commands that were not cancelled; console, RCON and plugin-dispatched commands are not counted. `kick` counts players kicked; a kicked player also produces a `quit`.

## Worlds

| Metric | Labels | Description |
|---|---|---|
| `mc_world_entities` | `world` | Entities per world. |
| `mc_world_tile_entities` | `world` | Tile entities per world. |
| `mc_world_chunks` | `world` | Loaded chunks per world. |
| `mc_world_players` | `world` | Players per world. |
| `mc_world_view_distance` | `world` | View distance per world in chunks. |
| `mc_world_simulation_distance` | `world` | Simulation distance per world in chunks. |
| `mc_world_entities_by_type` | `world`, `type` | Entities broken down by stable Minecraft registry type. |
| `mc_world_chunk_loads_total` | `world` | Chunks loaded per world since the world was loaded. |
| `mc_world_chunk_unloads_total` | `world` | Chunks unloaded per world since the world was loaded. |
| `mc_world_chunk_generations_total` | `world` | Chunks generated for the first time per world since the world was loaded. |

Every series in this table follows `per-world`, except `mc_world_entities_by_type`, which
follows `entity-types.enabled`; all of them honour `exclude-worlds`. The three chunk counters
exist for each loaded world from zero and are dropped when the world unloads, so a server that
creates a world per match does not accumulate series; a name that loads again starts from zero.

Chunk and player counts and the distances come from server counters and configuration. Entity
totals, tile-entity totals, and the by-type breakdown scan loaded chunks on Paper. The scan
inspects a configured maximum number of chunks per tick and publishes its results when complete;
the configured interval is the idle gap between two scans, so the time between two samples is
that gap plus the scan itself. Totals are approximate if chunks change while the scan runs. The
scan is disabled on Folia because a world-wide walk would cross region ownership boundaries.

The chunk event counters run on Paper and Folia for the life of the process. `rate()` over them
shows churn that the loaded-chunk gauge hides, because loads and unloads cancel out, and chunk
generation is the most expensive thing a tick does. `exclude-worlds` applies when the snapshot is
taken, so excluding and re-including a world never resets its counts.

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
| `mc_jvm_memory_pool_used_bytes` | `pool`, `area` | Memory in use per JVM memory pool. Pool names depend on the collector: `G1 Old Gen`, `ZHeap`, `Metaspace`, the code heaps. |
| `mc_jvm_memory_pool_committed_bytes` | `pool`, `area` | Memory committed per pool. |
| `mc_jvm_memory_pool_max_bytes` | `pool`, `area` | Memory ceiling per pool; `-1` means unbounded. |
| `mc_jvm_memory_pool_collection_used_bytes` | `pool`, `area` | Memory in use right after the pool's last collection, the honest leak signal; absent for pools that do not report it. |
| `mc_jvm_buffer_pool_used_bytes` | `pool` | Memory used by the NIO buffers the JDK tracks (`direct`, `mapped`). Netty's pooled direct buffers are not among them, so treat `direct` as a lower bound. |
| `mc_jvm_buffer_pool_capacity_bytes` | `pool` | Total capacity of the tracked buffers. |
| `mc_jvm_buffer_pool_buffers` | `pool` | Number of tracked buffers. |
| `mc_jvm_threads_current` | | Live threads. |
| `mc_jvm_threads_daemon` | | Live daemon threads. |
| `mc_jvm_threads_peak` | | Peak live threads since startup. |
| `mc_jvm_threads_started_total` | | Threads started since JVM startup. |
| `mc_jvm_classes_loaded` | | Classes currently loaded. |
| `mc_jvm_gc_collections_total` | `gc` | GC cycles by collector. |
| `mc_jvm_gc_seconds_total` | `gc` | Time spent in GC by collector. |
| `mc_process_cpu_load_ratio` | | Server-process CPU load from 0 to 1. |
| `mc_system_cpu_load_ratio` | | CPU load of the JVM's operating environment from 0 to 1: the host, or the container's CPU allocation when the server runs in a CPU-limited container. |
| `mc_process_cpu_seconds_total` | | CPU seconds consumed by the process. |
| `mc_process_start_time_seconds` | | Process start time in Unix seconds. |
| `mc_uptime_seconds` | | JVM uptime. |
| `mc_process_open_fds` | | Open file descriptors of the server process. Read when the metrics body is rendered, on the HTTP thread; absent on Windows and where the JVM cannot report it. |
| `mc_process_max_fds` | | Maximum open file descriptors allowed for the process; absent where unavailable. |

## TickScope self-observability

| Metric | Labels | Description |
|---|---|---|
| `mc_collection_duration_seconds` | | Time taken by the last scheduled snapshot collection. |
| `mc_entity_collection_duration_seconds` | | Time taken by the last world scan: entity and tile-entity totals and the entity-type breakdown. Absent where no scan runs, which is on Folia and when `per-world` and `entity-types.enabled` are both off. |
| `mc_collection_enabled` | `stage` = main, world, players | Whether each collection stage is enabled. |
| `mc_collection_last_success_timestamp_seconds` | `stage` | Last successful collection time for each stage. |
| `mc_collection_failures_total` | `stage` | Failed collections or incomplete Folia player batches since the last configuration activation. |
| `mc_folia_player_samples_completed` | | Successful player ping samples in the last batch. |
| `mc_folia_player_samples_expected` | | Players requested in the last batch. |
| `mc_http_connections_rejected_total` | `reason` = per_address, saturated | Connections the endpoint closed before reading a request: the client address exceeded `max-connections-per-address`, or every worker and queue slot was held by stalled clients. Process lifetime. |

These make collection overhead directly measurable on each server instead of relying on a generic performance estimate.
