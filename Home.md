# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.14

- Linux stability release focused on Docker/runtime parity
- Fixes `Received unexpected async signal 17` crash loops on Linux
- Aligns SQLite shadow `schema_migrations` with PostgreSQL during init
- Includes scanner parity validation on Linux (Scanner starts with shim)

## Pages

- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
