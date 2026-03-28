# plex-postgresql (Esperanto)

Rulu Plex Media Server kun PostgreSQL anstataŭ SQLite. Neniuj Plex-ŝanĝoj bezonataj.

Por la plena dokumentado en Esperanto, vidu [README.eo.md](https://github.com/cgnl/plex-postgresql/blob/main/README.eo.md) en la ĉefa deponejo.

## Plej nova versio: v1.2.0

- **92% redukto de unsafe** — krudaj montrilaj dereferencoj 806→59. Komerca logiko Rust-sekura; unsafe limigita al FFI-limo.
- **Memorliko riparita (1.8GB→59MB)** — PGresult-liko, transakcio-direktado, cached_result-purigado.
- **3 ŝlosblokadoj forigitaj** — rekursa konekt-mutex, ABBA-prevento, konvojo-riparo.
- **11 datenaj raskondiĉoj riparitaj** — atomaj nombriloj, seqlocks, OnceLock, frua hoko-rezolucio.
- **Clippy pura** — nul avertoj kun `-D warnings`.

## Rapidkomenco

```bash
git clone https://github.com/cgnl/plex-postgresql.git
cd plex-postgresql
docker compose up -d
```

Pliaj: [README.eo.md](https://github.com/cgnl/plex-postgresql/blob/main/README.eo.md)
