# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.20

- 764 unit tests with GitHub Actions CI on every push
- 160 new tests for SQL translator, upsert, GROUP BY rewriter
- 3 SQL translator bugs found and fixed by new test coverage
- Auto-reconnect after PostgreSQL restart (v0.9.18)
- Block orphan metadata inserts, schema_migrations conflict handling (v0.9.19)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
