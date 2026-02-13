# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest release: v0.9.26

- 738 unit tests with GitHub Actions CI on every push
- JSON `->>` operator rewritten to native `col::json->>'key'` — Plex v1.43 compatible
- `instr()` translated to PostgreSQL `STRPOS()`
- Migration CSV truncation fixed — lossless Python bridge (`migrate_table.py`)
- Truncated JSON auto-repair in `doctor.sh`
- Auto-reconnect after PostgreSQL restart (v0.9.18)

## Pages

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README en Español](README-ES) — Documentación en español
