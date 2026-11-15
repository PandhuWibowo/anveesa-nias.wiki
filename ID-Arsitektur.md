<!-- lang-bar -->
🌐 [English](EN-Architecture) · **Bahasa Indonesia** · [简体中文](ZH-Architecture) · [日本語](JA-Architecture)

# Arsitektur

## Gambaran besar

```mermaid
flowchart LR
  B[Browser<br/>Vue 3 SPA] -->|HTTPS + JWT| S[Nias server<br/>Go net/http]
  B -->|WebSocket ?token=| S
  S --> IDB[(Internal DB<br/>SQLite / Postgres / MySQL)]
  S --> C[(Cache<br/>Memory / Redis)]
  S -->|pool koneksi| UDB[(Database pengguna<br/>PG, MySQL, MSSQL, ...)]
  S -->|SSH tunnel| UDB
  S -->|SSH| H[Server: Docker, Nginx,<br/>Cron, SFTP]
  S -->|REST + kubeconfig| K[Kubernetes API]
  S -->|HTTP| X[Kafka, Redis, Mongo,<br/>ES, SLS, bucket, AI]
```

Satu binary Go menyajikan API **dan** file statis SPA (`web/dist`). Tidak ada service terpisah, tidak ada message queue, tidak ada worker. Itu membuat deploy sangat sederhana (satu container + satu database), dengan konsekuensi dibahas di [Kritik dan Saran](ID-Kritik-dan-Saran).

## Backend (`server/`)

| Bagian | Isi |
|---|---|
| `main.go` | `main()`, `registerRoutes()`, helper. ±2.200 baris, hampir semuanya registrasi route. Router `http.ServeMux` stdlib. |
| `config/config.go` | Semua konfigurasi dari env var. `DB_DRIVER` menerima `sqlite`, `postgres`, atau `mysql`. |
| `db/db.go` | Koneksi internal DB, ±180 statement `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE` yang dijalankan tiap boot, seed role dan admin. Variabel global `db.DB`. |
| `handlers/` | Satu file per fitur, setiap handler adalah fungsi yang mengembalikan `http.HandlerFunc`. File terbesar: `docker.go` (112 KB), `backup.go` (100 KB), `workflow_approval.go` (57 KB), `mongodb.go` (58 KB). |
| `middleware/` | `InjectUserContext` (JWT → context), `RequireAppPermission` / `RequireAnyAppPermission`, `RequireDbPermission`, CORS, security headers, recovery, rate limiter, enforcement MFA. |
| `cache/` | Interface `Store`: `MemoryStore` (default) atau `RedisStore`, fallback ke memori jika Redis tak terjangkau. |

### Alur sebuah request

```mermaid
sequenceDiagram
  participant UI as Browser
  participant MW as Middleware
  participant H as Handler
  participant P as Pool
  participant DB as DB pengguna
  UI->>MW: POST /api/connections/12/query
  MW->>MW: Recovery, SecurityHeaders, CORS, RateLimit
  MW->>MW: InjectUserContext (verifikasi JWT, sesi, MFA)
  MW->>MW: RequireAnyAppPermission("query.execute")
  MW->>H: ExecuteQuery
  H->>H: Klasifikasi SQL (baca/tulis, permission DbPerm yang dibutuhkan)
  H->>H: Cek approval workflow untuk tulis non-admin (409 jika perlu)
  H->>P: GetDBForUser(user, conn)
  P->>DB: Buka / pakai ulang *sql.DB (opsional via SSH tunnel)
  H->>DB: QueryContext / ExecContext
  H-->>UI: JSON {columns, rows, row_count, duration}
```

### Model permission (dua lapis)

1. **Permission aplikasi**: string seperti `connections.view`, `query.execute`, `dashboards.manage`, `kube.exec`, `cron.manage`. Disimpan per user/role, dicek oleh middleware sebelum handler.
2. **Permission DB**: tipe `DbPerm` (`select`, `insert`, `update`, `delete`, `create`, `alter`, `drop`) per koneksi per user. Untuk SQL, handler membaca kata kunci pertama statement untuk menentukan permission yang dibutuhkan.

Admin melewati sebagian besar pemeriksaan. Endpoint WebSocket (log stream, exec) mengautentikasi sendiri lewat `?token=` dengan bypass admin yang meniru middleware HTTP.

### Pool koneksi (`handlers/pool.go`)

- Map `entries[connID]` untuk login bersama koneksi, dan `userEntries["connID:userID"]` untuk koneksi yang memakai kredensial per user.
- Dibuka saat pertama dipakai, di-ping setiap kali diambil, ditutup saat koneksi diedit/dihapus.
- `MaxOpenConns` 10 (bersama) / 3 (per user), umur koneksi maksimum 30 menit.
- SSH tunnel dibuat per entry pool.

### Transaksi (`handlers/transaction.go`)

Transaksi interaktif (BEGIN/COMMIT/ROLLBACK dari UI) disimpan di map di memori proses. Artinya transaksi terikat ke satu instance server.

### Integrasi tanpa SDK berat

Beberapa integrasi sengaja ditulis tanpa SDK resmi supaya binary tetap kecil dan kontrol tetap penuh:
- **Kubernetes**: klien REST ringan yang mem-parse kubeconfig sendiri (client-cert atau token), tanpa `client-go`.
- **Alibaba SLS**: penandatanganan HMAC-SHA1 v1 dan dekompresi lz4 ditulis sendiri, meniru `aliyun-log-go-sdk`.
- **Cron**: tidak ada tabel; crontab dibaca dengan `crontab -l` dan ditulis lewat `crontab -` via SSH.

## Frontend (`web/src/`)

| Bagian | Isi |
|---|---|
| `router/index.ts` | Meta `requiresAuth` dan `requiredPermissionsAny`; navigasi dikirim ke audit. |
| `layouts/AppLayout.vue` | Sidebar place, tab per halaman (`SectionTabs.vue`), command palette (⌘K). |
| `navigation.ts` | Sumber kebenaran navigasi; setiap halaman ada di tepat satu section. |
| `views/` | Satu file besar per halaman. Banyak yang 30–160 KB. |
| `composables/` | `useAuth`, `useConnections`, `usePermissions`, `useSchema`, `useRedis`, dan lain-lain. |
| `i18n/` | i18n tanpa dependency, English + 简体中文, fallback ke English. |
| `styles/main.css` | Token desain (light/dark), kelas bersama. Arah desain ada di `DESIGN.md`. |

Library utama: Vue 3.5, Vue Router 5, Vite 8, CodeMirror 6, Monaco (dipakai di satu tempat), Vue Flow, xterm.js, naive-ui (dipakai di empat file), sql-formatter, axios.

## Deploy

- `Dockerfile` multi-stage, plus banyak varian compose di `deploy/compose/` (dev, prod, postgres, RDS MySQL/Postgres, Kafka, Cassandra).
- Konfigurasi minimum: `DB_DRIVER` + `DATABASE_URL` (SQLite cukup untuk mencoba), `JWT_SECRET` (≥32 karakter), `NIAS_ENCRYPTION_KEY` (tepat 32 karakter). `make secrets` membuatkan nilainya.
- Belum ada Helm chart, belum ada endpoint `/metrics`, `/livez`, `/readyz` untuk Nias sendiri.
