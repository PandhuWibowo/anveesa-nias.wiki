<!-- lang-bar -->
🌐 **English** · [Bahasa Indonesia](ID-Arsitektur) · [简体中文](ZH-Architecture) · [日本語](JA-Architecture)

# Architecture

## Big picture

```mermaid
flowchart LR
  B[Browser<br/>Vue 3 SPA] -->|HTTPS + JWT| S[Nias server<br/>Go net/http]
  B -->|WebSocket ?token=| S
  S --> IDB[(Internal DB<br/>SQLite / Postgres / MySQL)]
  S --> C[(Cache<br/>Memory / Redis)]
  S -->|connection pool| UDB[(User databases<br/>PG, MySQL, MSSQL, ...)]
  S -->|SSH tunnel| UDB
  S -->|SSH| H[Servers: Docker, Nginx,<br/>Cron, SFTP]
  S -->|REST + kubeconfig| K[Kubernetes API]
  S -->|HTTP| X[Kafka, Redis, Mongo,<br/>ES, SLS, buckets, AI]
```

A single Go binary serves the API **and** the SPA's static files (`web/dist`). No separate services, no message queue, no workers. That makes deployment very simple (one container + one database), with consequences discussed in [Critique and Recommendations](EN-Critique-and-Recommendations).

## Backend (`server/`)

| Part | Contents |
|---|---|
| `main.go` | `main()`, `registerRoutes()`, helpers. ~2,200 lines, almost all route registration. Stdlib `http.ServeMux` router. |
| `config/config.go` | All configuration from env vars. `DB_DRIVER` accepts `sqlite`, `postgres` or `mysql`. |
| `db/db.go` | Internal DB connection, ~180 `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE` statements run on every boot, seeded roles and admin. Global `db.DB`. |
| `handlers/` | One file per feature; each handler is a function returning `http.HandlerFunc`. Largest: `docker.go` (112 KB), `backup.go` (100 KB), `mongodb.go` (58 KB), `workflow_approval.go` (57 KB). |
| `middleware/` | `InjectUserContext` (JWT → context), `RequireAppPermission` / `RequireAnyAppPermission`, `RequireDbPermission`, CORS, security headers, recovery, rate limiter, MFA enforcement. |
| `cache/` | `Store` interface: `MemoryStore` (default) or `RedisStore`, falling back to memory if Redis is unreachable. |

### Life of a request

```mermaid
sequenceDiagram
  participant UI as Browser
  participant MW as Middleware
  participant H as Handler
  participant P as Pool
  participant DB as User DB
  UI->>MW: POST /api/connections/12/query
  MW->>MW: Recovery, SecurityHeaders, CORS, RateLimit
  MW->>MW: InjectUserContext (verify JWT, session, MFA)
  MW->>MW: RequireAnyAppPermission("query.execute")
  MW->>H: ExecuteQuery
  H->>H: Classify SQL (read/write, required DbPerm)
  H->>H: Check approval workflows for non-admin writes (409 if needed)
  H->>P: GetDBForUser(user, conn)
  P->>DB: Open / reuse *sql.DB (optionally via SSH tunnel)
  H->>DB: QueryContext / ExecContext
  H-->>UI: JSON {columns, rows, row_count, duration}
```

### Permission model (two layers)

1. **App permissions**: strings like `connections.view`, `query.execute`, `dashboards.manage`, `kube.exec`, `cron.manage`. Stored per user/role, checked by middleware before the handler.
2. **DB permissions**: the `DbPerm` type (`select`, `insert`, `update`, `delete`, `create`, `alter`, `drop`) per connection per user. For SQL, the handler reads the statement's first keyword to decide which permission is required.

Admins skip most checks. WebSocket endpoints (log streams, exec) authenticate themselves via `?token=` with an admin bypass mirroring the HTTP middleware.

### Connection pool (`handlers/pool.go`)

- `entries[connID]` map for the connection's shared login, and `userEntries["connID:userID"]` for connections using per-user credentials.
- Opened on first use, pinged on every fetch, closed when a connection is edited or deleted.
- `MaxOpenConns` 10 (shared) / 3 (per user), max connection lifetime 30 minutes.
- One SSH tunnel per pool entry.

### Transactions (`handlers/transaction.go`)

Interactive transactions (BEGIN/COMMIT/ROLLBACK from the UI) are kept in an in-process map, so a transaction is tied to one server instance.

### Integrations without heavy SDKs

Some integrations deliberately skip the official SDK to keep the binary small and the behaviour fully under control:
- **Kubernetes** without `client-go`: a lightweight REST client that parses kubeconfig itself (client cert or token).
- **Alibaba SLS**: HMAC-SHA1 v1 signing and lz4 decompression written by hand, mirroring `aliyun-log-go-sdk`.
- **Cron**: no tables; the crontab is read with `crontab -l` and written via `crontab -` over SSH.

## Frontend (`web/src/`)

| Part | Contents |
|---|---|
| `router/index.ts` | `requiresAuth` and `requiredPermissionsAny` meta; navigation is sent to the audit log. |
| `layouts/AppLayout.vue` | Place sidebar, per-page tabs (`SectionTabs.vue`), command palette (⌘K). |
| `navigation.ts` | Single source of truth for navigation; every page lives in exactly one section. |
| `views/` | One large file per page. Many are 30–160 KB. |
| `composables/` | `useAuth`, `useConnections`, `usePermissions`, `useSchema`, `useRedis`, and more. |
| `i18n/` | Dependency-free i18n, English + 简体中文, falling back to English. |
| `styles/main.css` | Design tokens (light/dark) and shared classes. Design direction lives in `DESIGN.md`. |

Main libraries: Vue 3.5, Vue Router 5, Vite 8, CodeMirror 6, Monaco (used in one place), Vue Flow, xterm.js, naive-ui (used in four files), sql-formatter, axios.

## Deployment

- Multi-stage `Dockerfile`, plus many compose variants in `deploy/compose/` (dev, prod, postgres, RDS MySQL/Postgres, Kafka, Cassandra).
- Minimum config: `DB_DRIVER` + `DATABASE_URL` (SQLite works for a quick trial), `JWT_SECRET` (≥32 chars), `NIAS_ENCRYPTION_KEY` (exactly 32 chars). `make secrets` generates them.
- No Helm chart yet, and no `/metrics`, `/livez`, `/readyz` endpoints for Nias itself.
