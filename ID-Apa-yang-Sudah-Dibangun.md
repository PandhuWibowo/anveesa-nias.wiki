<!-- lang-bar -->
🌐 [[English|EN-Whats-Built]] · **Bahasa Indonesia** · [[简体中文|ZH-Whats-Built]] · [[日本語|JA-Whats-Built]]

# Apa yang Sudah Dibangun

Navigasi Nias dibagi menjadi beberapa *place* di sidebar. Setiap place punya halaman yang tampil sebagai tab di atas panel konten. Semuanya didefinisikan di `web/src/navigation.ts` (`NAV_SECTIONS`). ⌘K membuka command palette untuk lompat ke halaman mana pun.

## Linimasa singkat

| Tanggal | Tonggak |
|---|---|
| 15 Apr 2026 | Commit pertama: DB client, sesi, koneksi |
| Apr–Jun 2026 | Redis, MongoDB, Kafka, Laravel Queue, MFA wajib, ABAC, alert ke sistem luar (issue #32–#58) |
| 28 Jul 2026 | **1.0.0**: repo disiapkan untuk open source (governance, template issue, SECURITY.md, CI) |
| Jul 2026 | 1.0.x–1.2.0: SFTP dengan sudo elevation, upload yang bisa di-pause, preview & extract arsip |
| Agu–Nov 2026 | Multibahasa (#208), approval workflow yang diperkaya (#215), Alibaba SLS (#220), DB Users & Grants (#229) |

## 1. Koneksi (place bernama sesuai driver koneksi aktif)

Place ini berubah sesuai jenis koneksi yang dipilih. Alat yang muncul difilter berdasarkan `drivers`.

**Database relasional (PostgreSQL, MySQL/MariaDB, SQL Server, SQLite)**
- **SQL Studio**: jelajah tabel, editor SQL (CodeMirror + sql-formatter), autocomplete berbasis skema, history, snippet, multi-exec, transaksi, import, edit data per baris.
- **Objects**: index, view, function, trigger.
- **ER diagram** (Vue Flow) dan **Schema diff** antar koneksi/lingkungan.
- **Row history**: log perubahan per baris.
- **Sessions**: sesi aktif dan koneksi eksternal.
- **Logs**: slow log, error log, SQL audit, termasuk sumber cloud (RDS dan sejenisnya).
- **DB Users & Grants** (PostgreSQL/MySQL): matriks privilege, wizard "Grant access", default privileges. Setiap perubahan direncanakan dulu jadi SQL yang bisa di-*preview*, di-*apply*, atau diajukan sebagai *approval request*.
- **Replication** (publication/subscription PostgreSQL) dan **Parameters** (`pg_settings` + `ALTER SYSTEM`).

**NoSQL & messaging**
- **Redis**: scan dan inspeksi key, operasi per tipe data.
- **Memcache**: baca, tulis, flush.
- **MongoDB**: koleksi, dokumen, import/export.
- **Cassandra**: keyspace dan CQL.
- **Kafka**: topic, partisi, consumer group, produce/consume pesan.
- **Laravel queue**: pending, delayed, reserved, failed job, retry, dan alert job gagal.

**Search, log, dan storage**
- **Indices** dan **Policies** untuk Elasticsearch/OpenSearch (ILM, template, alokasi shard), plus watcher.
- **Logs** untuk Alibaba Cloud SLS: logstore, query dengan histogram, baris yang bisa di-expand. Klien ditulis sendiri tanpa SDK.
- **Files**: browse bucket object storage, pindah dan transfer antar bucket.

## 2. Analytics

- **Overview** dan **Dashboards**: tabel, KPI, bar, horizontal bar, line, area, scatter, pie, donut. Export ke PDF/PNG/Excel/CSV/SQL/JSON, link publik, embed via iframe.
- **Saved queries** dengan folder dan berbagi.
- **Ask your data**: analitik berbantuan AI. Provider diatur lewat `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL`.

## 3. Changes (manajemen perubahan)

- **Approvals** dan **Approval rules**: workflow multi-langkah. Query tulis dari non-admin yang terkena aturan otomatis butuh persetujuan.
- **Change sets**: kelompokkan perubahan DDL/DML untuk di-review sebelum dijalankan.
- **Data scripts** dan **Script requests**: skrip data yang diajukan lalu dijalankan setelah disetujui.

## 4. Automation

- **Schedules**: query terjadwal ala cron.
- **Pipelines**: data pipeline antar sumber.
- **Backups**: backup dan restore ke bucket, dengan penanganan kolom tambahan, index, savepoint, dan penulisan ulang nama database saat restore.
- **Watchers**: pemantauan kondisi data.

## 5. Monitoring

- **Health**, **Query performance**, **Logs (Discover)**, **Uptime**, **Infra metrics** (dengan anotasi dan alert), dan **Audit log**.

## 6. Infrastructure

- **Servers** (SSH hosts): host bersama yang dipakai Docker, Nginx, Cron, dan SFTP.
- **Docker**: container, image, volume, network, compose, terminal exec.
- **Nginx**: kelola config, toggle site, stream log, inspeksi sertifikat, kesehatan fleet.
- **Cron**: manajer crontab *native* yang membaca dan menyunting crontab server langsung lewat SSH, tanpa tabel di database Nias.
- **Files** (SFTP): upload dengan pause/resume, sudo elevation, kompres/ekstrak arsip.
- **Kubernetes** dan **Clusters**: tampilan ala Lens (read-only) untuk node, workload, service, config, event, log live, describe YAML, dan terminal exec.

## 7. Settings

- **Connections** (dengan connection templates), **Users**, **Roles**, **Access groups**, **Alert channels**, **Alert history**, **AI provider**, **Security** (MFA wajib, kebijakan sesi).

## Benang merah di semua fitur

1. **Satu model permission**: permission aplikasi (84 string) + permission DB per koneksi per operasi SQL.
2. **Satu audit log**: navigasi halaman pun dicatat (`/api/audit/access`).
3. **Approval di mana-mana**: query, data script, grant DB, dan perubahan berisiko lain bisa diarahkan ke workflow yang sama.
4. **Kredensial terenkripsi**: password DB, kunci SSH, kubeconfig, dan access key cloud disimpan terenkripsi AES dengan `NIAS_ENCRYPTION_KEY`.
