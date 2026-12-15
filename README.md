# GovCon360 PostgreSQL Stack

A Docker Compose setup that runs a **single shared PostgreSQL 16 instance** for the GovCon360 platform. Instead of running a separate database server for every service, one Postgres container hosts multiple **isolated schemas**, each owned by its own dedicated role.

| Service      | Schema       | Role              |
|--------------|--------------|-------------------|
| Liferay      | `liferay`    | `liferay_user`    |
| Spring Boot  | `springboot` | `springboot_user` |
| Keycloak     | `keycloak`   | `keycloak_user`   |

## Why a shared instance?

- **Lower resource usage:** one Postgres process instead of three.
- **Simpler operations:** one container to back up, monitor, and upgrade.
- **Still isolated:** each service has its own schema and login role, and the role's `search_path` is pinned to its own schema, so services don't see or clobber each other's tables by default.

## Project structure

```
.
├── docker-compose.yml               # Postgres 16 service definition
├── .env.example                     # Template for environment variables
├── init/
│   └── 01-init-schemas.sql.example  # Template for schema/role bootstrap SQL
├── .gitignore
└── .dockerignore
```

Files you create locally (both are git-ignored so secrets never get committed):

- `.env`
- `init/01-init-schemas.sql`

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (`docker compose`)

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

```env
POSTGRES_USER=postgres_admin
POSTGRES_PASSWORD=<CHANGE_ME_ADMIN_PASSWORD>
POSTGRES_DB=appdb

LIFERAY_DB_USER=liferay_user
LIFERAY_DB_PASSWORD=<CHANGE_ME_LIFERAY_PASSWORD>

SPRINGBOOT_DB_USER=springboot_user
SPRINGBOOT_DB_PASSWORD=<CHANGE_ME_SPRINGBOOT_PASSWORD>

KEYCLOAK_DB_USER=keycloak_user
KEYCLOAK_DB_PASSWORD=<CHANGE_ME_KEYCLOAK_PASSWORD>
```

| Variable | Purpose |
|----------|---------|
| `POSTGRES_USER` | Superuser created by the Postgres image on first start |
| `POSTGRES_PASSWORD` | Password for the superuser |
| `POSTGRES_DB` | Default database that holds all the schemas |
| `LIFERAY_DB_*` | Credentials Liferay uses to connect |
| `SPRINGBOOT_DB_*` | Credentials the Spring Boot app uses to connect |
| `KEYCLOAK_DB_*` | Credentials Keycloak uses to connect |

> **Note:** Only the `POSTGRES_*` variables are consumed by the Postgres image itself. The `*_DB_USER` / `*_DB_PASSWORD` values are a convenient single source of truth for the credentials your application containers should use, and they must **match** the roles and passwords you set in the init SQL (next step).

### 3. Create the init SQL

```bash
cp init/01-init-schemas.sql.example init/01-init-schemas.sql
```

Edit `init/01-init-schemas.sql` and replace each `<CHANGE_ME>` with the same password you set for that service in `.env`. For each service the script:

1. Creates a login role (e.g. `liferay_user`)
2. Creates a schema owned by that role (e.g. `liferay`)
3. Sets the role's default `search_path` to its schema
4. Grants the role all privileges on that schema

```sql
CREATE ROLE liferay_user WITH LOGIN PASSWORD 'your-strong-password';
CREATE SCHEMA IF NOT EXISTS liferay AUTHORIZATION liferay_user;
ALTER ROLE liferay_user SET search_path TO liferay;
GRANT ALL PRIVILEGES ON SCHEMA liferay TO liferay_user;
```

The same pattern is repeated for `springboot_user` and `keycloak_user`.

### 4. Start the database

```bash
docker compose up -d
```

Check that it's healthy:

```bash
docker compose ps
docker compose logs -f postgres
```

## Connecting

The database is exposed on `localhost:5432`.

**As the admin:**

```bash
psql -h localhost -U postgres_admin -d appdb
```

**As a service role (example: Liferay):**

```bash
psql -h localhost -U liferay_user -d appdb
```

**JDBC URLs for your applications:**

```
jdbc:postgresql://<host>:5432/appdb?currentSchema=liferay
jdbc:postgresql://<host>:5432/appdb?currentSchema=springboot
jdbc:postgresql://<host>:5432/appdb?currentSchema=keycloak
```

When the application containers are on the same Docker network as this stack, use the container name `postgres-shared` as the host instead of `localhost`.

## How it works

`docker-compose.yml` defines one service:

- **Image:** `postgres:16`
- **Container name:** `postgres-shared`
- **Restart policy:** `unless-stopped`
- **Config:** loaded from `.env`
- **Port:** `5432` on the host mapped to `5432` in the container
- **Volumes:**
  - `pgdata` (named volume) mounted at `/var/lib/postgresql/data` so data survives container restarts and re-creation
  - `./init` mounted at `/docker-entrypoint-initdb.d` so any `.sql` / `.sh` scripts in it run automatically on first startup

## Important: init scripts run only once

Postgres executes scripts in `/docker-entrypoint-initdb.d` **only when the data directory is empty**, i.e. the very first time the `pgdata` volume is initialised. Editing `01-init-schemas.sql` later will **not** change an existing database.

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

# Back up the whole database
docker compose exec postgres pg_dump -U postgres_admin appdb > backup.sql

# Restore a backup
docker compose exec -T postgres psql -U postgres_admin -d appdb < backup.sql
```

## Adding another service

1. Add a new block to `init/01-init-schemas.sql` (and to `init/01-init-schemas.sql.example` for the template):

   ```sql
   CREATE ROLE myservice_user WITH LOGIN PASSWORD '<CHANGE_ME>';
   CREATE SCHEMA IF NOT EXISTS myservice AUTHORIZATION myservice_user;
   ALTER ROLE myservice_user SET search_path TO myservice;
   GRANT ALL PRIVILEGES ON SCHEMA myservice TO myservice_user;
   ```

2. Add `MYSERVICE_DB_USER` / `MYSERVICE_DB_PASSWORD` to `.env.example`.
3. For a fresh setup, bring the stack up as usual. For an existing database, run the SQL manually via `psql`.

## Security notes

- **Never commit `.env` or `init/01-init-schemas.sql`.** Both contain real passwords and are already listed in `.gitignore`.
- Use strong, unique passwords for the admin and every service role.
- Port `5432` is published to the host. In production, either remove the `ports` mapping and let applications reach Postgres over a private Docker network, or bind it to localhost only (`"127.0.0.1:5432:5432"`) and restrict access with a firewall.
- Back up the `pgdata` volume regularly; it holds all of your data.
- Backup and dump files (`*.sql.bak`, `*.dump`) are git-ignored to avoid leaking data.

## Troubleshooting

| Problem | Likely cause / fix |
|---------|--------------------|
| Init script didn't run | The `pgdata` volume already existed. Run `docker compose down -v` (deletes data) and start again. |
| `password authentication failed` for a service user | The password in your app config doesn't match the one in `init/01-init-schemas.sql`. |
| `role "liferay_user" already exists` | The init script ran twice against an existing database. Remove the volume or skip the duplicate statements. |
| `port is already allocated` | Another Postgres is using 5432. Stop it or change the host port, e.g. `"5433:5432"`. |
| App sees no tables / wrong schema | Check `currentSchema` in the JDBC URL and the role's `search_path`. |

## License

Add your license information here.
