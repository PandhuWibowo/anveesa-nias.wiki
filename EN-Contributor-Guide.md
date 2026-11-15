<!-- lang-bar -->
🌐 **English** · [Bahasa Indonesia](ID-Panduan-Kontributor) · [简体中文](ZH-Contributor-Guide) · [日本語](JA-Contributor-Guide)

# Contributor Guide

## Running locally

```bash
cp .env.example .env
make secrets            # generate JWT_SECRET and NIAS_ENCRYPTION_KEY
# set DATABASE_URL and DB_DRIVER=postgres (or mysql)
make install            # npm install + go mod tidy
make dev                # backend :8080 + frontend :5173
```

Need an internal database quickly? `deploy/compose/docker-compose.dev-postgres.yml` provides PostgreSQL.

## Traps to know about

- **The internal DB can be `sqlite`, `postgres` or `mysql`.** The default `.env.example` uses SQLite (`DATABASE_URL=data.db`), which is the quickest way to start.
- **`npm run lint` doesn't work yet** because ESLint isn't in `devDependencies` (#252). Use `npm run type-check` for now.
- **There are two lockfiles** in `web/`. CI uses `npm ci`, so update `package-lock.json` (#253).
- **Migrations**: new tables/columns are added in `server/db/db.go` as idempotent statements (`IF NOT EXISTS`). Make sure they're safe to run repeatedly.
- **`NIAS_ENCRYPTION_KEY` must be exactly 32 characters.** Changing it makes stored credentials undecryptable.

## Adding a feature

1. **Backend**: create `server/handlers/<feature>.go`; handlers return `http.HandlerFunc`. Register routes in `main.go` with `requireAny(handlers.PermX)`.
2. **Permissions**: add a constant in `handlers/models.go`, and to the role seeds in `db/db.go` if needed.
3. **Frontend**: create a view in `web/src/views/`, a route in `router/index.ts`, and one entry in `navigation.ts` (exactly one section, with `permissionsAny`, plus `drivers` for connection tools).
4. **UI**: read `DESIGN.md`. Use `EmptyState.vue` for empty states and `ConnectionGate.vue` for pages that need a connection.
5. **Text**: use `t('key')` and add keys to `locales/en.ts`.
6. **Risky actions**: follow the *plan → preview → apply/request* pattern and hook into approval workflows.

## Tests

```bash
cd server && go test ./...
cd server && go test -run TestName ./handlers
cd web && npm run type-check
```

Many backend tests have a `_local_test.go` suffix and need a local database.

## Reporting security issues

Don't open a public issue. Follow `SECURITY.md` and use a GitHub Security Advisory.
