<!-- lang-bar -->
🌐 **English** · [[Bahasa Indonesia|ID-Kritik-dan-Saran]] · [[简体中文|ZH-Critique-and-Recommendations]] · [[日本語|JA-Critique-and-Recommendations]]

# Critique and Recommendations

This critique targets decisions, not people. Most of it is the fair price of building fast; now is the time to pay some of that debt back.

## 1. Breadth first, depth later

**Critique.** In seven months Nias grew to 60+ pages and 15+ kinds of systems. That's remarkable, but the most central path (SQL execution) still has pool bugs, no row cap, no cancel, and SQL classification that only reads the first keyword. Users forgive missing features; they don't forgive a query that ran in the wrong database.

**Recommendation.** Define a "golden path" that must be flawless before adding new tools: log in → pick a connection → run SQL → see results → audit. Freeze new features for one release cycle and finish #239–#246. For SQL classification, use a real parser (e.g. `pg_query_go` for PostgreSQL, `vitess/sqlparser` for MySQL) and reject multi-statement input unless explicitly allowed.

## 2. All state lives in process memory

**Critique.** The pool, transactions, WebSocket sessions and the scheduler all live in one process. For a single instance that's simple and fast, but it closes the door on HA. The organisations that need governance most are exactly the ones that need HA most.

**Recommendation.**
- Scheduler: leader election with an advisory lock in the internal DB (`pg_try_advisory_lock` / `GET_LOCK`). A small change with a big payoff.
- Interactive transactions: bind them to their owner (user + session) with an idle timeout; document sticky sessions.
- Pool: add an idle reaper and `singleflight` for opening connections.

## 3. Giant files and a `main.go` that monopolises routes

**Critique.** 100–160 KB views and a 2,200-line `main.go` make every change expensive to review and prone to conflicts. They also block testing, because there are no small units to test.

**Recommendation.** A consistent per-feature layout:
```
server/handlers/kafka/        handlers + routes.go (RegisterRoutes)
web/src/features/kafka/       KafkaView.vue (thin) + components/ + useKafka.ts + kafka.spec.ts
```
Start with the most frequently touched features. A simple rule for new PRs: a `.vue` file over 40 KB may not grow any further.

## 4. Conventions written down but not enforced

**Critique.** CLAUDE.md says components call composables, yet 53 views call axios directly. `make lint` exists, but ESLint isn't installed. `DESIGN.md` says there's one accent colour, but nothing checks it. Conventions that machines don't enforce slowly disappear.

**Recommendation.** Install ESLint + Prettier with a minimal config, run them in CI in *warn* mode first, then *error* per directory once it's clean. Add a `no-restricted-imports` rule for axios in `views/`.

## 5. Half-finished dependencies

**Critique.**
- **Two editors**: CodeMirror in five places, Monaco in one. Monaco adds several MB to the bundle for a single page.
- **Pinia** installed with no stores.
- **naive-ui** used in four files, while everything else uses the custom design system in `main.css`.
- **Two JS lockfiles.**

**Recommendation.** Pick CodeMirror (already dominant, light, good SQL support). Remove Pinia, or consistently move global state from composables into stores; pick one. Replace the four naive-ui usages with in-house components so there's one design system. Pick npm or bun.

## 6. Unversioned database migrations

**Critique.** Running ~180 statements on every boot and relying on "try the ALTER, ignore the error" gets dangerous once the schema starts evolving (renaming columns, changing types, backfilling data).

**Recommendation.** Embed numbered SQL files with `embed.FS`, a `schema_migrations` table, and a `nias migrate status|up` command. Baseline migration = the current schema.

## 7. Documentation scattered across places and languages

**Critique.** There's the README (English), `docs/` (mixed English and Indonesian, with several `*_FIX.md` files that read more like work notes), `docs/on-going/` and `plan/to-do/` (Indonesian class trees), `AGENT.md`, `CLAUDE.md`, and `RDS_FILES_CHECKLIST.txt` at the root. A newcomer can't tell what's current.

**Recommendation.** The README covers "what it is and how to run it", this wiki covers context and decisions, and `docs/` holds only maintained user guides. Move work notes into issues or delete them. Keep English as the primary language of public docs, with translations alongside.

## 8. Security as a product feature

**Critique.** Nias holds the keys to production databases, servers and clusters, which makes it a high-value target. Some defaults (unverified host keys, tokens in URLs, tokens in `localStorage`, no body size limit) are reasonable for a prototype, but not for a tool that sells governance.

**Recommendation.** Treat security as a *flagship feature*: a "Security posture" page in Settings showing status (MFA enforced? SSO on? when was the key last rotated? host keys verified?). Finish #246 and #249–#251 before promoting Nias for production.

## 9. Telemetry and community trust

For an open-source project that holds credentials, trust is everything. Anything that sends data outward should be explained in the README, switch off with one env var, and ideally be opt-in. Write the policy down in this wiki before the feature ships.
