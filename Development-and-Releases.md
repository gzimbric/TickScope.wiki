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

The unit suite and CI build do not start a Minecraft server. Paper, Folia, and Canvas runtime
compatibility should be verified separately when changing platform API calls.

## Branches

- `main` contains the current release line.
- `dev` and `nextgen` retain historical development work; 2.0 was merged from `nextgen` into `main`.

New release work should branch from current `main`, which includes the 2.0 schema and 1.5 fixes.

## Releases

| Version | Paper | Highlights |
|---|---|---|
| [v2.0.0](https://github.com/gzimbric/TickScope/releases/tag/v2.0.0) | 1.18.2+ | Base-unit metrics, bounded world scans, cached scrapes, and Hangar publishing. |
| [v1.5.0](https://github.com/gzimbric/TickScope/releases/tag/v1.5.0) | 1.18.2+ | Collection health, alert rules, filters, and Folia sampling fixes. |
| [v1.4.0](https://github.com/gzimbric/TickScope/releases/tag/v1.4.0) | 1.18.2+ | HTTP deadline and world scan improvements. |
| [v1.3.0](https://github.com/gzimbric/TickScope/releases/tag/v1.3.0) | 1.18.2+ | Folia and Canvas support. |
| [v1.2.2](https://github.com/gzimbric/TickScope/releases/tag/v1.2.2) | 1.18.2+ | Modernized login event collection and least-privilege build workflow permissions. |
| [v1.2.1](https://github.com/gzimbric/TickScope/releases/tag/v1.2.1) | 1.18.2+ | Failure-safe reload, safe defaults, HTTP hardening, build info, entity scan timing, tests. |
| [v1.2.0](https://github.com/gzimbric/TickScope/releases/tag/v1.2.0) | 1.18.2+ | Backport to Java 17/Paper 1.18.2 and optional bearer authentication. |
| [v1.1.0](https://github.com/gzimbric/TickScope/releases/tag/v1.1.0) | 26.2+ | First public release. |

Release jars are available from [GitHub](https://github.com/gzimbric/TickScope/releases/latest), [Modrinth](https://modrinth.com/plugin/tickscope), and [Hangar](https://hangar.papermc.io/gzimbric/TickScope).

## Release automation

Pushing a semantic version tag such as `v2.0.0` starts the release workflow. The tag must exactly match the version in `pom.xml`.

The workflow:

1. builds and runs the test suite on Java 17;
2. creates the GitHub release with the jar and a SHA-256 checksum;
3. publishes the same jar and release notes to Modrinth and Hangar;
4. verifies existing published jar hashes on retries;
5. marks the new universal Modrinth version as featured; and
6. synchronizes the Modrinth project page with the current README and wiki URL.

The repository secrets `RELEASE_TOKEN`, `MODRINTH_TOKEN`, and `HANGAR_API_TOKEN` authenticate the three publishing destinations. The Hangar key needs `create_version` and `edit_page` permissions. A failed run can be retried from **Actions → release → Run workflow** with the existing tag; each destination verifies or reuses an existing version.

Before tagging, update `pom.xml`, user-facing release notes, compatibility data when necessary, and the release table above. Push the main branch and wait for CI before pushing the tag.

## Project support

- [Bug reports](https://github.com/gzimbric/TickScope/issues/new?template=bug_report.yml)
- [Feature requests](https://github.com/gzimbric/TickScope/issues/new?template=feature_request.yml)
- [Questions and PromQL help](https://github.com/gzimbric/TickScope/discussions)

Feature requests should describe the operational question or problem being investigated, not only the desired metric name.

## License

TickScope is GPL-3.0-or-later. See the [LICENSE](https://github.com/gzimbric/TickScope/blob/main/LICENSE).

Paper API is GPL-3.0. TickScope does not incorporate source from other monitoring plugins. The project acknowledges [UnifiedMetrics](https://github.com/Cubxity/UnifiedMetrics), [mineGrafana](https://github.com/seraphicness/mineGrafana), and Prometheus [client_java](https://github.com/prometheus/client_java) for ecosystem conventions and comparison.

Copyright 2026 Gabe Zimbric.
