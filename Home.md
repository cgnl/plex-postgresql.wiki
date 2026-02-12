# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.25

- 781 unit tests with GitHub Actions CI on every push
- Optional memory telemetry (`PLEX_PG_MEM_TELEMETRY=1`) for per-subsystem allocation tracking
- Statement cleanup hardened: full `MAX_PARAMS` sweep + leak regression tests
- Auto-reconnect after PostgreSQL restart (v0.9.18)
- Block orphan metadata inserts, schema_migrations conflict handling (v0.9.19)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
