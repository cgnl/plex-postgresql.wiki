# How It Works

## Overview

```
macOS:  Plex -> SQLite API -> DYLD_INTERPOSE shim -> SQL Translator -> PostgreSQL
Linux:  Plex -> SQLite API -> LD_PRELOAD shim    -> SQL Translator -> PostgreSQL
Docker: Plex -> SQLite API -> LD_PRELOAD shim    -> SQL Translator -> PostgreSQL (container)
```

The shim intercepts all `sqlite3_*` calls, translates SQL syntax (placeholders, functions, types), and executes on PostgreSQL via libpq.

## Architecture

```
src/
├── db_interpose_common.c      # Shared: function pointers, exception handling, fork handlers
├── db_interpose_common.h      # Common declarations
├── db_interpose_core.c        # macOS: fishhook + execinfo.h backtrace (368 lines)
├── db_interpose_core_linux.c  # Linux: LD_PRELOAD + /proc/maps backtrace (646 lines)
├── db_interpose_*.c           # Shared: open, exec, prepare, bind, step, column, metadata
├── sql_translator.c           # SQLite -> PostgreSQL SQL translation
├── sql_tr_*.c                 # Translation modules: functions, types, quotes, etc.
└── pg_*.c                     # PostgreSQL client, connection pool, statement cache
```

Platform-specific code reduced by 36% (2889 -> 1844 lines) through extraction of common modules.

## SQL Translation

The translator handles SQLite-specific syntax automatically:

| SQLite | PostgreSQL |
|--------|------------|
| `COLLATE NOCASE` | `LOWER()` comparisons |
| `WHERE column LIKE '%x%' COLLATE NOCASE` | `WHERE column ILIKE '%x%'` |
| `WHERE 0` / `WHERE 1` | `WHERE FALSE` / `WHERE TRUE` |
| `iif(cond, a, b)` | `CASE WHEN cond THEN a ELSE b END` |
| `strftime('%s', x)` | `EXTRACT(EPOCH FROM x)::bigint` |
| `IFNULL(a, b)` | `COALESCE(a, b)` |
| `title MATCH 'action -comedy'` | FTS with `!` negation |
| `title MATCH 'term1 AND term2'` | FTS with `&` operator |
| `title MATCH '"exact phrase"'` | FTS with `<->` adjacency |
| `?` placeholders | `$1, $2, ...` numbered params |

## Features

- **Connection pooling** — efficient reuse of PostgreSQL connections
- **SQL translation** — automatic SQLite -> PostgreSQL syntax conversion
- **Prepared statements** — query caching for performance
- **Schema initialization** — auto-creates PostgreSQL schema on first run
- **Circular reference protection** — triggers prevent self-referential parent_id crashes
- **Stack overflow protection** — multi-layer defense against crashes (see below)
- **Auto-build** — wrapper automatically rebuilds shim if dylib is missing

## Stack Protection

Plex uses small thread stacks (544KB) which can overflow during complex queries. The shim provides multi-layer protection:

| Layer | Threshold | Action |
|-------|-----------|--------|
| Worker delegation | < 400KB remaining | Delegate to 8MB worker thread |
| Hard protection (normal) | < 64KB remaining | Return SQLITE_NOMEM |
| Hard protection (worker) | < 32KB remaining | Return SQLITE_NOMEM |

This prevents stack overflow crashes that occurred with deep recursive queries (e.g., OnDeck with 218 recursive frames).

## PostgreSQL Type Mapping

The shim translates SQLite types to PostgreSQL equivalents:

- **INTEGER** -> INT4 (32-bit) or INT8 (64-bit based on context)
- **BIGINT** -> INT8 (64-bit)
- **Aggregate functions** (count, sum, max, min, avg) -> Declared as TEXT with 64-bit values

Aggregates are declared as TEXT to work around [SOCI Issue #1190](https://github.com/SOCI/soci/issues/1190) — Plex's ORM has a bug parsing BIGINT values from aggregate functions. The TEXT declaration forces SOCI to use text-to-integer conversion which works correctly. This is transparent to Plex.

## Database Triggers

The PostgreSQL schema includes triggers that maintain data integrity:

| Trigger | Table | Purpose |
|---------|-------|---------|
| `prevent_self_ref_parent` | metadata_items | Prevents `parent_id = id` (circular reference) |
| `check_cross_section_parent` | metadata_items | Prevents parent in different library section |
| `metadata_items_search_update` | metadata_items | Maintains title_sort from title |
| `metadata_items_set_available_at` | metadata_items | Sets available_at from created_at |
| `trg_fix_orphan_season` | metadata_items | Fixes seasons with no parent show |
| `trg_fix_orphan_season_media` | media_parts | Fixes orphan seasons via media part inserts |
| `statistics_media_reject_empty` | statistics_media | Rejects rows with NULL/0 timestamp |
| `trg_clean_statistics_resources` | statistics_resources | Periodic cleanup of old statistics |

Run `./scripts/doctor.sh` to check if all triggers are present and fix any missing ones.
