<!-- lang-bar -->
🌐 [English](EN-Code-Audit-Findings) · **Bahasa Indonesia** · [简体中文](ZH-Code-Audit-Findings) · [日本語](JA-Code-Audit-Findings)

# Temuan Audit Kode

Catatan dari membaca kode pada November 2026 (commit `eb89414`). Setiap temuan menyebut lokasi file dan sudah dibuatkan issue. Temuan yang menyangkut keamanan dan bisa disalahgunakan **tidak** ditulis di sini; lihat bagian terakhir.

## Jalur eksekusi query (`server/handlers/query.go`, `pool.go`)

Ini jalur terpenting di produk, dan di sinilah bug paling serius berkumpul.

| # | Temuan | Dampak | Issue |
|---|---|---|---|
| 1 | `GetDB` membuka koneksi baru lalu menimpa entry pool tanpa cek ulang. Request paralel ke koneksi yang belum hangat membuka beberapa `*sql.DB`; semua kecuali yang terakhir bocor, termasuk SSH tunnel-nya. | Kebocoran socket ke DB pelanggan, `max_connections` bisa habis | #239 |
| 2 | `poolEntry.lastUsed` ditulis tapi tidak pernah dibaca. Tidak ada reaper koneksi idle. | Koneksi dan tunnel hidup sampai server restart | #240 |
| 3 | Setiap `GetDB` melakukan `Ping` dulu. | Satu round-trip ekstra per request, terasa lewat SSH/lintas region | #241 |
| 4 | `USE <database>` dijalankan di `*sql.DB` (pool), lalu query dijalankan juga di pool. Keduanya bisa jatuh ke koneksi fisik berbeda. | Query MySQL/SQL Server bisa berjalan di database yang salah | #242 |
| 5 | Hasil SELECT dimuat seluruhnya ke memori, tanpa batas baris. | `SELECT *` di tabel besar bisa membuat server OOM untuk semua pengguna | #243 |
| 6 | Error `rows.Scan` di-`continue` tanpa laporan. | Baris hilang diam-diam, `row_count` salah | #244 |
| 7 | Tidak ada cancel query dan tidak ada statement timeout default. | Query liar menahan lock tanpa batas | #245 |

## Keamanan dan hardening (aman untuk dibahas publik)

| # | Temuan | Issue |
|---|---|---|
| 8 | Tidak ada `http.MaxBytesReader` di mana pun; body JSON di-decode langsung. | #246 |
| 9 | JWT dikirim lewat `?token=` untuk stream dan WebSocket (`docker.go`, `cloud_storage.go`, kube). Token masuk ke log proxy dan history browser. | #249 |
| 10 | Semua klien SSH memakai `ssh.InsecureIgnoreHostKey()` (`pool.go`, `docker.go`, `connection_public_tunnels.go`). | #250 |
| 11 | JWT disimpan di `localStorage`, umur default 72 jam, tanpa refresh token. | #251 |
| 12 | Tidak ada mekanisme rotasi `NIAS_ENCRYPTION_KEY`. | #272 |

## Kebersihan repo dan tooling

| # | Temuan | Issue |
|---|---|---|
| 13 | Binary hasil build `server/nias` (19 MB) ter-commit di git. | #247 |
| 14 | `.env.example` berisi `DB_PATH=data.db` yang tidak dibaca kode mana pun dan tidak punya `DB_DRIVER`, sehingga driver jatuh ke `postgres` dan server gagal start ("DATABASE_URL is required"). SQLite sendiri berfungsi. *Sudah diperbaiki di `.env.example`.* | #248 |
| 15 | `npm run lint` dan `make lint` memanggil ESLint, tetapi ESLint dan Prettier **tidak ada** di `devDependencies` dan tidak ada file konfigurasinya. Perintah lint sebenarnya rusak. | #252 |
| 16 | CI hanya menjalankan `go test ./...` dan `npm run build`. Tidak ada `go vet`, `-race`, `govulncheck`, atau audit npm. | #252 |
| 17 | `web/` punya `bun.lock` dan `package-lock.json`; ada juga `package-lock.json` di root. Sudah pernah drift (commit `abb2cc3`). | #253 |
| 18 | Migrasi inline ±180 statement tanpa tabel versi. | #257 |

## Frontend

| # | Temuan | Issue |
|---|---|---|
| 19 | Nol tes frontend. Logika rumit seperti parser crontab di `CronView.vue` tidak teruji. | #254 |
| 20 | File view raksasa: `KafkaView.vue` 159 KB, `DockerView.vue` 150 KB, `LaravelQueueView.vue` 145 KB, `BackupView.vue` 133 KB. | #256 |
| 21 | Dua editor kode: CodeMirror dipakai di 5 file, Monaco (sangat berat) di 1 file. | (lihat Kritik) |
| 22 | Pinia dipasang di `main.ts` tetapi tidak ada store sama sekali. | (lihat Kritik) |
| 23 | Konvensi proyek menyebut komponen memanggil composable, bukan axios langsung, tetapi 53 file view memakai axios langsung. | (lihat Kritik) |
| 24 | `en.ts` hanya ±100 baris kunci; sebagian besar teks UI masih hard-coded bahasa Inggris. | #258 |

## Arsitektur

| # | Temuan | Issue |
|---|---|---|
| 25 | Pool, transaksi, sesi WebSocket, dan scheduler hidup di memori proses. Scheduler tidak punya leader election, jadi dua replika akan menjalankan job dua kali. | #270 |
| 26 | `main.go` ±2.200 baris registrasi route, titik konflik untuk setiap PR. | #255 |

## Temuan keamanan yang dilaporkan secara privat

Ada beberapa temuan di jalur otorisasi eksekusi SQL dan isolasi transaksi antar pengguna yang bisa disalahgunakan. Detailnya sengaja **tidak** ditulis di wiki publik. Temuan ini ditangani lewat GitHub Security Advisory sesuai `SECURITY.md`. Jika kamu menemukan hal serupa, laporkan secara privat, jangan lewat issue publik.
