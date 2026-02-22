# plex-postgresql (Español)

Ejecuta Plex Media Server con PostgreSQL en lugar de SQLite. No necesitas modificar Plex.

Para la documentación completa en español, consulta [README.es.md](https://github.com/cgnl/plex-postgresql/blob/main/README.es.md) en el repositorio principal.

## Última versión: v0.9.40

- 299 tests unitarios (220 SQL + 41 shadow elimination + 17 connection isolation + 21 stmt cache) con CI en GitHub Actions
- **Fix stmt duplicado:** detección SQLSTATE 42P05, DEALLOCATE ALL al iniciar conexión (v0.9.40)
- **Recuperación stmt stale:** caché de prepared statements se invalida automáticamente tras reinicio de PG via SQLSTATE 26000 (v0.9.39)
- **Exec retry:** `sqlite3_exec` ahora tiene la misma lógica de recuperación y reintentos que `sqlite3_step` (Issue #8, v0.9.38)
- **Pool auto-grow:** el pool crece automáticamente cuando hay más hilos que slots configurados (Issue #9, v0.9.36)
- **Recuperación reinicio PostgreSQL:** Plex se recupera tras reinicio de PG sin reiniciar Plex (v0.9.34)
- Índice UNIQUE en blobs, corrige errores de upsert ON CONFLICT (v0.9.34)
- Docker fiabilidad: corregido crash en instalación limpia, flujo de claim, migración (v0.9.33)
- Eliminación de shadow SQLite: decltype y metadatos de columnas desde PostgreSQL (v0.9.32)
- Reconexión automática tras reinicio de PostgreSQL (v0.9.18)

## Plataformas

| Plataforma | Arquitectura | Estado |
|------------|-------------|--------|
| macOS | ARM64 (M1/M2/M3/M4) | ✅ Probado en producción |
| Linux | x86_64 | ✅ Binario precompilado |
| Linux | ARM64 | ✅ Binario precompilado |
| Docker | x86_64 + ARM64 | ✅ Soporte multi-arch |

## Inicio Rápido

### Docker (más fácil)

```bash
git clone https://github.com/cgnl/plex-postgresql.git
cd plex-postgresql
docker-compose up -d
```

Plex estará disponible en http://localhost:8080

### macOS

```bash
# 1. Instalar PostgreSQL
brew install postgresql@15
brew services start postgresql@15
createuser plex && createdb -O plex plex

# 2. Instalar shim
curl -L https://github.com/cgnl/plex-postgresql/releases/download/v0.9.38/plex-postgresql-v0.9.38-macos.zip -o /tmp/plex-pg.zip
mkdir -p /tmp/plex-pg && cd /tmp/plex-pg && unzip /tmp/plex-pg.zip
pkill -f "Plex Media Server" 2>/dev/null || true
./scripts/install_wrappers.sh

# 3. Iniciar Plex
open "/Applications/Plex Media Server.app"
```

### Linux

```bash
# 1. Instalar PostgreSQL
sudo apt install postgresql-15
sudo -u postgres createuser plex
sudo -u postgres createdb -O plex plex

# 2. Instalar shim
curl -L https://github.com/cgnl/plex-postgresql/releases/download/v0.9.38/plex-postgresql-v0.9.38-linux.zip -o /tmp/plex-pg.zip
mkdir -p /tmp/plex-pg && cd /tmp/plex-pg && unzip /tmp/plex-pg.zip
sudo mkdir -p /usr/local/lib/plex-postgresql
sudo install -m 755 db_interpose_pg-linux-$(uname -m).so /usr/local/lib/plex-postgresql/db_interpose_pg.so
sudo ./scripts/install_wrappers_linux.sh
sudo systemctl restart plexmediaserver
```

## ¿Por qué PostgreSQL?

- **Menos bloqueos** — escaneos y reproducción conviven mejor
- **Mejor para almacenamiento remoto** — útil con rclone y servicios en la nube
- **Mejor en bibliotecas grandes** — maneja catálogos grandes con más estabilidad
- **Herramientas conocidas** — `pg_dump` y clientes PostgreSQL para backup y revisión

## Migración

```bash
./scripts/migrate_sqlite_to_pg.sh   # SQLite → PostgreSQL
./scripts/migrate_pg_to_sqlite.sh   # PostgreSQL → SQLite (beta)
./scripts/doctor.sh                  # Verificar y reparar esquema + datos
```

## Configuración

| Variable | Predeterminado | Descripción |
|----------|----------------|-------------|
| `PLEX_PG_HOST` | localhost | Host de PostgreSQL (o directorio de socket como `/tmp`) |
| `PLEX_PG_PORT` | 5432 | Puerto de PostgreSQL |
| `PLEX_PG_DATABASE` | plex | Nombre de la base de datos |
| `PLEX_PG_USER` | plex | Usuario de la base de datos |
| `PLEX_PG_PASSWORD` | (vacío) | Contraseña de la base de datos |
| `PLEX_PG_SCHEMA` | plex | Nombre del esquema |
| `PLEX_PG_POOL_SIZE` | 50 | Tamaño inicial del pool (crece automáticamente hasta 200) |
| `PLEX_PG_IDLE_TIMEOUT` | 300 | Segundos antes de cerrar conexiones inactivas |
| `PLEX_PG_LOG_LEVEL` | 1 | 0=ERROR, 1=INFO, 2=DEBUG |

## Páginas del Wiki

- [Inicio](Home) — Página principal
- [Benchmarks](Benchmarks) — Comparación de rendimiento SQLite vs PostgreSQL
- [Cómo Funciona](How-It-Works) — Arquitectura, traducción SQL, protección de stack
- [Solución de Problemas](Troubleshooting) — Problemas comunes, depuración, limitaciones
- [Changelog](Changelog) — Historial de versiones

## Licencia

MIT — Ver [LICENSE](https://github.com/cgnl/plex-postgresql/blob/main/LICENSE)

---
*Proyecto no oficial, no afiliado con Plex Inc. Usar bajo tu propio riesgo.*
