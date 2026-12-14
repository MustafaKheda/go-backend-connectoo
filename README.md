# Go Connect — Backend (Phase 1)

Phase 1 foundation for the service marketplace modular monolith API.

## Stack

- Go
- [chi](https://github.com/go-chi/chi) router
- PostgreSQL (`pgx` driver via `database/sql`)
- [golang-migrate](https://github.com/golang-migrate/migrate) for SQL migrations
- Native PostgreSQL for desktop development

## Project layout

```text
├── cmd/api/              # Application entrypoint
├── internal/
│   ├── app/              # HTTP server and routes
│   ├── config/           # Environment configuration
│   ├── platform/         # Database, logger
│   └── shared/           # Response helpers, errors, middleware
├── migrations/           # Sequential SQL migrations
├── docs/                 # Backend documentation
├── vendor/               # Go dependencies for offline builds
└── Makefile
```

## Desktop quick start

Install Go 1.26.3, PostgreSQL server and client tools, and the PostgreSQL-enabled
`migrate` CLI before going offline. Run the commands below from the repository
root in a macOS or Linux shell. The checked-in `vendor/` directory supplies the
Go dependencies.

```sh
export GOTOOLCHAIN=local GOPROXY=off
go version
go build -mod=vendor ./...
go test -mod=vendor ./...
```

For a first-time setup, create a cluster owned by your desktop user. It listens
only on a Unix socket inside a private directory. Keep the printed directory
path to restart this cluster in a later session.

```sh
export PGHOST=$(mktemp -d /tmp/connectoo-pg.XXXXXXXX)
echo "$PGHOST"
initdb -D "$PGHOST/data" -U connectoo --auth-local=trust --auth-host=reject
pg_ctl -D "$PGHOST/data" -l "$PGHOST/server.log" -o "-k $PGHOST -c listen_addresses=''" -w start
createdb -U connectoo connectoo
```

Apply the migrations and run the API in the same shell. If the CLI was installed
with Go, add its bin directory to your PATH first.

```sh
export PATH="$(go env GOPATH)/bin:$PATH"
export DATABASE_URL="postgresql://connectoo@/connectoo?host=$PGHOST&sslmode=disable"
export JWT_ACCESS_SECRET=$(openssl rand -hex 32)
export JWT_REFRESH_SECRET=$(openssl rand -hex 32)
migrate -path migrations -database "$DATABASE_URL" up
go run -mod=vendor ./cmd/api
```

From another terminal, run `curl -fsS http://localhost:8080/api/v1/health`.
Stop the API with Ctrl-C, then stop PostgreSQL with
`pg_ctl -D "$PGHOST/data" -m fast -w stop`. To restart, set `PGHOST` to the
saved directory and repeat the start command. The temporary cluster is for
disposable development data and may be removed by the OS.

## Azure (full-stack testing)

Deploy API, database, storage, and all four web apps on Azure:

```bash
# Single VM demo: docs/DEPLOYMENT_AZURE.md
# Single VM in VNet (Postgres + Next.js private): docs/DEPLOYMENT_AZURE_VPC.md
cp deploy/azure/env.example .env   # on the VM, then edit
bash deploy/azure/setup-vm.sh
```

## Makefile commands

| Command | Description |
|---------|-------------|
| `make seed` | Populate demo data + write `docs/SEED_DATA.xlsx` |
| `make db-clean` | Remove demo seed data (`@yopmail.com` + legacy `@demo.go-connect.local`) |
| `make db-refresh` | Wipe demo data and re-seed (`db-clean` + `seed` in one step) |
| `make dev-up` | Start Docker, migrations, API, and all 4 web apps |
| `make dev-down` | Stop API and all web dev servers |
| `make run` | Start the API server |
| `make test` | Run all Go tests |
| `make migrate-up` | Apply migrations |
| `make migrate-down` | Roll back one migration |

## API

### `GET /api/v1/health`

Success (`200`):

```json
{
  "success": true,
  "message": "Service is healthy",
  "data": {
    "status": "ok",
    "database": "up"
  }
}
```

Failure when database is unreachable (`503`):

```json
{
  "success": false,
  "message": "Service is unhealthy",
  "error": "HEALTH_CHECK_FAILED"
}
```

## Environment variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | yes | — | PostgreSQL connection string |
| `HTTP_PORT` | no | `8080` | HTTP listen port |
| `APP_ENV` | no | `development` | Environment name |
| `LOG_LEVEL` | no | `info` | `debug`, `info`, `warn`, `error` |
| `DB_MAX_OPEN_CONNS` | no | `10` | Max open DB connections |
| `DB_MAX_IDLE_CONNS` | no | `5` | Max idle DB connections |
| `DB_CONN_MAX_LIFETIME_SEC` | no | `300` | Connection max lifetime |

## API documentation

When `APP_ENV` is not `production`, the server serves:

| URL | Description |
|-----|-------------|
| `/api/v1/docs/` | Swagger UI (try endpoints in the browser) |
| `/api/v1/docs/openapi.yaml` | OpenAPI 3.0 spec |

The spec source lives at `internal/app/spec/openapi.yaml`. Update it when you add endpoints.

For `/auth/me` in Swagger UI: run **Login** or **Register**, copy `data.tokens.access_token`, click **Authorize**, paste `Bearer <token>` (or just the token if the UI adds the prefix).

## Phase 2

- Auth module (JWT access/refresh) — implemented
- Users and roles — implemented

## Later phases

- sqlc query generation wired to migrations
- Request validation helpers
- Graceful config for production secrets
