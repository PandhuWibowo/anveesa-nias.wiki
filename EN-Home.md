<!-- lang-bar -->
🌐 **English** · [[Bahasa Indonesia|ID-Beranda]] · [[简体中文|ZH-Home]] · [[日本語|JA-Home]]

# Anveesa Nias Wiki

**Anveesa Nias** is an open-source, MIT-licensed *internal developer platform* (IDP): one web app for engineering teams that need to manage databases, run SQL safely, build dashboards, watch their infrastructure, and audit who did what.

This wiki is an honest record of the project: what has been built, how the architecture works today, where it hurts, what deserves criticism, which parts are the most fun to work on, and where it is heading.

## Nias in numbers (November 2026)

| | |
|---|---|
| Project age | First commit 15 April 2026, about 7 months |
| Commits | 319 |
| Stable releases | 1.0.0 on 28 July 2026, latest 1.2.0 |
| Backend | Go 1.25, ~67,000 lines, stdlib `net/http`, no framework |
| Frontend | Vue 3 + Vite + TypeScript, ~95,000 lines |
| Pages (views) | 60+ `.vue` files in `web/src/views/` |
| API route registrations | ~124 in `server/main.go` |
| App permissions | 84 constants in `handlers/models.go` |
| Systems you can connect | PostgreSQL, MySQL/MariaDB, SQL Server, SQLite, MongoDB, Cassandra, Redis, Memcache, Kafka, Elasticsearch/OpenSearch, Alibaba SLS, object storage, Docker, Nginx, Kubernetes, SSH servers |
| UI languages | English, 简体中文 |

## Pages

1. **[[What's Been Built|EN-Whats-Built]]**: a tour of every feature, grouped by sidebar *place*.
2. **[[Architecture|EN-Architecture]]**: how the backend, frontend, permissions, connection pool and integrations work today.
3. **[[Code Audit Findings|EN-Code-Audit-Findings]]**: everything found while reading the code, with file locations.
4. **[[Pain Points|EN-Pain-Points]]**: what hurts for users, operators and contributors.
5. **[[Critique and Recommendations|EN-Critique-and-Recommendations]]**: what deserves criticism and what to do about it.
6. **[[Highlights|EN-Highlights]]**: the designs worth being proud of, and the most fun parts to extend.
7. **[[Roadmap|EN-Roadmap]]**: what will be built, linked to issues #239–#288.
8. **[[Contributor Guide|EN-Contributor-Guide]]**: running the project locally and the traps to know about.

## The one-paragraph summary

Nias is already very **broad**: almost everything usually spread across DBeaver, RedisInsight, Kafka UI, Portainer, Lens, Metabase and a cron panel lives in one place, under one permission model and one audit log. Its biggest strength is *governance*: approval workflows, per-operation SQL permissions, and auditing across every tool. Its weaknesses are the flip side of that speed: giant files, inline migrations, in-process state, zero frontend tests, and a few bugs in the query execution path. The next six months are better spent **deepening and hardening** than adding new tools.
