# TickScope documentation

TickScope is a lightweight Prometheus exporter for Minecraft Paper and Folia servers. It exposes tick performance as exact percentiles and a histogram, players, per-world entity and chunk counts and chunk churn, server settings, JVM memory, memory pools, garbage collection, CPU and file-descriptor statistics, and player event counters without runtime dependencies.

One jar supports Paper and Purpur from Minecraft 1.18.2 onward, plus Folia and compatible Canvas releases, on Java 17 or newer.

## Start here

1. [Download the latest release](https://github.com/gzimbric/TickScope/releases/latest).
2. Put `TickScope-*.jar` in the server's `plugins/` directory.
3. Start the server and scrape `http://127.0.0.1:9101/metrics`.

```yaml
scrape_configs:
  - job_name: minecraft
    static_configs:
      - targets: ["127.0.0.1:9101"]
```

If Minecraft runs in Docker, read the [Docker installation notes](Installation#running-in-docker) before changing the bind address.

## Documentation

- [Installation](Installation) — requirements, installation, Prometheus, Docker
- [Configuration](Configuration) — every setting, bearer authentication, commands
- [Metrics reference](Metrics) — metric names, labels, semantics, PromQL notes
- [Grafana and Prometheus](Grafana-and-Prometheus) — scrape and remote-write examples
- [Metric stability](Metric-Stability) — compatibility guarantees for names, labels, and semantics
- [Design and privacy](Design-and-Privacy) — architecture, performance, security model
- [Troubleshooting](Troubleshooting) — compatibility, missing series, lag diagnosis
- [Development and releases](Development-and-Releases) — building, testing, releases, support

## Project links

- [Source](https://github.com/gzimbric/TickScope)
- [GitHub releases](https://github.com/gzimbric/TickScope/releases/latest)
- [Modrinth](https://modrinth.com/plugin/tickscope)
- [Hangar](https://hangar.papermc.io/gzimbric/TickScope)
- [Bug reports](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml)
- [Questions and discussions](https://github.com/gzimbric/TickScope/discussions)
- [Private security reports](https://github.com/gzimbric/TickScope/security/advisories/new)

TickScope is GPL-3.0-or-later and maintained by [Gabe Zimbric](https://github.com/gzimbric).
