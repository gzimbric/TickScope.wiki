# Development and releases

## Building

Clone the source and run:

```bash
mvn clean verify
```

The jar is written to `target/TickScope-<version>.jar`.

Any JDK 17 or newer can build the project. Maven compiles with `--release 17`, and CI builds and tests on Java 17, 21, and 25.

`paper-api` is a `provided` dependency. Paper supplies it at runtime, so it is not bundled in the release jar. JUnit is test-only.

## Test coverage

The unit suite covers:

- tick-window summarization and nearest-rank percentiles
- unfilled tick slots
- Prometheus label escaping and build information
- snapshot defensive copying
- open and bearer-authenticated requests

Releases are also smoke-tested on the oldest and newest supported Paper versions.

## Releases

| Version | Paper | Highlights |
|---|---|---|
| [v1.2.1](https://github.com/gzimbric/TickScope/releases/tag/v1.2.1) | 1.18.2+ | Failure-safe reload, safe defaults, HTTP hardening, build info, entity scan timing, tests. |
| [v1.2.0](https://github.com/gzimbric/TickScope/releases/tag/v1.2.0) | 1.18.2+ | Backport to Java 17/Paper 1.18.2 and optional bearer authentication. |
| [v1.1.0](https://github.com/gzimbric/TickScope/releases/tag/v1.1.0) | 26.2+ | First public release. |

Release jars are available from [GitHub](https://github.com/gzimbric/TickScope/releases/latest) and [Modrinth](https://modrinth.com/plugin/tickscope).

## Project support

- [Bug reports](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml)
- [Feature requests](https://github.com/gzimbric/TickScope/issues/new?template=feature_request.yml)
- [Questions and PromQL help](https://github.com/gzimbric/TickScope/discussions)

Feature requests should describe the operational question or problem being investigated, not only the desired metric name.

## License

TickScope is GPL-3.0-or-later. See the [LICENSE](https://github.com/gzimbric/TickScope/blob/main/LICENSE).

Paper API is GPL-3.0. TickScope does not incorporate source from other monitoring plugins. The project acknowledges [UnifiedMetrics](https://github.com/Cubxity/UnifiedMetrics), [mineGrafana](https://github.com/seraphicness/mineGrafana), and Prometheus [client_java](https://github.com/prometheus/client_java) for ecosystem conventions and comparison.

Copyright 2026 Gabe Zimbric.
