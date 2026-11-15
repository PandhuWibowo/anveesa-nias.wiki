<!-- lang-bar -->
🌐 [English](EN-Pain-Points) · **Bahasa Indonesia** · [简体中文](ZH-Pain-Points) · [日本語](JA-Pain-Points)

# Pain Points

Rasa sakit dikelompokkan menurut siapa yang merasakannya.

## Pengguna sehari-hari (developer, analis, support)

- **Satu query bisa menjatuhkan semuanya.** Tidak ada batas baris dan tidak ada tombol cancel. Salah ketik `SELECT * FROM events` berarti tab browser membeku dan server bisa ikut tumbang (#243, #245).
- **Query di database yang salah.** Untuk MySQL/SQL Server, berpindah database kadang tidak "menempel" ke koneksi yang menjalankan query (#242). Ini jenis bug yang menghancurkan kepercayaan.
- **Sebagian besar UI belum terjemah.** Memilih 简体中文 masih menampilkan banyak teks Inggris (#258).
- **Tidak ada tab editor.** Investigasi biasanya butuh beberapa query sekaligus; sekarang harus bolak-balik atau menyimpan dulu (#276).
- **Tidak ada SSO.** Satu password lagi untuk diingat, dan offboarding harus manual (#260).

## Operator (yang men-deploy dan menjaga Nias)

- **Konfigurasi contoh tidak bisa start.** `.env.example` memakai `DB_PATH` yang tidak dibaca kode, jadi menyalinnya membuat server gagal start (#248, sudah diperbaiki).
- **Tidak bisa diskalakan horizontal.** Dua replika berarti backup dan query terjadwal jalan dua kali, dan transaksi putus saat request pindah replika (#270).
- **Tidak ada metrics dan probe.** Tidak ada `/metrics`, `/livez`, `/readyz` untuk Nias sendiri, dan belum ada Helm chart (#266, #271).
- **Kunci enkripsi tidak bisa dirotasi.** Kalau `NIAS_ENCRYPTION_KEY` bocor, satu-satunya jalan adalah memasukkan ulang semua kredensial (#272).
- **Koneksi ke DB produksi menumpuk.** Pool tidak pernah ditutup saat idle dan bisa bocor saat request paralel (#239, #240).
- **Audit log tumbuh tanpa batas** dan tidak bisa dikirim ke SIEM (#268).

## Tim keamanan dan auditor

- Host key SSH tidak diverifikasi (#250).
- Token di URL dan di `localStorage` (#249, #251).
- Sesi exec (kube, docker) hanya tercatat "terjadi", bukan apa yang diketik (#269).
- Akses tulis bersifat permanen; belum ada akses sementara yang otomatis kedaluwarsa (#264).
- Belum ada masking kolom PII (#265).

## Kontributor

- **Lint rusak.** `npm run lint` gagal karena ESLint tidak terpasang (#252).
- **File raksasa.** Mengubah satu tombol di Kafka berarti membuka file 159 KB. Review PR jadi berat dan konflik sering terjadi (#255, #256).
- **Tidak ada tes frontend**, dan tes backend tidak berjalan dengan `-race` (#252, #254).
- **Migrasi yang rapuh.** Menambah kolom berarti menambah `ALTER TABLE` ke daftar panjang yang dieksekusi setiap boot (#257).
- **Dua lockfile, dua editor kode, Pinia yang tidak dipakai.** Banyak keputusan yang setengah jalan sehingga kontributor baru bingung mana yang "benar".
- **Tidak ada cara cepat untuk mencoba.** Belum ada mode demo dengan data contoh (#288).
