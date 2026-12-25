# immich-app

## Qué hace
Gestor de fotos/videos self-hosted (Immich). Compose oficial del proyecto:
`immich-server`, `immich-machine-learning`, `redis` y `database` (Postgres).

## Puertos
| Servicio (contenedor) | Puerto host | Puerto contenedor |
|---|---|---|
| immich-server | — | 2283 (sin puerto de host, expuesto vía `proxy`) |
| immich-machine-learning | — | — (sin puerto de host) |
| redis | — | — |
| database | — | — |

## Volúmenes
| Variable | Monta en | Descripción |
|---|---|---|
| `UPLOAD_LOCATION` | `/usr/src/app/upload` (immich-server) | Fotos/videos subidos |
| `BASE_DIR` | `/cache` (server, desde `${BASE_DIR}/cache`), `/cache` (ML, desde `${BASE_DIR}/model-cache`), `/var/lib/postgresql/data` (database, desde `${BASE_DIR}/pgdata`) | Cache del servidor, cache de ML y datos de Postgres |

Base de datos: Postgres 19 con VectorChord (imagen `ghcr.io/immich-app/postgres`
fijada en el compose; Immich v4 exige VectorChord >=0.4). Al subir de versión
mayor de Postgres, seguir la guía de migración de Immich (imagen `-upgrade`).

## Depende de
`immich-server` depende internamente de `redis` y `database` (mismo stack,
no cross-stack). Depende del stack `proxy` para exponerse hacia afuera vía
la red `immichapp-net`, que este stack crea y que
`proxy/docker-compose.yml` consume como `external: true`. Expuesto en
`https://photoskamehousecr.ddns.net` (dominio propio, no subcarpeta — ver
`../../proxy/README.md`).

**Orden de despliegue**: si `immichapp-net` todavía no existe en el host,
desplegar este stack primero (crea la red) antes de que `proxy` la
consuma como `external: true`, o el deploy de `proxy` va a fallar.

## Nombre del stack en Portainer
`immich-app` (asumido = nombre de carpeta, verificar contra la UI real).

## Variables de entorno
Este stack usa `env_file: ../../stack.env` — ver `../../docs/PORTAINER-SETUP.md`
sobre cómo ajustar la ruta relativa si se mueve el `docker-compose.yml`. Ver
también `.env.example` en esta carpeta.
