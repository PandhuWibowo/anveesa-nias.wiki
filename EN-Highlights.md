<!-- lang-bar -->
🌐 **English** · [[Bahasa Indonesia|ID-Bagian-Paling-Menyenangkan]] · [[简体中文|ZH-Highlights]] · [[日本語|JA-Highlights]]

# Highlights

It isn't all debt. Some parts of Nias are well designed, pleasant to read, and fun to extend. If you're a new contributor and want to feel the "soul" of the project, start here.

## 1. Cron without tables (`handlers/cron.go`, `CronView.vue`)

The most elegant decision in the codebase. Instead of storing cron jobs in the Nias database and syncing them to servers (which always ends with two sources of truth), Nias reads `crontab -l` and writes via `crontab -` over SSH directly. The result:
- Jobs that already exist on the server show up immediately.
- Validation is done by `crontab` itself, and its errors are passed to the UI.
- Disabling a job = commenting it out, so the file stays human-readable.
- `runSSHCommand` treats a non-zero exit code as an *outcome*, not a transport error. A small detail that shows good judgement.

Fun next steps: revision history and rollback (#285), plus detecting changes made outside Nias.

## 2. DB Users & Grants: plan first, then run

Every grant change is first turned into exact SQL batches grouped by target database, then the user chooses: *preview*, *apply*, or *request* (as an approval request). PostgreSQL requires schema/table-level GRANTs to run inside the database concerned, and that's handled cleanly. Approval statements carry a `-- nias:db-access database=<db>` marker so the executor knows where to run them.

This "plan → preview → apply/request" pattern deserves to become the standard for every risky action in Nias: Kubernetes writes (#283), data grid edits (#279), Nginx and Docker.

## 3. Integrations without SDKs

- **Kubernetes** without `client-go`: a home-grown kubeconfig parser and REST client. The binary stays small and the behaviour can be read end to end.
- **Alibaba SLS** without an SDK: HMAC-SHA1 v1 signing and lz4 written by hand, with tests (`sls_test.go`).

Re-implementing just enough of a protocol is a fun exercise, and the result is easy to debug.

## 4. Approval workflows as the backbone

Approval isn't a separate feature; it's the backbone for write queries, data scripts, DB grants and more. A 409 `approval_required` response listing the applicable workflows is a clean contract between backend and UI. Wiring a new tool into approvals usually takes very little code.

## 5. Code comments that explain *why*

An example in `query.go`: comments explain why `firstSQLKeyword` is used instead of `HasPrefix` (SQL can begin with a `--` comment), and why a failed `USE` must stop the request. Comments like these preserve context that can't be read from the code. Keep that culture.

## 6. "Place" navigation + ⌘K

One file (`navigation.ts`) drives the sidebar, tabs and command palette at once, including permissions and drivers. Adding a page means adding one entry. A connection place that renames itself after the active driver ("PostgreSQL", "Redis", "Kafka") keeps a product this big feeling light.

## 7. Dependency-free i18n

A hundred lines of code, keys typed from `en.ts`, English fallback, browser language detection. Enough and no more. Adding Bahasa Indonesia (#259) is a perfect first task for a new contributor.

## 8. SFTP that takes permissions seriously

Upload, rename, delete, compress and extract all have a sudo elevation path with automatic retry in the UI, and uploads can be paused, resumed and cancelled. The 1.0.1–1.2.0 changelog is a good example of small iterations solving real problems one at a time.
