<!-- lang-bar -->
🌐 [[English|EN-Highlights]] · **Bahasa Indonesia** · [[简体中文|ZH-Highlights]] · [[日本語|JA-Highlights]]

# Bagian Paling Menyenangkan

Tidak semuanya soal utang. Ada beberapa bagian Nias yang desainnya bagus, enak dibaca, dan seru untuk dikembangkan. Kalau kamu kontributor baru dan ingin merasakan "jiwa" proyek ini, mulailah dari sini.

## 1. Cron tanpa tabel (`handlers/cron.go`, `CronView.vue`)

Keputusan paling elegan di seluruh codebase. Alih-alih menyimpan job cron di database Nias dan menyinkronkannya ke server (yang selalu berakhir dengan dua sumber kebenaran), Nias langsung membaca `crontab -l` dan menulis lewat `crontab -` via SSH. Hasilnya:
- Job yang sudah ada di server langsung terlihat.
- Validasi dilakukan oleh `crontab` sendiri, dan error-nya diteruskan ke UI.
- Menonaktifkan job = mengomentarinya, sehingga file tetap bisa dibaca manusia.
- `runSSHCommand` memperlakukan exit code non-nol sebagai *hasil*, bukan error transport. Detail kecil yang menunjukkan pemahaman yang baik.

Yang seru untuk dikembangkan: riwayat revisi dan rollback (#285), plus deteksi perubahan di luar Nias.

## 2. DB Users & Grants: rencanakan dulu, baru jalankan

Setiap perubahan grant diubah dulu menjadi batch SQL persis, dikelompokkan per database target, lalu pengguna memilih: *preview*, *apply*, atau *request* (jadi approval request). PostgreSQL menuntut GRANT level schema/tabel dijalankan di database yang bersangkutan, dan itu ditangani dengan rapi. Statement approval diberi penanda `-- nias:db-access database=<db>` supaya eksekutor tahu harus menjalankannya di mana.

Pola "plan → preview → apply/request" ini layak dijadikan standar untuk semua aksi berisiko di Nias: Kubernetes write (#283), edit data grid (#279), Nginx, dan Docker.

## 3. Integrasi tanpa SDK

- **Kubernetes** tanpa `client-go`: parser kubeconfig dan klien REST sendiri. Binary tetap kecil, dan perilakunya bisa dibaca dari ujung ke ujung.
- **Alibaba SLS** tanpa SDK: tanda tangan HMAC-SHA1 v1 dan lz4 ditulis sendiri, lengkap dengan tes (`sls_test.go`).

Menulis ulang protokol secukupnya adalah latihan yang menyenangkan, dan hasilnya mudah di-debug.

## 4. Approval workflow sebagai "tulang punggung"

Approval bukan fitur terpisah; ia menjadi tulang punggung untuk query tulis, data script, grant DB, dan seterusnya. Respons 409 `approval_required` dengan daftar workflow yang berlaku adalah kontrak yang bersih antara backend dan UI. Menyambungkan alat baru ke approval biasanya hanya butuh sedikit kode.

## 5. Komentar kode yang menjelaskan *kenapa*

Contoh di `query.go`: komentar menjelaskan kenapa `firstSQLKeyword` dipakai alih-alih `HasPrefix` (karena SQL bisa diawali komentar `--`), dan kenapa `USE` yang gagal harus menghentikan request. Komentar seperti ini menyimpan konteks yang tidak bisa dibaca dari kode. Pertahankan budaya ini.

## 6. Navigasi "place" + ⌘K

Satu file (`navigation.ts`) menentukan sidebar, tab, dan command palette sekaligus, lengkap dengan permission dan driver. Menambah halaman berarti menambah satu entry. Place koneksi yang berganti nama sesuai driver aktif ("PostgreSQL", "Redis", "Kafka") membuat produk sebesar ini tetap terasa ringan.

## 7. i18n tanpa dependency

Seratus baris kode, kunci yang diketik dari `en.ts`, fallback ke English, deteksi bahasa browser. Cukup dan tidak berlebihan. Menambah Bahasa Indonesia (#259) adalah tugas pertama yang sempurna untuk kontributor baru.

## 8. SFTP yang memperlakukan izin dengan serius

Upload, rename, delete, compress, extract semuanya punya jalur sudo elevation dengan retry otomatis di UI, dan upload bisa di-pause/resume/cancel. Changelog 1.0.1–1.2.0 adalah contoh bagus iterasi kecil yang menyelesaikan masalah nyata satu per satu.
