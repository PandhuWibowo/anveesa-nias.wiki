<!-- lang-bar -->
🌐 **English** · [Bahasa Indonesia](ID-Roadmap) · [简体中文](ZH-Roadmap) · [日本語](JA-Roadmap)

# Roadmap

Every item below has an issue (#239–#288). The order is a proposal: **harden first, then expand.**

## Phase 1: A solid golden path (highest priority)

Goal: no more queries that crash the server, run in the wrong database, or silently lose rows.

| Issue | Title |
|---|---|
| #239 | Duplicate, leaked pools on parallel first use |
| #240 | Reap idle connections and SSH tunnels |
| #241 | Avoid pinging on every request |
| #242 | `USE database` and the query on the same connection |
| #243 | Row cap for SELECT results |
| #244 | Don't swallow scan errors |
| #245 | Query cancel + statement timeout |
| #246 | Request body size limit |

## Phase 2: Engineering foundations

Goal: contributors can move fast without fear of breaking things.

| Issue | Title |
|---|---|
| #247 | Remove the 19 MB binary from the repo |
| #248 | Fix `.env.example` so it starts out of the box (done) |
| #252 | CI: vet, lint, race, govulncheck |
| #253 | One JS package manager |
| #254 | Frontend tests (Vitest) |
| #255 | Split route registration out of `main.go` |
| #256 | Split giant views |
| #257 | Versioned migrations |

## Phase 3: Enterprise-ready

Goal: Nias is fit to install in an organisation with a security team.

| Issue | Title |
|---|---|
| #249 | Stop putting JWTs in query strings |
| #250 | Verify SSH host keys |
| #251 | Move the token out of localStorage + refresh tokens |
| #260 | OIDC SSO |
| #261 | LDAP / Active Directory |
| #262 | API tokens and service accounts |
| #263 | Passkeys / WebAuthn |
| #264 | Just-in-time DB access |
| #265 | Column masking |
| #268 | Audit retention + SIEM export |
| #269 | Record and replay terminal sessions |
| #272 | Encryption key rotation |

## Phase 4: Operations and scale

| Issue | Title |
|---|---|
| #266 | Prometheus metrics + `/livez` `/readyz` |
| #267 | OpenAPI spec |
| #270 | Multiple replicas (scheduler leader election) |
| #271 | Official Helm chart |
| #273 | Configuration as code |
| #288 | One-command demo mode |

## Phase 5: User experience

| Issue | Title |
|---|---|
| #258 | Move hard-coded text into locale files |
| #259 | Bahasa Indonesia |
| #276 | Editor tabs with persisted drafts |
| #277 | EXPLAIN visualisation |
| #278 | Parameterised saved queries |
| #279 | Preview SQL before saving grid edits |
| #280 | SQL + Markdown notebooks |
| #281 | ER diagram export (SVG/PNG/DBML/Mermaid) |
| #282 | Global schema search in ⌘K |

## Phase 6: Ecosystem expansion

| Issue | Title |
|---|---|
| #274 | ClickHouse |
| #275 | BigQuery and Snowflake |
| #283 | Kubernetes write actions |
| #284 | Exec-plugin kubeconfigs (EKS, GKE, AKS) |
| #285 | Crontab revision history |
| #286 | Verify backups with test restores |
| #287 | Public status page from Uptime |

## Earlier open issues

- #238 RedisInsight-style features
- #227 AI integration
- #61 OpenBao integration

## Good for new contributors

Look for the `good first issue` label: #244, #247, #248, #252, #253, #258, #259, #281.
