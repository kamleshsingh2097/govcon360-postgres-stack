# GovCon360 PostgreSQL Stack

A Docker Compose setup that runs a **single shared PostgreSQL 16 instance** for the GovCon360 platform. Instead of running a separate database server for every service, one Postgres container hosts multiple **isolated schemas**, each owned by its own dedicated role.

This repository is the standalone version of the Postgres part of the `job-infra` module in the [`jenkins-job-pipeline`](https://github.com/Smr2dhi/jenkins-job-pipeline) repository. The compose file, init script and variable names are kept identical, so the same files work both when run by hand and when deployed by the Jenkins pipeline.

| Service      | Schema       | Role              | Connects from            |
|--------------|--------------|-------------------|--------------------------|
| Liferay      | `liferay`    | `liferay_user`    | `app-liferay` container  |
| Spring Boot  | `springboot` | `springboot_user` | `app-springboot` container |
| Keycloak     | `keycloak`   | `keycloak_user`   | `app-keycloak` container |

> **Integrated pipeline:** the full GovCon360 platform (Jenkins pipeline with Postgres, Keycloak, Spring Boot, React, Liferay, API gateway and nginx) lives in [https://github.com/Smr2dhi/jenkins-job-pipeline](https://github.com/Smr2dhi/jenkins-job-pipeline). This repo is the standalone Postgres module that feeds the `job-infra` part of that pipeline.

## Why a shared instance?

- **Lower resource usage:** one Postgres process instead of three.
- **Simpler operations:** one container to back up, monitor, and upgrade (Jenkins takes a `pg_dumpall` backup before every deploy).
- **Still isolated:** each service has its own schema and login role, and the role's `search_path` is pinned to its own schema (plus `public`), so services don't see or clobber each other's tables by default.

## Architecture

```
                       Docker network: app-net
 ┌──────────────┐   ┌───────────────┐   ┌────────────────┐
 │ app-keycloak │   │ app-liferay   │   │ app-springboot │
 │  keycloak_*  │   │  liferay_*    │   │  springboot_*  │
 └──────┬───────┘   └───────┬───────┘   └────────┬───────┘
        │   JDBC (postgres-shared:5432/appdb)    │
        └───────────────────┼────────────────────┘
                            ▼
                 ┌───────────────────────┐
                 │ postgres-shared (PG16)│
                 │ db: appdb             │
                 │ schemas: keycloak,    │
                 │  springboot, liferay  │
                 └───────────────────────┘
                 host access: 127.0.0.1:5432 only
```

## Project structure

```
.
├── docker-compose.yml                       # Postgres 16 service on app-net
├── .env.example                             # Template for environment variables
├── postgres-init/
│   └── 01-init-users-and-schemas.sh         # Creates roles + schemas from .env values
├── .gitignore
└── .dockerignore
```

Files you create locally (git-ignored so secrets never get committed):

- `.env`

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (`docker compose`)
- The shared Docker network `app-net`:

```bash
docker network create app-net
```

(The Jenkins pipeline creates this network automatically if it does not exist.)

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/<your-org>/govcon360-postgres-stack.git
cd govcon360-postgres-stack
```

### 2. Create your `.env` file

```bash
cp .env.example .env
```

Edit `.env` and replace every `<CHANGE_ME_...>` placeholder with a strong password:

| Variable | Purpose |
|----------|---------|
| `POSTGRES_USER` | Superuser created by the Postgres image on first start (`postgres_admin`) |
| `POSTGRES_PASSWORD` | Password for the superuser |
| `POSTGRES_DB` | Default database that holds all the schemas (`appdb`) |
| `PG_HOST` / `PG_PORT` | Host name (`postgres-shared`) and port other containers use; `PG_PORT` is also the host port published on `127.0.0.1` |
| `LIFERAY_DB_*` | Role and password used by Liferay |
| `SPRINGBOOT_DB_*` | Role and password used by the Spring Boot app |
| `KEYCLOAK_DB_*` | Role and password used by Keycloak |
| `KC_SCHEMA` | Schema Keycloak stores its tables in (`keycloak`) |

> **No separate SQL file to edit.** The init script reads the role names and passwords straight from `.env`, so there is a single source of truth. The same values are what the application containers must use (Liferay's and Keycloak's compose files read `LIFERAY_DB_*` / `KEYCLOAK_DB_*` from this same `.env` in the pipeline).

### 3. Start the database

```bash
docker compose up -d
```

Check that it's healthy:

```bash
docker compose ps
docker compose logs -f postgres
```

## What the init script does

`postgres-init/01-init-users-and-schemas.sh` runs once, on the first start of an empty data volume. It:

1. Creates the `keycloak_user`, `springboot_user` and `liferay_user` login roles **only if they don't already exist** (safe to re-run manually).
2. Creates the `keycloak`, `springboot` and `liferay` schemas, each owned by its role.
3. Grants each role all privileges on `appdb`.
4. Sets each role's default `search_path` to `<its schema>, public`.

## Connecting

The database is published **only on the Docker host's loopback**: `127.0.0.1:5432`. Other containers on `app-net` reach it as `postgres-shared:5432`.

**As the admin (from the host):**

```bash
psql -h 127.0.0.1 -U postgres_admin -d appdb
```

**As a service role (example: Liferay):**

```bash
psql -h 127.0.0.1 -U liferay_user -d appdb
```

**JDBC URLs for the application containers:**

```
jdbc:postgresql://postgres-shared:5432/appdb?currentSchema=liferay
jdbc:postgresql://postgres-shared:5432/appdb?currentSchema=springboot
jdbc:postgresql://postgres-shared:5432/appdb?currentSchema=keycloak
```

To reach Postgres from another machine on the LAN, use an SSH tunnel to the host rather than exposing the port.

## How it works

`docker-compose.yml` defines one service:

- **Image:** `postgres:16-alpine`
- **Container name:** `postgres-shared` (Jenkins runs `docker exec postgres-shared pg_isready` and `pg_dumpall`, so don't rename it)
- **Restart policy:** `unless-stopped`
- **Config:** loaded from `.env`
- **Port:** `127.0.0.1:${PG_PORT:-5432}` on the host mapped to `5432` in the container
- **Network:** external network `app-net`, shared with Keycloak, Liferay, Spring Boot, the API gateway, React and nginx
- **Healthcheck:** `pg_isready` every 5 s (up to 15 retries); dependent services such as Keycloak wait on it
- **Volumes:**
  - `pgdata` (named volume) mounted at `/var/lib/postgresql/data` so data survives container restarts and re-creation
  - `./postgres-init` mounted read-only at `/docker-entrypoint-initdb.d` so the init script runs automatically on first startup

## How the pipeline uses it

In `jenkins-job-pipeline`, the **Verify Network & Postgres** stage runs before any other deploy:

1. Creates `app-net` if missing.
2. Starts `job-infra` if `postgres-shared` isn't running.
3. Waits for `pg_isready` against `appdb` as `postgres_admin`.
4. Takes a `pg_dumpall` backup into `backups/postgres/` and keeps the latest 10.

The **Job Infra** stage then brings up this Postgres service together with Keycloak, which uses the `keycloak` schema.

## Important: init scripts run only once

Postgres executes scripts in `/docker-entrypoint-initdb.d` **only when the data directory is empty**, i.e. the very first time the `pgdata` volume is initialised. Editing the script later will **not** change an existing database.

To re-run the init script from scratch (⚠️ **this deletes all data**):

```bash
docker compose down -v
docker compose up -d
```

To change things on an already-initialised database, connect with `psql` as the admin and run the SQL manually (for example, `ALTER ROLE liferay_user WITH PASSWORD '...';`).

## Common operations

```bash
# Stop the stack (data is preserved)
docker compose down

# View logs
docker compose logs -f postgres

# Open a psql shell inside the container
docker compose exec postgres psql -U postgres_admin -d appdb

# List schemas
docker compose exec postgres psql -U postgres_admin -d appdb -c '\dn'

# Back up everything (same command Jenkins uses)
docker exec postgres-shared pg_dumpall -U postgres_admin > backup.sql

# Restore a backup
docker compose exec -T postgres psql -U postgres_admin -d postgres < backup.sql
```

## Adding another service

1. Add the role and schema to `postgres-init/01-init-users-and-schemas.sh` (a new `IF NOT EXISTS ... CREATE ROLE`, a `CREATE SCHEMA IF NOT EXISTS`, a grant and an `ALTER ROLE ... SET search_path`).
2. Add `MYSERVICE_DB_USER` / `MYSERVICE_DB_PASSWORD` to `.env.example`.
3. For a fresh setup, bring the stack up as usual. For an existing database, run the equivalent SQL manually via `psql`.

## Security notes

- **Never commit `.env`.** It contains real passwords and is listed in `.gitignore`. The init script itself holds no secrets.
- Use strong, unique passwords for the admin and every service role.
- Port `5432` is bound to `127.0.0.1` only; containers use the private `app-net` network. Don't change this to `0.0.0.0` unless you also restrict access with a firewall.
- Back up the `pgdata` volume regularly; it holds all of your data.
- Backup and dump files (`*.sql.bak`, `*.dump`) are git-ignored to avoid leaking data.

## Troubleshooting

| Problem | Likely cause / fix |
|---------|--------------------|
| `network app-net declared as external, but could not be found` | Run `docker network create app-net`. |
| Init script didn't run | The `pgdata` volume already existed. Run `docker compose down -v` (deletes data) and start again. |
| `password authentication failed` for a service user | The password used by the app container doesn't match `*_DB_PASSWORD` in `.env` at the time the volume was first initialised. |
| Init fails with an empty `CREATE ROLE ... PASSWORD ''` | A `*_DB_*` variable is missing from `.env`. Fix it, then recreate the volume. |
| `port is already allocated` | Another Postgres is using 5432. Stop it or set `PG_PORT=5433` in `.env`. |
| App sees no tables / wrong schema | Check `currentSchema` in the JDBC URL and the role's `search_path`. |
| Can't connect from another machine | By design the port is loopback-only; use an SSH tunnel or connect from another container on `app-net`. |

## Related repositories

| Repository | Purpose |
|------------|---------|
| [jenkins-job-pipeline](https://github.com/Smr2dhi/jenkins-job-pipeline) | Integrated pipeline that deploys the whole platform (`job-infra` contains this Postgres service plus Keycloak) |
| `govcon360-liferay-docker` | Standalone Liferay DXP module; connects to this database with the `liferay_user` role |
