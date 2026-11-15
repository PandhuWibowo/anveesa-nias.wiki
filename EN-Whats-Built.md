<!-- lang-bar -->
🌐 **English** · [[Bahasa Indonesia|ID-Apa-yang-Sudah-Dibangun]] · [[简体中文|ZH-Whats-Built]] · [[日本語|JA-Whats-Built]]

# What's Been Built

Nias navigation is split into *places* in the sidebar. Each place has pages shown as tabs across the top of the content panel. All of it is defined in `web/src/navigation.ts` (`NAV_SECTIONS`). ⌘K opens a command palette to jump to any page.

## Short timeline

| Date | Milestone |
|---|---|
| 15 Apr 2026 | First commit: DB client, sessions, connections |
| Apr–Jun 2026 | Redis, MongoDB, Kafka, Laravel Queue, enforced MFA, ABAC, alerts to external systems (issues #32–#58) |
| 28 Jul 2026 | **1.0.0**: repo prepared for open source (governance, issue templates, SECURITY.md, CI) |
| Jul 2026 | 1.0.x–1.2.0: SFTP with sudo elevation, pausable uploads, archive preview and extract |
| Aug–Nov 2026 | Multi-language (#208), richer approval workflows (#215), Alibaba SLS (#220), DB Users & Grants (#229) |

## 1. Connection (the place named after the active connection's driver)

This place changes with the selected connection type. Tools are filtered by `drivers`.

**Relational databases (PostgreSQL, MySQL/MariaDB, SQL Server, SQLite)**
- **SQL Studio**: table browser, SQL editor (CodeMirror + sql-formatter), schema-aware autocomplete, history, snippets, multi-exec, transactions, import, row-level editing.
- **Objects**: indexes, views, functions, triggers.
- **ER diagram** (Vue Flow) and **Schema diff** across connections/environments.
- **Row history**: per-row change log.
- **Sessions**: live sessions and external connections.
- **Logs**: slow log, error log, SQL audit, including cloud sources (RDS and similar).
- **DB Users & Grants** (PostgreSQL/MySQL): privilege matrix, "Grant access" wizard, default privileges. Every change is first planned into SQL you can *preview*, *apply*, or submit as an *approval request*.
- **Replication** (PostgreSQL publications/subscriptions) and **Parameters** (`pg_settings` + `ALTER SYSTEM`).

**NoSQL & messaging**
- **Redis**: scan and inspect keys, per-type operations.
- **Memcache**: read, write, flush.
- **MongoDB**: collections, documents, import/export.
- **Cassandra**: keyspaces and CQL.
- **Kafka**: topics, partitions, consumer groups, produce/consume messages.
- **Laravel queue**: pending, delayed, reserved and failed jobs, retries, failed-job alerts.

**Search, logs and storage**
- **Indices** and **Policies** for Elasticsearch/OpenSearch (ILM, templates, shard allocation), plus watchers.
- **Logs** for Alibaba Cloud SLS: logstores, queries with a histogram, expandable rows. The client is hand-written, no SDK.
- **Files**: browse object storage buckets, move and transfer between buckets.

## 2. Analytics

- **Overview** and **Dashboards**: table, KPI, bar, horizontal bar, line, area, scatter, pie, donut. Export to PDF/PNG/Excel/CSV/SQL/JSON, public links, iframe embeds.
- **Saved queries** with folders and sharing.
- **Ask your data**: AI-assisted analytics. Provider set via `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL`.

## 3. Changes (change management)

- **Approvals** and **Approval rules**: multi-step workflows. Write queries from non-admins that match a rule automatically require approval.
- **Change sets**: group DDL/DML changes for review before running.
- **Data scripts** and **Script requests**: data scripts that are submitted, then run once approved.

## 4. Automation

- **Schedules**: cron-style scheduled queries.
- **Pipelines**: data pipelines between sources.
- **Backups**: backup and restore to buckets, handling added columns, indexes, savepoints and database renames on restore.
- **Watchers**: data condition monitoring.

## 5. Monitoring

- **Health**, **Query performance**, **Logs (Discover)**, **Uptime**, **Infra metrics** (with annotations and alerts), and **Audit log**.

## 6. Infrastructure

- **Servers** (SSH hosts): shared hosts used by Docker, Nginx, Cron and SFTP.
- **Docker**: containers, images, volumes, networks, compose, exec terminal.
- **Nginx**: config management, site toggling, log streaming, certificate inspection, fleet health.
- **Cron**: a *native* crontab manager that reads and edits the server's crontab live over SSH, with no tables in the Nias database.
- **Files** (SFTP): pause/resume uploads, sudo elevation, compress/extract archives.
- **Kubernetes** and **Clusters**: a Lens-style (read-only) view of nodes, workloads, services, config, events, live logs, YAML describe, and an exec terminal.

## 7. Settings

- **Connections** (with connection templates), **Users**, **Roles**, **Access groups**, **Alert channels**, **Alert history**, **AI provider**, **Security** (enforced MFA, session policy).

## The common thread

1. **One permission model**: app permissions (84 strings) + per-connection DB permissions per SQL operation.
2. **One audit log**: even page navigation is recorded (`/api/audit/access`).
3. **Approvals everywhere**: queries, data scripts, DB grants and other risky changes can route through the same workflows.
4. **Encrypted credentials**: DB passwords, SSH keys, kubeconfigs and cloud access keys are stored AES-encrypted with `NIAS_ENCRYPTION_KEY`.
