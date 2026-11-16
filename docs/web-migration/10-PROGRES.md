# Progres Migrasi Web PWA

Terakhir diperbarui: 16 November 2026

## Posisi saat ini

- Branch: `chore/repo-hygiene-v3`
- Commit awal sesi backup: `3e6e8d9bbab3c36065ebdf2c3499189532c89dfe`
- Tahap aktif: Tahap 0 — pengamanan repo dan prasyarat
- Production database: tidak diubah
- Remote Git: tidak di-push

## Selesai

- Audit rahasia, data pelanggan, artefak build, workflow deployment, dan prasyarat HTTPS.
- `.gitignore` mencegah artefak sementara, hasil build, ZIP, dan file env baru ikut Git.
- Backup database production read-only dibuat di luar repository pada
  `C:\Users\ASUS\Documents\Backups\LaundryApp\2026-11-15_220304`.
- Backup terdiri dari roles, schema, dan data; akun Auth serta metadata Storage tercakup.
- Manifest dan checksum SHA-256 tersimpan bersama backup.

## Bukti uji

- Ketiga checksum dump tervalidasi.
- Schema dump berisi definisi tabel.
- Data dump berisi 68 bagian `COPY`: 26 `auth`, 35 `public`, dan 7 `storage`.
- Jumlah baris dump sama dengan production pada tabel kritis yang diperiksa:
  akun Auth, pelanggan, order, pembayaran, pengeluaran, transaksi kas, profil,
  dan metadata object Storage.
- Working tree bersih sebelum dokumentasi backup ditambahkan.

## BLOCKED

- **Rotasi kredensial:** Owner belum mengonfirmasi kata sandi yang pernah terlacak
  sudah diganti dan sesi asing sudah diperiksa.
- **Visibility repository:** Owner memutuskan repository tetap Public untuk sementara
  pada 16 November 2026. Keputusan sudah tercatat, tetapi risiko akses publik pada
  tree dan riwayat lama tetap kritis.
- **Kontak pelanggan:** `imported_contacts.dart` masih dipakai jalur preview;
  penggantinya belum diputuskan.
- **Cleanup tree Git:** delapan file `supabase/.temp` dan satu ZIP masih terlacak;
  tindakan ini menunggu persetujuan persis yang tercantum di laporan Tahap 0.
- **Backup Storage:** dump database hanya menyimpan metadata, bukan byte file;
  layanan Storage masih restricted karena kuota.
- **Uji restore:** membutuhkan lingkungan terpisah dengan notifikasi/Edge Function
  dinonaktifkan; belum tersedia.
- **Tahap 1:** belum boleh dimulai sampai gerbang Tahap 0 lulus.

## Satu langkah berikutnya

Owner menyelesaikan dan mengonfirmasi rotasi kata sandi. Setelah itu, lakukan cleanup
tree yang sudah diaudit hanya jika Owner memberikan persetujuan tertulis dengan
format yang diminta, lalu verifikasi diff sebelum commit. Strategi kontak pelanggan
juga harus diputuskan sebelum gerbang Tahap 0 dinyatakan lulus.

