# Grafana and Prometheus

## Starter Grafana dashboard

![TickScope Grafana dashboard showing players, TPS, MSPT percentiles, and heap use](https://raw.githubusercontent.com/gzimbric/TickScope/main/assets/grafana/dashboard-preview.png)

[Download the dashboard JSON](https://raw.githubusercontent.com/gzimbric/TickScope/main/assets/grafana/tickscope-dashboard.json), then in Grafana select **Dashboards → New → Import** and upload the file. Choose the Prometheus data source containing TickScope metrics when prompted.

The dashboard covers tick performance, including histogram quantiles, the tick-time distribution,
and the actual tick rate, CPU, memory, memory pools after collection, buffer pools, garbage
collection, file descriptors, worlds, chunk churn and generation, players, events, rejected
connections, and collection health. Its **Server** selector is populated from the `server` label and supports
one backend or an entire Paper network. The [per-server overview](https://raw.githubusercontent.com/gzimbric/TickScope/main/assets/grafana/tickscope-per-server-dashboard.json)
repeats a row for each backend. The [alert rule bundle](https://raw.githubusercontent.com/gzimbric/TickScope/main/assets/prometheus/tickscope-alerts.yml)
holds nine rules covering exporter availability, collection freshness, tick health, heap pressure,
file-descriptor headroom, and Folia sample coverage; configure Alertmanager separately to deliver notifications.

## Prometheus on the same host

```yaml
scrape_configs:
  - job_name: minecraft
    static_configs:
      - targets: ["127.0.0.1:9101"]
```

The default 5-second collection interval is usually faster than the Prometheus scrape interval. Scraping every 15 or 30 seconds is sufficient for most dashboards.

## Authenticated scrape

```yaml
scrape_configs:
  - job_name: minecraft
    authorization:
      credentials: "your-token-here"
    static_configs:
      - targets: ["10.0.0.5:9101"]
```

Configure the same value as `auth-token` in TickScope. Use TLS whenever this traffic crosses an untrusted network.

## Grafana Alloy remote write

When the Minecraft server is behind NAT and Prometheus is elsewhere, scrape locally with Grafana Alloy and push outward:

```river
prometheus.scrape "minecraft" {
  targets = [
    {
      __address__ = "127.0.0.1:9101",
      instance    = "mcbox",
      job         = "minecraft",
    },
  ]
  forward_to      = [prometheus.remote_write.central.receiver]
  scrape_interval = "30s"
}

prometheus.remote_write "central" {
  endpoint {
    url = "http://prometheus.example:9090/api/v1/write"
  }
}
```

This requires no inbound port forward. Alloy connects outward to the central metrics system.

## Suggested dashboard panels

- Stat: `mc_players_online` and `mc_players_max`
- Time series: `mc_tick_duration_seconds{statistic=~"avg|p95|p99"}`
- Time series: `mc_tps{window="1m"}`
- Time series: `histogram_quantile(0.99, sum by (le, server) (rate(mc_tick_time_seconds_bucket[5m])))`
- Time series: `rate(mc_tick_time_seconds_count[1m])`, the actual tick rate over the last minute rather than Paper's rolling average
- Folia/Canvas time series: `mc_folia_region_tick_duration_seconds{window="15s",statistic="avg"}`
- Folia/Canvas time series: `mc_folia_region_tps{window="1m",statistic="avg"}`
- Bar chart: `topk(10, mc_world_entities_by_type)`
- Time series by world: `mc_world_chunks`
- Time series by world: `rate(mc_world_chunk_generations_total[5m])`
- Time series: `mc_jvm_memory_used_bytes{area="heap"}`
- Time series: `mc_jvm_memory_pool_collection_used_bytes{pool=~".*Old.*|ZHeap"}`, the live data left after the last collection
- Time series: `rate(mc_jvm_gc_seconds_total[5m])`
- Time series: `mc_process_cpu_load_ratio`
- Gauge: `mc_process_open_fds / mc_process_max_fds`
- Time series: `mc_collection_duration_seconds` and `mc_entity_collection_duration_seconds`

Use the `world`, `window`, `statistic`, `gc`, `pool`, and `event` labels in legends. The `server` label distinguishes multiple backend instances. Add a Grafana variable based on `label_values(mc_tickscope_info, server)` and include `server=~"$server"` in every panel query to avoid combining servers.

## Diagnosing lag

A p50 well below the mean with a high p99 indicates mostly fast ticks interrupted by occasional stalls. Investigate the stall rather than the average. Over longer ranges, `histogram_quantile` on `mc_tick_time_seconds_bucket` gives the same picture at bucket resolution and can be summed across servers.

- Rising `mc_world_chunks` can indicate exploration and chunk-generation pressure.
- A rising `rate(mc_world_chunk_generations_total[5m])` is exploration or pregeneration pressure; chunk churn with a flat `mc_world_chunks` is players moving at the view-distance edge.
- High `mc_world_entities_by_type` can reveal item or mob accumulation.
- Increasing `rate(mc_jvm_gc_seconds_total[5m])` indicates garbage-collection pressure.
- High collection-duration metrics reveal whether TickScope itself needs a slower cadence.

Do not diagnose an entity build-up from Grafana's visible-window Mean or Max alone. Query the raw time range to determine how long the series actually existed.

Any scraper compatible with Prometheus text format can be used, including VictoriaMetrics and OpenTelemetry Collector.
