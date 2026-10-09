# plex-postgresql Wiki

Run Plex Media Server with PostgreSQL instead of SQLite. Zero Plex modifications required.

## Latest published release: [v1.3.20](https://github.com/cgnl/plex-postgresql/releases/tag/v1.3.20)

Published on 5 October 2026. The new stability fixes and real-media tests remain
on `test/stability-native-e2e-20261009`; they are not a new production release.

## Current stability candidate

Production promotion is blocked pending the full native LinuxServer/PlexInc,
amd64/arm64, PostgreSQL 15/18 matrix, 100 restart cycles and 5h50 soak on the same
candidate digest. Real movie and TV tests use Big Buck Bunny and The Beverly
Hillbillies S01E01/E02, checking scans, delivery, byte-range seeks and audio/video
decoding. Browser playback and server-side transcoding remain unverified.

See [Stability Testing](Stability-Testing) for fixtures, current evidence and
release gates. Use the [candidate README](https://github.com/cgnl/plex-postgresql/blob/test/stability-native-e2e-20261009/README.md)
for this branch's setup and limitations.

## Historical runtime notes: v1.3.1

**Rust-safe shim runtime.** 92% of unsafe raw pointer dereferences eliminated. Business logic is Rust-safe; unsafe confined to FFI boundary.

- **92% unsafe reduction** — raw pointer dereferences 806→59, internal functions use safe `&mut` references
- **Memory leak fix** — 1.8GB→59MB footprint (PGresult leak, transaction routing, cached_result cleanup)
- **3 deadlocks eliminated** — recursive conn mutex, ABBA prevention, convoy fix
- **11 data races fixed** — atomic counters, seqlocks, OnceLock, eager hook resolution
- **PgStmt Vec-based** — on-demand allocation, 540 bytes for 0-param queries (was 88KB)
- **Rust Mutex on PgStmt** — `pthread_mutex_t` replaced with `std::sync::Mutex`
- **138 functions de-FFI'd** — enables inlining, eliminates C ABI overhead
- **Clippy clean** — zero warnings with `-D warnings` on Linux CI
- Duplicate stmt fix: SQLSTATE 42P05 detection, DEALLOCATE ALL at connection init (v0.9.40)
- Stale stmt recovery: prepared statement cache auto-invalidated after PG restart via SQLSTATE 26000 (v0.9.39)
- Pool auto-grow: pool automatically grows when threads exceed configured size (v0.9.36)
- Single-row streaming mode for all READ queries (`PQsetSingleRowMode`) (v0.9.28)

## Pages

- [Stability Testing](Stability-Testing) — Native acceptance matrix, real media and release gates

- [How It Works](How-It-Works) — Architecture, SQL translation, stack protection
- [Modules](Modules) — Code organization, test suites, caching architecture
- [Benchmarks](Benchmarks) — SQLite vs PostgreSQL performance comparison
- [Troubleshooting](Troubleshooting) — Common issues, debugging, known limitations
- [Changelog](Changelog) — Release history and bug fixes
- [README auf Deutsch](README-DE) — Dokumentation auf Deutsch
- [README en Esperanto](README-EO) — Dokumentado en Esperanto
- [README as Gaeilge](README-GA) — Doiciméadacht as Gaeilge
- [README in het Nederlands](README-NL) — Documentatie in het Nederlands
- [README en Español](README-ES) — Documentación en español
