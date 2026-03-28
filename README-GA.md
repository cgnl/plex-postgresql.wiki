# plex-postgresql (Gaeilge)

Rith Plex Media Server le PostgreSQL in áit SQLite. Ní gá Plex a athrú.

Le haghaidh na doiciméadachta iomlána as Gaeilge, féach [README.ga.md](https://github.com/cgnl/plex-postgresql/blob/main/README.ga.md) sa phríomh-stór.

## Eisiúint is déanaí: v1.2.0

- **92% laghdú unsafe** — díthagairtí pointeoir amh 806→59. Loighic ghnó sábháilte i Rust; unsafe teoranta don teorainn FFI.
- **Sceitheadh cuimhne deisithe (1.8GB→59MB)** — sceitheadh PGresult, ródú idirbheart, glantachán cached_result.
- **3 deadlock réitithe** — mutex ceangail athchúrsach, cosc ABBA, deisiú convoy.
- **11 rás sonraí deisithe** — cuntóirí adamhacha, seqlocks, OnceLock, réiteach crúcaí luath.
- **Clippy glan** — nialas rabhadh le `-D warnings`.
- CI iomlán in GitHub Actions (clippy, tástálacha macOS + Linux, tógálacha ilardán)

## Ardáin

| Ardán | Ailtireacht | Stádas |
|-------|------------|--------|
| macOS | ARM64 (M1/M2/M3/M4) | ✅ Tástáilte i dtáirgeadh |
| Linux | x86_64 | ✅ Réamhthiomsaithe |
| Linux | ARM64 | ✅ Réamhthiomsaithe |
| Docker | x86_64 + ARM64 | ✅ Tacaíocht ilardán |

## Tús Tapa

```bash
git clone https://github.com/cgnl/plex-postgresql.git
cd plex-postgresql
docker compose up -d
```

Tuilleadh: [README.ga.md](https://github.com/cgnl/plex-postgresql/blob/main/README.ga.md)
