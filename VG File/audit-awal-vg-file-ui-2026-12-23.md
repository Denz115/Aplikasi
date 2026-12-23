# Audit Awal VG File — Rombak UI

Tanggal: 2026-12-23
Auditor: Tiara
Prioritas: Hyper Heroes tetap utama; VG File dikerjakan
sementara menunggu hasil kit v21 dari vage.

## Keadaan repo saat audit

- Repo: `Denz115/Aplikasi`
- Folder: `VG File`
- Isi: `VGFile-v1.2.apk` dan `version.json`
- Versi: 1.2, versionCode 3
- Catatan versi: titik tiga pojok kanan atas berisi
  Pengaturan dengan Cek Update sungguhan; UI dan fitur
  file lain tidak berubah.
- Artinya menu Pengaturan/Cek Update sudah ada di v1.2,
  tetapi rombak UI modern dan fitur Solid Explorer
  bertahap belum terbukti dari catatan versi ini.

## Patokan audit rombak UI

1. UI modern, bersih, tidak norak; gradasi dasar
   `#B8D4E3` ke `#A9C3A8`, teks gelap terbaca.
2. Warna bisa dipilih/diatur agar panel, tombol, dan
   latar tidak menyaru satu sama lain.
3. Dua panel file tetap jelas mana panel aktif.
4. Tombol/tulisan tidak menutupi isi daftar file.
5. Ikon maskot Ganmo sesuai aplikasi.
6. Pengaturan dari titik tiga pojok kanan atas, isi
   sementara Cek Update; keterangan pengaturan memakai
   ikon ⓘ sejajar label membuka popup.
7. Fitur seperti Solid Explorer bertahap: navigasi,
   salin/pindah/ubah nama/hapus, cari, urut, properti,
   arsip, dan akses penyimpanan diuji satu per satu
   tanpa mengubah fitur yang sudah benar.
8. Aplikasi ringan tanpa iklan.
9. Hasil akhir di repo Aplikasi folder `VG File` dengan
   `version.json` diperbarui seperti aplikasi vage lain:
   versi, versionCode, file, url, size, sha256, notes.
10. Versi tidak dianggap lolos uji HP hanya karena
    dibuat/di-upload; uji sendiri dulu, vage bukan
    penguji manual.

## Langkah berikutnya

- Tunggu build rombak UI dari tim, lalu audit regresi
  daftar file dua panel, operasi file, menu titik tiga,
  Cek Update, pilihan warna, dan keterbacaan teks.
- Bila ada pilihan untuk vage, laporan lengkap lewat
  Ganmo untuk kartu pilihan.
