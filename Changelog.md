# Changelog

For the full detailed changelog, see [CHANGELOG.md](https://github.com/cgnl/plex-postgresql/blob/main/CHANGELOG.md).

## v0.9.14 (2026-02-08)

- **Fix:** Linux `Received unexpected async signal 17` crash loops under `LD_PRELOAD`
- **Fix:** Added Linux passthrough mode for non-server/scanner child processes
- **Fix:** Docker init now syncs SQLite shadow `schema_migrations` from PostgreSQL (prevents migration reruns)
- **Changed:** `docker-compose.standalone.yml` default log level to `ERROR`
- **Validation:** Linux scanner path tested (`Plex Media Scanner` starts with shim)

## v0.9.13 (2026-02-07)

- **Fix:** `make install` on Linux no longer tries to build macOS-only `fishhook.c`
- **Added:** `Dockerfile.standalone` for `plexinc/pms-docker` users
- **Added:** `scripts/doctor.sh` — checks and fixes schema + data integrity
- **Added:** `scripts/migrate_pg_to_sqlite.sh` — export back to SQLite (beta)
- Closes [#4](https://github.com/cgnl/plex-postgresql/issues/4), [#5](https://github.com/cgnl/plex-postgresql/issues/5)

## v0.9.12 (2026-02-06)

- **Fix:** Excessive logging causing 34+ GB/day disk writes, system freeze, and kernel panic
- Debug/trace statements were firing at ERROR level on every query

## v0.9.11 (2026-02-04)

- **Fix:** Stack overflow from circular `parent_id` references
- **Fix:** ORDER BY syntax error in GROUP BY translation
- **Added:** Database triggers to prevent circular parent references

## v0.9.10 (2026-02-02)

- **Fix:** Kernel panic from `fflush(NULL)` deadlock with log mutex
- **Fix:** SOCI "Null value not allowed for this type" exceptions (HTTP 500)

## v0.9.8 (2026-01-30)

- **Added:** Full blobs.db PostgreSQL support (thumbnails, artwork, posters)

## v0.9.4 (2026-01-25)

- **Fix:** TOCTOU race condition — PQstatus crashes from connection state changes

## v0.9.3 (2026-01-24)

- **Fix:** Infinite recursion loops in pool cleanup

## v0.9.2 (2026-01-20)

- **Fix:** Timeline 500 error — `sqlite3_last_insert_rowid()` wrong database handle

## v0.8.12 (2026-01-13)

- **Fix:** TV shows HTTP 500 — SOCI `std::bad_cast` with BIGINT aggregates

## v0.8.10 (2026-01-12)

- **Fix:** Transaction handling — BEGIN/COMMIT/ROLLBACK now executed on PostgreSQL
- **Fix:** Connection mismatch in `lastval()` — wrong sequence values
