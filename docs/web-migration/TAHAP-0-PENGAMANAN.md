# Tahap 0 — Pengamanan Repo dan Prasyarat Web

Tanggal audit: 15 November 2026
Branch: `chore/repo-hygiene-v3`
Baseline commit: `6f2001abee115c5815a26467b2f7de95eba6a615`

Dokumen ini tidak memuat nilai kata sandi, token, endpoint privat, alamat server,
nomor telepon, atau nama pelanggan. Temuan hanya menyebut lokasi dan jenis data.

## Status ringkas

| Area | Bukti | Status | Tindakan aman berikutnya |
|---|---|---|---|
| Kredensial login manual | [KODE] `admin_dashboard_web/test_login.cjs` berisi kredensial literal, endpoint Supabase, dan token mirip JWT; file tidak dipakai script aplikasi | **BLOCKED** | Owner mengganti kata sandi akun dan memeriksa login asing; setelah itu file dapat dihapus dari tree dengan persetujuan tertulis |
| Kontak pelanggan | [KODE] `laundry_app_flutter/lib/shared/imported_contacts.dart` memuat sekitar 945 nomor dan masih diimpor oleh `preview_data.dart` | **BLOCKED** | Jangan hapus sebelum jalur preview diganti data sintetis atau impor privat yang disetujui |
| Metadata link Supabase | [GIT] delapan file `supabase/.temp/**` berhenti dilacak pada 16 November 2026 setelah persetujuan Owner; file lokal tetap ada dan diabaikan Git | **PASS TREE TERKINI** | Jangan tambahkan kembali metadata koneksi lokal ke Git |
| Skrip perbaikan Owner | [KODE] `supabase/fix_owner_profile.sql` tidak dirujuk runtime dan mengubah area Auth | **REVIEW** | Pertahankan sementara sebagai artefak historis; audit isi dan riwayat sebelum keputusan hapus |
| Seed Supabase | [KODE] `supabase/seed.sql` dirujuk konfigurasi lokal dan tidak berisi kredensial literal yang terdeteksi | **KEEP** | Hanya untuk lokal/staging; jangan dijalankan di production |
| Alamat server | [KODE] workflow dan dokumen deployment memuat alamat IPv4 literal | **REVIEW** | Pindahkan host aktif ke GitHub Secrets; dokumentasi publik cukup memakai placeholder |
| Auto-deploy | [KODE] `.github/workflows/deploy-admin.yml` berjalan pada push `main` untuk `admin_dashboard_web/**`; health check masih HTTP | **RISIKO TINGGI** | Jangan menyentuh workflow atau push `main` sebelum staging/domain/HTTPS dan persetujuan Owner |
| Dependencies generated | [GIT] tidak ada `node_modules` yang masih terlacak pada baseline saat ini | **PASS TREE TERKINI** | Riwayat lama masih menyimpan blob; history rewrite belum dilakukan |
| APK | [GIT] tiga APK rollback masih terlacak, sekitar 202 MiB | **KEPUTUSAN LAMA: KEEP** | Build 28, 30, dan 31 dipertahankan sesuai keputusan Owner sebelumnya; jangan tambah APK baru ke Git |
| ZIP build | [GIT] `admin_dashboard_web/admin-dashboard-dist.zip` berhenti dilacak pada 16 November 2026 setelah persetujuan Owner; file lokal tetap ada dan diabaikan Git | **PASS TREE TERKINI** | Distribusikan build melalui artefak rilis/deployment, bukan repository source |
| Repository visibility | [WEB] `github.com/dandirayo/LaundryApp` dapat dibuka tanpa login dan berlabel Public; pada 16 November 2026 Owner memilih membiarkannya Public untuk sementara | **KEPUTUSAN OWNER — RISIKO KRITIS DITERIMA SEMENTARA** | Minimalkan data sensitif pada tree terbaru, rotasi kredensial, lalu evaluasi ulang Private dan history rewrite; cleanup tree tidak menghapus salinan dari riwayat lama |
| Backup database production | [UJI] Dump roles, schema, dan data selesai 15 November 2026; checksum valid dan jumlah baris tabel kritis cocok dengan production | **PASS UNTUK DATABASE** | Simpan folder backup privat; uji restore tetap harus dilakukan di lingkungan terpisah |
| Backup file Storage | [UJI] Dump database hanya memuat metadata `storage.objects`, bukan byte file APK/foto | **BLOCKED** | Ekspor object Storage terpisah setelah layanan tidak lagi restricted atau tersedia jalur pemulihan resmi |

## Ringkasan pemindaian tree terkini

- [UJI] 418 file terlacak.
- [UJI] 0 file `node_modules` terlacak.
- [UJI] 0 file `supabase/.temp` terlacak setelah cleanup; delapan file target tetap ada lokal.
- [UJI] 3 APK terlacak, sekitar 202 MiB.
- [UJI] 0 ZIP build terlacak setelah cleanup; ZIP target tetap ada lokal.
- [UJI] 47 file Dart mengimpor `preview_data.dart`.
- [UJI] `imported_contacts.dart` diimpor langsung oleh `preview_data.dart`, sehingga masih berada pada jalur aplikasi.

Perintah audit utama:

```text
git ls-files
rg -l "preview_data\.dart" laundry_app_flutter/lib -g "*.dart"
rg -n --glob "!admin_dashboard_web/test_login.cjs" "test_login" .
git ls-files "supabase/.temp/**"
```

Nilai rahasia dan data pelanggan tidak dicetak oleh prosedur audit.

## Perubahan lokal yang sudah disiapkan

`.gitignore` ditambah untuk:

- `supabase/.temp/`;
- hasil build web dan Flutter;
- arsip ZIP;
- file `.env` lokal, sambil tetap mengizinkan `.env.example`.

Perubahan ini mencegah file baru ikut Git. Setelah Owner memberikan persetujuan
`SETUJU: hentikan pelacakan supabase/.temp dan ZIP build`, delapan file `.temp` dan
satu ZIP dikeluarkan dari index dengan `git rm --cached`; file fisik tidak dihapus.

## Status penggunaan temuan sensitif

### `admin_dashboard_web/test_login.cjs`

- Tidak dirujuk oleh source, dokumentasi, atau script `package.json`.
- Bukan bagian dari runtime dashboard.
- Penghapusan tree saja tidak menghapus nilai dari riwayat Git.
- Kata sandi harus diganti lebih dulu; token publik/privat harus diklasifikasikan
  tanpa menyalin nilainya ke dokumentasi.

### `imported_contacts.dart`

- Masih aktif melalui `preview_data.dart`.
- Solusi yang direkomendasikan: ganti daftar pelanggan dengan data sintetis minimal
  untuk mode preview, lalu sediakan impor kontak sebagai proses runtime dari file
  privat atau akun Google yang dipilih pengguna.
- Jangan menghapusnya sebelum test preview, impor kontak, pembuatan order, dan
  pencarian pelanggan lulus dengan pengganti tersebut.

## Prasyarat domain dan HTTPS

Owner perlu menyediakan:

1. domain atau subdomain yang dikuasai;
2. akses DNS untuk membuat record ke server;
3. server yang dapat menerima trafik publik port 80/443;
4. reverse proxy (misalnya Nginx atau Caddy);
5. sertifikat TLS otomatis dan renewal;
6. URL HTTPS staging yang terpisah dari production;
7. redirect URL Supabase Auth untuk staging dan production;
8. health check HTTPS berbasis nama domain, bukan alamat IP dan port aplikasi;
9. prosedur rollback dan backup konfigurasi proxy.

Workflow saat ini belum memenuhi syarat PWA production karena health check masih
HTTP dan deploy production dapat terpicu otomatis oleh push ke `main`.

## Penulisan ulang riwayat Git

History rewrite berarti membuat ulang commit lama agar blob rahasia, kontak, APK,
dan dependencies tidak lagi terdapat pada riwayat. Operasi ini mengubah hash commit
dan biasanya memerlukan force-push. Clone lama dapat memasukkan kembali riwayat
tercemar jika dipush; semua pengguna harus berhenti menulis, menyimpan backup/tag,
dan melakukan clone ulang setelahnya.

History rewrite **belum dilakukan**. Rotasi kredensial tetap wajib karena rewrite
tidak dapat menjamin salinan lama sudah hilang dari fork, cache, atau clone orang lain.

## Backup production 15 November 2026

Backup read-only dibuat di folder privat di luar repository:

`C:\Users\ASUS\Documents\Backups\LaundryApp\2026-11-15_220304`

Isi dan hasil verifikasi:

- `roles.sql`, `schema.sql`, dan `data.sql` dibuat memakai Supabase CLI `2.109.0`;
- checksum SHA-256 ketiga dump valid dan disimpan bersama manifest;
- dump data berisi 68 bagian `COPY`: 26 schema `auth`, 35 `public`, dan 7 `storage`;
- jumlah baris dump cocok dengan production untuk `auth.users`, pelanggan, order,
  pembayaran, pengeluaran, transaksi kas, profil, dan `storage.objects`;
- data kontak dan keuangan tercakup pada tabel operasional tanpa dicetak ke log audit;
- dump database tidak memuat byte file Storage, API key, secret, konfigurasi provider
  Auth, konfigurasi SMTP, atau secret Edge Function;
- restore penuh belum diuji karena harus memakai project atau instance terpisah dan
  tidak boleh menimpa production.

Referensi prosedur resmi:
https://supabase.com/docs/guides/platform/migrating-within-supabase/backup-restore

## Keputusan Owner yang masih diperlukan

1. Konfirmasi kata sandi yang terpapar sudah diganti dan sesi asing sudah diperiksa.
2. **DIPUTUSKAN 16 November 2026:** repository tetap Public untuk sementara.
   Keputusan ini menerima risiko bahwa file dan riwayat lama masih dapat diakses publik;
   evaluasi ulang Private setelah cleanup dan rotasi kredensial.
3. Putuskan pengganti aman untuk `imported_contacts.dart`.
4. Berikan domain/subdomain staging dan production.
5. **SELESAI 16 November 2026:** penghentian pelacakan `supabase/.temp` dan ZIP build
   dilakukan setelah persetujuan tertulis Owner; file lokal tetap ada.
6. History rewrite dibahas terpisah; persetujuan cleanup tree tidak mencakup history rewrite.

## Gerbang Tahap 1

Tahap 1 belum dimulai. Keputusan visibility sudah ada, tetapi gerbang Tahap 0 belum
lulus sampai kredensial diganti, rahasia aktif tidak lagi ada pada tree terbaru, dan
penanganan kontak pelanggan disepakati.
