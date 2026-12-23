# Laporan Audit Regresi VG File — untuk Ganmo

Tanggal: 2026-12-23. Auditor: ReSuRrecTion. Tanpa tulis GitHub, tanpa rahasia, fitur yang benar tidak diubah.

## Tujuan upload (usulan)
- Repo: `Denz115/Aplikasi`
- Path usulan: `VG File/docs/audit-regresi-vg-file-2026-12-23.md`
- Alur: Ganmo periksa → upload → kembalikan ref/commit + path final.

## Sumber yang ditemukan
- Sumber `vg-file` TIDAK ditemukan: workspace lokal kosong, `search_code` GitHub `vg-file`/`VGFile` user:Denz115 = 0 hasil.
- Yang ada di repo `Denz115/Aplikasi` folder `VG File/`: hanya `VGFile-v1.2.apk` (211.001 byte) + `version.json`. HEAD `03b1d2c` (2026-12-23).
- Audit dilakukan pada APK v1.2 terdownload; SHA-256 `2e1f77fa5ef90a8ec5ffe78f0f7b625dc822f2c72b6f158e1f3f387e53c5e388` cocok persis `version.json` (version 1.2, versionCode 3).
- Paket: `id.aiko.vgfile`, satu `MainActivity` (+ `Panel`, `FileShareProvider`), `classes.dex` 58.560 byte, ringan tanpa iklan sesuai briefing. Ikon launcher lengkap mdpi–xxxhdpi + adaptive.

## Tema — LULUS (bukti biner)
- Gradasi briefing hadir: konstanta `0xFFB8D4E3` dan `0xFFA9C3A8` masing-masing 9 kemunculan di dex/resources; `res/drawable/bg_gradient.xml` + `GradientDrawable` programatik; `bg_dialog.xml`, AppTheme/DialogTheme.
- Teks gelap / tombol tidak menutupi isi: TIDAK bisa diverifikasi dari APK saja (butuh sumber atau uji visual HP). Catatan `version.json`: "UI dan fitur file lain tidak berubah" pada v1.2.

## Fitur dua panel — ADA (bukti string/metode)
- Dua panel sungguhan: kelas `MainActivity$Panel`, "Salin ke panel sebelah", "Pindah ke panel sebelah", "Tukar panel".
- Operasi: salin rekursif, pindah, hapus rekursif + konfirmasi, rename, multi-pilih tekan lama, kompres ZIP + ekstrak ZIP dengan penolakan entri tidak aman, cari rekursif, urut multi-mode + arah, tampil/sembunyi file tersembunyi, berbagi file (FileShareProvider), izin akses semua file dengan panduan Pengaturan.
- Belum ada dibanding target Solid Explorer (tidak ditemukan string/metode): root explorer, FTP/SMB/cloud, bookmark, tab. Ini celah fitur, bukan regresi.

## Update — LULUS (bukti biner + repo)
- Titik tiga → Pengaturan → "Cek Update" sungguhan: URL tertanam `https://raw.githubusercontent.com/Denz115/Aplikasi/main/VG%20File/version.json`, unduh ke `Download/VG File/Update`, popup "Update tersedia", pesan gagal baca data update.
- `version.json` repo konsisten: file, size, sha256 cocok APK terbit. Catatan: URL memakai branch `main` mentah — pastikan APK + version.json selalu diupload berpasangan agar cek update tidak menunjuk berkas basi.

## Regresi / risiko
- Tidak ada bukti regresi dari audit biner; UI v1.2 dinyatakan tidak berubah selain menu Pengaturan/Cek Update.
- Risiko utama: sumber `vg-file` belum ada di repo bersama — audit kode, perbaikan minimal, dan regresi sumber tidak bisa dilakukan tim sampai sumber diupload lewat Ganmo. Versi terbit ≠ lolos uji HP (briefing).
- Belum teruji: visual HP (tumpang tindih tombol/teks, popup ⓘ sejajar label), perilaku izin di Redmi Note 11, instalasi update hasil unduhan.

## Rekomendasi
1. Ganmo upload sumber `vg-file` ke repo (path usulan `VG File/src/` atau repo sumber terpisah) agar audit regresi kode bisa jalan.
2. Uji visual satu putaran di perangkat tim sebelum klaim UI lulus.
3. Celah Solid Explorer (bookmark/tab/cloud/root) diputuskan prioritasnya lewat Ganmo, jangan ditambah tanpa perintah.
