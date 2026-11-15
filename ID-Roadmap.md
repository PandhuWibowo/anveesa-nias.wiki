<!-- lang-bar -->
🌐 [English](EN-Roadmap) · **Bahasa Indonesia** · [简体中文](ZH-Roadmap) · [日本語](JA-Roadmap)

# Roadmap

Semua item di bawah sudah punya issue (#239–#288). Urutannya adalah usulan: **kokohkan dulu, baru perluas.**

## Fase 1: Jalur emas yang kokoh (prioritas tertinggi)

Target: tidak ada lagi query yang menjatuhkan server, berjalan di database yang salah, atau hilang diam-diam.

| Issue | Judul |
|---|---|
| #239 | Pool duplikat dan bocor saat pemakaian paralel pertama |
| #240 | Reaper koneksi dan SSH tunnel idle |
| #241 | Hindari ping di setiap request |
| #242 | `USE database` dan query di koneksi yang sama |
| #243 | Batas baris hasil SELECT |
| #244 | Jangan buang error scan |
| #245 | Cancel query + statement timeout |
| #246 | Batas ukuran body request |

## Fase 2: Fondasi engineering

Target: kontributor bisa bekerja cepat tanpa takut merusak.

| Issue | Judul |
|---|---|
| #247 | Hapus binary 19 MB dari repo |
| #248 | Perbaiki `.env.example` agar langsung bisa start (selesai) |
| #252 | CI: vet, lint, race, govulncheck |
| #253 | Satu package manager JS |
| #254 | Tes frontend (Vitest) |
| #255 | Pecah registrasi route di `main.go` |
| #256 | Pecah view raksasa |
| #257 | Migrasi berversi |

## Fase 3: Siap untuk perusahaan

Target: Nias layak dipasang di organisasi dengan tim keamanan.

| Issue | Judul |
|---|---|
| #249 | Hentikan JWT di query string |
| #250 | Verifikasi host key SSH |
| #251 | Token keluar dari localStorage + refresh token |
| #260 | SSO OIDC |
| #261 | LDAP / Active Directory |
| #262 | API token dan service account |
| #263 | Passkey / WebAuthn |
| #264 | Akses DB sementara (just-in-time) |
| #265 | Masking kolom |
| #268 | Retensi audit + ekspor SIEM |
| #269 | Rekam dan putar ulang sesi terminal |
| #272 | Rotasi kunci enkripsi |

## Fase 4: Operasional dan skala

| Issue | Judul |
|---|---|
| #266 | Prometheus metrics + `/livez` `/readyz` |
| #267 | Spesifikasi OpenAPI |
| #270 | Multi-replika (leader election scheduler) |
| #271 | Helm chart resmi |
| #273 | Konfigurasi sebagai kode |
| #288 | Mode demo satu perintah |

## Fase 5: Pengalaman pengguna

| Issue | Judul |
|---|---|
| #258 | Pindahkan teks hard-coded ke file locale |
| #259 | Bahasa Indonesia |
| #276 | Tab editor dengan draft tersimpan |
| #277 | Visualisasi EXPLAIN |
| #278 | Saved query berparameter |
| #279 | Preview SQL sebelum simpan edit grid |
| #280 | Notebook SQL + Markdown |
| #281 | Ekspor ER diagram (SVG/PNG/DBML/Mermaid) |
| #282 | Pencarian skema global di ⌘K |

## Fase 6: Perluasan ekosistem

| Issue | Judul |
|---|---|
| #274 | ClickHouse |
| #275 | BigQuery dan Snowflake |
| #283 | Aksi tulis Kubernetes |
| #284 | Kubeconfig exec-plugin (EKS, GKE, AKS) |
| #285 | Riwayat revisi crontab |
| #286 | Verifikasi backup dengan uji restore |
| #287 | Status page publik dari Uptime |

## Issue terbuka sebelumnya

- #238 Fitur ala RedisInsight
- #227 Integrasi AI
- #61 Integrasi OpenBao

## Cocok untuk kontributor baru

Cari label `good first issue`: #244, #247, #248, #252, #253, #258, #259, #281.
