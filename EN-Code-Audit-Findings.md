<!-- lang-bar -->
🌐 **English** · [Bahasa Indonesia](ID-Temuan-Audit-Kode) · [简体中文](ZH-Code-Audit-Findings) · [日本語](JA-Code-Audit-Findings)

# Code Audit Findings

Notes from reading the code in November 2026 (commit `eb89414`). Each finding names a file location and has an issue. Findings that are security-sensitive and could be abused are **not** written here; see the last section.

## Query execution path (`server/handlers/query.go`, `pool.go`)

This is the most important path in the product, and it's where the most serious bugs cluster.

| # | Finding | Impact | Issue |
|---|---|---|---|
| 1 | `GetDB` opens a new connection, then overwrites the pool entry without re-checking. Parallel requests to a cold connection open several `*sql.DB`; all but the last leak, SSH tunnels included. | Socket leaks to customer DBs; `max_connections` can run out | #239 |
| 2 | `poolEntry.lastUsed` is written but never read. No idle reaper. | Connections and tunnels live until the server restarts | #240 |
| 3 | Every `GetDB` call pings first. | One extra round trip per request, noticeable over SSH or across regions | #241 |
| 4 | `USE <database>` runs on the `*sql.DB` pool, then the query also runs on the pool. They can land on different physical connections. | MySQL/SQL Server queries can run in the wrong database | #242 |
| 5 | SELECT results are loaded fully into memory with no row cap. | `SELECT *` on a large table can OOM the server for everyone | #243 |
| 6 | `rows.Scan` errors are skipped with `continue`. | Rows vanish silently, `row_count` is wrong | #244 |
| 7 | No query cancel and no default statement timeout. | Runaway queries hold locks indefinitely | #245 |

## Security and hardening (safe to discuss publicly)

| # | Finding | Issue |
|---|---|---|
| 8 | No `http.MaxBytesReader` anywhere; JSON bodies are decoded directly. | #246 |
| 9 | JWTs passed via `?token=` for streams and WebSockets (`docker.go`, `cloud_storage.go`, kube). Tokens end up in proxy logs and browser history. | #249 |
| 10 | Every SSH client uses `ssh.InsecureIgnoreHostKey()` (`pool.go`, `docker.go`, `connection_public_tunnels.go`). | #250 |
| 11 | JWT stored in `localStorage`, 72-hour default lifetime, no refresh token. | #251 |
| 12 | No way to rotate `NIAS_ENCRYPTION_KEY`. | #272 |

## Repo hygiene and tooling

| # | Finding | Issue |
|---|---|---|
| 13 | Compiled binary `server/nias` (19 MB) is committed to git. | #247 |
| 14 | `.env.example` set `DB_PATH=data.db`, which nothing reads, and had no `DB_DRIVER`, so the driver defaulted to `postgres` and the server refused to start ("DATABASE_URL is required"). SQLite itself works. *Fixed in `.env.example`.* | #248 |
| 15 | `npm run lint` and `make lint` call ESLint, but ESLint and Prettier are **not** in `devDependencies` and have no config files. Linting is effectively broken. | #252 |
| 16 | CI only runs `go test ./...` and `npm run build`. No `go vet`, `-race`, `govulncheck` or npm audit. | #252 |
| 17 | `web/` has both `bun.lock` and `package-lock.json`, plus another `package-lock.json` at the root. They have already drifted once (commit `abb2cc3`). | #253 |
| 18 | ~180 inline migration statements with no version table. | #257 |

## Frontend

| # | Finding | Issue |
|---|---|---|
| 19 | Zero frontend tests. Complex logic such as the crontab parser in `CronView.vue` is untested. | #254 |
| 20 | Giant view files: `KafkaView.vue` 159 KB, `DockerView.vue` 150 KB, `LaravelQueueView.vue` 145 KB, `BackupView.vue` 133 KB. | #256 |
| 21 | Two code editors: CodeMirror in 5 files, Monaco (very heavy) in 1. | (see Critique) |
| 22 | Pinia is installed in `main.ts` but there are no stores at all. | (see Critique) |
| 23 | The project convention says components call composables, not axios, yet 53 view files use axios directly. | (see Critique) |
| 24 | `en.ts` has only ~100 lines of keys; most UI text is still hard-coded English. | #258 |

## Architecture

| # | Finding | Issue |
|---|---|---|
| 25 | The pool, transactions, WebSocket sessions and scheduler all live in process memory. The scheduler has no leader election, so two replicas run every job twice. | #270 |
| 26 | `main.go` is ~2,200 lines of route registration and a conflict hotspot for every PR. | #255 |

## Security findings reported privately

Some findings in the SQL authorization path and in transaction isolation between users could be abused. Their details are deliberately **not** in this public wiki; they are handled through a GitHub Security Advisory as described in `SECURITY.md`. If you find something similar, report it privately, not in a public issue.
