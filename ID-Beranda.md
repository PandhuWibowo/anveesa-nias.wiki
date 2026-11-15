<!-- lang-bar -->
🌐 [[English|EN-Home]] · **Bahasa Indonesia** · [[简体中文|ZH-Home]] · [[日本語|JA-Home]]

# Anveesa Nias Wiki

**Anveesa Nias** adalah *internal developer platform* (IDP) open-source berlisensi MIT. Satu aplikasi web untuk tim engineering yang perlu mengelola database, menjalankan SQL dengan aman, membangun dashboard, mengawasi infrastruktur, dan mengaudit siapa melakukan apa.

Wiki ini adalah catatan jujur tentang proyeknya: apa yang sudah dibangun, bagaimana arsitekturnya hari ini, di mana sakitnya, apa yang perlu dikritisi, bagian mana yang paling seru dikerjakan, dan ke mana arahnya.

## Nias dalam angka (November 2026)

| | |
|---|---|
| Umur proyek | Commit pertama 15 April 2026, ±7 bulan |
| Commit | 319 |
| Rilis stabil | 1.0.0 pada 28 Juli 2026, terbaru 1.2.0 |
| Backend | Go 1.25, ±67.000 baris, `net/http` stdlib tanpa framework |
| Frontend | Vue 3 + Vite + TypeScript, ±95.000 baris |
| Halaman (view) | 60+ file `.vue` di `web/src/views/` |
| Registrasi route API | ±124 di `server/main.go` |
| Permission aplikasi | 84 konstanta di `handlers/models.go` |
| Sistem yang bisa dihubungkan | PostgreSQL, MySQL/MariaDB, SQL Server, SQLite, MongoDB, Cassandra, Redis, Memcache, Kafka, Elasticsearch/OpenSearch, Alibaba SLS, object storage, Docker, Nginx, Kubernetes, server SSH |
| Bahasa UI | English, 简体中文 |

## Daftar halaman

1. **[[Apa yang Sudah Dibangun|ID-Apa-yang-Sudah-Dibangun]]**: tur semua fitur, dikelompokkan per *place* di sidebar.
2. **[[Arsitektur|ID-Arsitektur]]**: bagaimana backend, frontend, permission, pool koneksi, dan integrasi bekerja hari ini.
3. **[[Temuan Audit Kode|ID-Temuan-Audit-Kode]]**: apa saja yang saya temukan saat membaca kode, lengkap dengan lokasi file.
4. **[[Pain Points|ID-Pain-Points]]**: apa yang menyakitkan bagi pengguna, operator, dan kontributor.
5. **[[Kritik dan Saran|ID-Kritik-dan-Saran]]**: bagian yang perlu dikritisi dan apa yang saya sarankan.
6. **[[Bagian Paling Menyenangkan|ID-Bagian-Paling-Menyenangkan]]**: desain yang patut dibanggakan dan seru untuk dikembangkan.
7. **[[Roadmap|ID-Roadmap]]**: apa yang akan dibangun, terhubung ke issue #239–#288.
8. **[[Panduan Kontributor|ID-Panduan-Kontributor]]**: menjalankan proyek secara lokal dan jebakan yang perlu diketahui.

## Ringkasan dalam satu paragraf

Nias sudah sangat **luas**: hampir semua alat yang biasanya tersebar di DBeaver, RedisInsight, Kafka UI, Portainer, Lens, Metabase, dan panel cron sudah ada di satu tempat, dengan satu model permission dan satu audit log. Kekuatan terbesarnya adalah *governance*: approval workflow, permission per operasi SQL, dan audit di semua alat. Kelemahannya adalah sisi lain dari kecepatan itu: file raksasa, migrasi inline, state di memori proses, tes frontend nol, dan beberapa bug di jalur eksekusi query. Enam bulan ke depan sebaiknya lebih banyak dipakai untuk **memperdalam dan mengeraskan** daripada menambah alat baru.
