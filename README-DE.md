# plex-postgresql (Deutsch)

Plex Media Server mit PostgreSQL statt SQLite betreiben. Keine Plex-Aenderungen noetig.

Fuer die vollstaendige Dokumentation auf Deutsch, siehe [README.de.md](https://github.com/cgnl/plex-postgresql/blob/main/README.de.md) im Haupt-Repository.

## Aktuelle Version: v1.2.0

- **92% Unsafe-Reduktion** — Rohzeiger-Dereferenzierungen 806→59. Geschaeftslogik Rust-sicher; unsafe auf FFI-Grenze beschraenkt.
- **Speicherleck behoben (1.8GB→59MB)** — PGresult-Leck, Transaktionsrouting, cached_result-Bereinigung.
- **3 Deadlocks beseitigt** — rekursiver Verbindungs-Mutex, ABBA-Praevention, Konvoi-Behebung.
- **11 Data Races behoben** — atomare Zaehler, Seqlocks, OnceLock, fruehe Hook-Aufloesung.
- **Clippy sauber** — null Warnungen mit `-D warnings`.

## Schnellstart

```bash
git clone https://github.com/cgnl/plex-postgresql.git
cd plex-postgresql
docker compose up -d
```

Mehr: [README.de.md](https://github.com/cgnl/plex-postgresql/blob/main/README.de.md)
