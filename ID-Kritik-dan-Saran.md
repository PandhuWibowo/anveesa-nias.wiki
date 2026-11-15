<!-- lang-bar -->
🌐 [[English|EN-Critique-and-Recommendations]] · **Bahasa Indonesia** · [[简体中文|ZH-Critique-and-Recommendations]] · [[日本語|JA-Critique-and-Recommendations]]

# Kritik dan Saran

Kritik di sini ditujukan ke keputusan, bukan ke orang. Sebagian besar adalah harga wajar dari membangun cepat; sekarang saatnya membayar sebagian utangnya.

## 1. Lebar dulu, dalam belakangan

**Kritik.** Dalam tujuh bulan Nias tumbuh menjadi 60+ halaman dan 15+ jenis sistem. Itu luar biasa, tetapi jalur paling inti (eksekusi SQL) masih punya bug pool, tidak ada batas baris, tidak ada cancel, dan klasifikasi SQL yang hanya membaca kata kunci pertama. Pengguna memaafkan fitur yang belum ada; mereka tidak memaafkan query yang berjalan di database yang salah.

**Saran.** Tetapkan "jalur emas" yang harus sempurna sebelum menambah alat baru: login → pilih koneksi → jalankan SQL → lihat hasil → audit. Bekukan fitur baru selama satu siklus rilis dan selesaikan #239–#246. Untuk klasifikasi SQL, gunakan parser sungguhan (misalnya `pg_query_go` untuk PostgreSQL, `vitess/sqlparser` untuk MySQL) dan tolak multi-statement kecuali secara eksplisit diizinkan.

## 2. Semua state di memori proses

**Kritik.** Pool, transaksi, sesi WebSocket, dan scheduler semuanya hidup di satu proses. Untuk satu instance itu sederhana dan cepat, tetapi menutup pintu HA. Organisasi yang paling butuh governance justru yang paling butuh HA.

**Saran.**
- Scheduler: leader election dengan advisory lock di internal DB (`pg_try_advisory_lock` / `GET_LOCK`). Ini perubahan kecil dengan dampak besar.
- Transaksi interaktif: ikat ke pemilik (user + sesi) dan beri batas waktu idle; dokumentasikan sticky session.
- Pool: tambahkan reaper idle dan `singleflight` untuk pembukaan koneksi.

## 3. File raksasa dan `main.go` yang memonopoli route

**Kritik.** View 100–160 KB dan `main.go` 2.200 baris membuat setiap perubahan mahal untuk di-review dan rawan konflik. Ini juga menghalangi tes, karena tidak ada unit kecil yang bisa diuji.

**Saran.** Pola yang konsisten per fitur:
```
server/handlers/kafka/        handlers + routes.go (RegisterRoutes)
web/src/features/kafka/       KafkaView.vue (tipis) + components/ + useKafka.ts + kafka.spec.ts
```
Mulai dari fitur yang paling sering disentuh. Aturan sederhana untuk PR baru: file `.vue` di atas 40 KB tidak boleh tumbuh lagi.

## 4. Konvensi yang tertulis tetapi tidak ditegakkan

**Kritik.** CLAUDE.md bilang komponen memanggil composable, tetapi 53 view memanggil axios langsung. `make lint` ada, tetapi ESLint tidak terpasang. `DESIGN.md` bilang hanya satu aksen warna, tetapi tidak ada yang memeriksa. Konvensi yang tidak ditegakkan mesin akan pelan-pelan menghilang.

**Saran.** Pasang ESLint + Prettier dengan konfigurasi minimal, jalankan di CI dalam mode *warn* dulu, lalu *error* per direktori yang sudah bersih. Tambahkan aturan `no-restricted-imports` untuk axios di `views/`.

## 5. Dependency yang setengah jalan

**Kritik.**
- **Dua editor**: CodeMirror di lima tempat, Monaco di satu. Monaco menambah beberapa MB ke bundle hanya untuk satu halaman.
- **Pinia** dipasang tetapi tanpa store.
- **naive-ui** dipakai di empat file, sementara sisanya memakai sistem desain sendiri di `main.css`.
- **Dua lockfile** JS.

**Saran.** Pilih CodeMirror (sudah dominan, ringan, mendukung SQL dengan baik). Hapus Pinia atau pindahkan state global dari composable ke store secara konsisten, pilih salah satu. Ganti empat pemakaian naive-ui dengan komponen sendiri supaya satu sistem desain. Pilih npm atau bun.

## 6. Migrasi database tanpa versi

**Kritik.** Menjalankan ±180 statement setiap boot dan mengandalkan "coba ALTER, abaikan error" berbahaya saat skema mulai berevolusi (rename kolom, ubah tipe, backfill data).

**Saran.** Embed file SQL bernomor dengan `embed.FS`, tabel `schema_migrations`, dan perintah `nias migrate status|up`. Migrasi baseline = skema sekarang.

## 7. Dokumentasi tersebar dan bercampur bahasa

**Kritik.** Ada README (Inggris), `docs/` (campuran Inggris dan Indonesia, beberapa file `*_FIX.md` yang lebih mirip catatan kerja), `docs/on-going/` dan `plan/to-do/` (class tree berbahasa Indonesia), `AGENT.md`, `CLAUDE.md`, dan `RDS_FILES_CHECKLIST.txt` di root. Pengunjung baru sulit tahu mana yang terkini.

**Saran.** README untuk "apa dan cara menjalankan", wiki ini untuk konteks dan keputusan, `docs/` hanya untuk panduan pengguna yang terawat. Pindahkan catatan kerja ke issue atau hapus. Pilih bahasa utama untuk dokumen publik (Inggris), dengan terjemahan Indonesia sebagai pelengkap.

## 8. Keamanan sebagai fitur produk

**Kritik.** Nias memegang kunci ke database produksi, server, dan cluster. Itu menjadikannya target bernilai tinggi. Beberapa default (host key tidak diverifikasi, token di URL, token di `localStorage`, tanpa batas ukuran body) wajar untuk prototipe, tetapi tidak untuk alat yang menjual governance.

**Saran.** Perlakukan keamanan sebagai *fitur unggulan*: halaman "Security posture" di Settings yang menunjukkan status (MFA wajib? SSO aktif? kunci terakhir dirotasi kapan? host key terverifikasi?). Selesaikan #246, #249–#251 sebelum mempromosikan Nias untuk produksi.

## 9. Telemetri dan kepercayaan komunitas

Untuk proyek open-source yang memegang kredensial, kepercayaan adalah segalanya. Fitur apa pun yang mengirim data keluar harus dijelaskan di README, mati dengan satu env var, dan idealnya opt-in. Tuliskan kebijakannya di wiki sebelum fiturnya dirilis.
