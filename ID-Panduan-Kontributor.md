<!-- lang-bar -->
🌐 [English](EN-Contributor-Guide) · **Bahasa Indonesia** · [简体中文](ZH-Contributor-Guide) · [日本語](JA-Contributor-Guide)

# Panduan Kontributor

## Menjalankan secara lokal

```bash
cp .env.example .env
make secrets            # buat JWT_SECRET dan NIAS_ENCRYPTION_KEY
# isi DATABASE_URL dan DB_DRIVER=postgres (atau mysql)
make install            # npm install + go mod tidy
make dev                # backend :8080 + frontend :5173
```

Butuh database internal cepat? `deploy/compose/docker-compose.dev-postgres.yml` menyediakan PostgreSQL.

## Jebakan yang perlu diketahui

- **Database internal bisa `sqlite`, `postgres`, atau `mysql`.** `.env.example` bawaan memakai SQLite (`DATABASE_URL=data.db`), cara tercepat untuk mulai.
- **`npm run lint` belum jalan** karena ESLint belum ada di `devDependencies` (#252). Pakai `npm run type-check` untuk sementara.
- **Ada dua lockfile** di `web/`. CI memakai `npm ci`, jadi perbarui `package-lock.json` (#253).
- **Migrasi**: tabel/kolom baru ditambahkan di `server/db/db.go` sebagai statement idempoten (`IF NOT EXISTS`). Pastikan aman dijalankan berulang kali.
- **`NIAS_ENCRYPTION_KEY` harus tepat 32 karakter.** Mengubahnya membuat kredensial tersimpan tidak bisa didekripsi.

## Menambah fitur

1. **Backend**: buat `server/handlers/<fitur>.go`, handler mengembalikan `http.HandlerFunc`. Daftarkan route di `main.go` dengan `requireAny(handlers.PermX)`.
2. **Permission**: tambah konstanta di `handlers/models.go`, tambahkan ke seed role di `db/db.go` bila perlu.
3. **Frontend**: buat view di `web/src/views/`, route di `router/index.ts`, dan satu entry di `navigation.ts` (tepat satu section, dengan `permissionsAny` dan `drivers` bila alat koneksi).
4. **UI**: baca `DESIGN.md`. Pakai `EmptyState.vue` untuk kondisi kosong dan `ConnectionGate.vue` untuk halaman yang butuh koneksi.
5. **Teks**: gunakan `t('key')` dan tambahkan kunci ke `locales/en.ts`.
6. **Aksi berisiko**: ikuti pola *plan → preview → apply/request* dan hubungkan ke approval workflow.

## Tes

```bash
cd server && go test ./...
cd server && go test -run TestNama ./handlers
cd web && npm run type-check
```

Banyak tes backend bersufiks `_local_test.go` dan membutuhkan database lokal.

## Melaporkan masalah keamanan

Jangan buka issue publik. Ikuti `SECURITY.md` dan gunakan GitHub Security Advisory.
