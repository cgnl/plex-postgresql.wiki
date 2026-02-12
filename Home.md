# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.24

- 779 unit tests with GitHub Actions CI on every push
- Memory stability fix: statement teardown now frees captured bind values across all parameter slots
- New regressions: `test_stmt_free_param_sweep` and `test_bind_index_mismatch_cleanup`
- Auto-reconnect after PostgreSQL restart (v0.9.18)
- Block orphan metadata inserts, schema_migrations conflict handling (v0.9.19)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
