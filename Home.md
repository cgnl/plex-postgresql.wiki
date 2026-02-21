# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.35

- 278 unit tests (220 SQL + 41 shadow elimination + 17 connection isolation) with GitHub Actions CI
- **Docker chown fix:** removed slow chown -R from standalone entrypoint (PR #7, v0.9.35)
- **PostgreSQL restart recovery:** Plex fully recovers after PG restart, no Plex restart needed (v0.9.35)
- Blobs UNIQUE index added, fixes ON CONFLICT upsert errors (v0.9.35)
- Docker reliability: fresh-install crash fix, claim flow fix, migration fixes (v0.9.35)
- Shadow SQLite elimination: decltype, column metadata from PostgreSQL (v0.9.32)
- Single-row streaming mode for all READ queries (`PQsetSingleRowMode`) (v0.9.28)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
