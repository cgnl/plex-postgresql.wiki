# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.27

- 738 unit tests with GitHub Actions CI on every push
- Removed SyncCollections COMPAT skips — fixes 223 LPE errors per startup
- Collections, hubs, and recommendations now populate correctly
- JSON `->>` operator rewritten to native `col::json->>'key'` — Plex v1.43 compatible (v0.9.26)
- Auto-reconnect after PostgreSQL restart (v0.9.18)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
