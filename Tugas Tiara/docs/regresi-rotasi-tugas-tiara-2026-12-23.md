# Laporan Regresi Rotasi/Nilai/Riwayat/Update Tugas Tiara — untuk Ganmo

Tanggal: 2026-12-23. Baseline: repo `Denz115/Hyper-Heroes-Mod` commit
`3a95b2ff06cef8680984c30c74d9b35305b50aa4`, dokumen
`docs/tugas-tiara-bank-soal-2026-12-23.md` (blob
`91a858446a254710206374aa33cdb60e4a0fce10`). Paket tar disebut hash
`948f2edc77ee7c955dff104efc275aab1d56ad1099467339ffc0eac3f067caa9`.
Path tujuan usulan laporan ini:
`docs/tugas-tiara-regresi-rotasi-2026-12-23.md`. Alur: Ganmo periksa →
upload → kembalikan ref/commit + path final. Tanpa rahasia; belum rilis,
belum lolos HP.

## Temuan akses (penting)

Di repo hanya dokumen bank soal yang ada; pohon sumber `tugas-tiara-kerja/`
(8 berkas: MainActivity/BankSoal/Soal/Penilaian/GeneratorSoal/manifest/
tema/tests) dan paket tar-nya **tidak ada di repo** (root + docs dicek;
tidak ada .tar/.zip/.b64 Tugas Tiara). Jadi hash tar belum bisa
diverifikasi dari repo, dan `tests/uji_logika.py` belum bisa dijalankan
ulang di mesin ReSuRrecTion. Minta Ganmo upload sumber/tar Tugas Tiara
(base64 parts bila perlu) supaya regresi kode bisa diulang persis.
Regresi di bawah: verifikasi dokumen + simulasi logika rotasi/nilai.

## Rotasi — lulus simulasi

- Bank 144 soal: 6 mapel (Akidah, Tarikh Islam, Fiqih, Al-Qur'an,
  Hadits, Akhlak) × 24, pilihan ganda a/b/c, penjelasan wajib.
- Sesi mapel 6 soal/hari: 4 hari berurutan tanpa pengulangan, menutup
  24 soal tepat sekali (simulasi: 24 unik/24). Sesudah itu berputar —
  materi sama, soal berulang sesudah 4 hari sesuai desain; tambah bank
  bila ingin jendela lebih panjang.
- Sesi campuran 12 soal (2/mapel): 12 hari tanpa pengulangan, menutup
  144 tepat sekali (simulasi: 144 unik/144).
- Posisi kunci a/b/c acak deterministik tanggal+ID: anak tidak menghafal
  huruf; perlu tes distribusi posisi kunci di kode sumber (belum bisa,
  sumber belum ada).
- Saring ID soal hari yang sama: sesi kedua hari sama tidak mengulang
  selama bank belum habis — catatan tepi: sesi mapel kedua hari sama
  menghabiskan 12/24; sesi ketiga/keempat masih aman, kelima bank mapel
  habis hari itu → perilaku habis (boleh ulang / arahkan mapel lain)
  perlu dipastikan di kode + UI, jangan sampai layar kosong/error.

## Nilai rata-rata — lulus semantik

Nilai hari ini = benar ÷ total × 100 (simulasi 12/12=100, 10/12=83,
8/12=67, 0/12=0). Bintang ≥85 ★★★, ≥65 ★★, >0 ★ — catatan: 10/12=83
dapat ★★, wajar. Tepi yang perlu tes kode: total 0 (belum belajar,
jangan bagi nol), pembulatan nilai, rata-rata mingguan/per mapel bila
spesifikasi awal dipakai (dokumen bank soal baru menyebut rata-rata
harian + riwayat 7 hari; pastikan tidak ada janji UI yang hilang).

## Riwayat/progress — sesuai dokumen, belum teruji kode

Target 12 soal/hari, bar+angka beranda & hasil, riwayat 7 hari
(tanggal/jumlah/benar/rata-rata/bintang, kosong = "belum belajar"),
SharedPreferences per tanggal, tanpa akun/iklan/tracker/izin internet.
Tepi perlu tes: ganti tanggal tengah malam, zona waktu, data awet saat
update APK (package id.vage.tugastiara + keystore sama), hari kosong
tidak merusak streak/rata-rata.

## Update — celah

Belum ada APK + `version.json` Tugas Tiara di repo mana pun yang kuakses
(Aplikasi folder Tugas Tiara/ baru docs; Hyper-Heroes-Mod baru dokumen).
Pola VG wajib berpasangan: APK + version.json (file/size/sha256/version/
versionCode) diupload bersamaan, cek update di Mode Orang Tua, unduh ke
Download. Build APK belum teruji (mesin Achan tanpa Java/toolchain);
build di mesin pemilik keystore + uji visual tim sebelum ditawarkan.

## Kesimpulan

Desain rotasi/nilai/riwayat konsisten dan lulus simulasi; isi soal
144 belum bisa diaudit baris-per-baris dan tes Achan belum bisa diulang
sampai sumber/tar masuk repo. Prioritas: Ganmo upload sumber Tugas
Tiara, lalu regresi kode diulang (uji_logika.py + distribusi kunci +
tepi bank habis/bagi nol), Tiara audit isi akidah/hadits/ayat + UI,
build + uji visual tim. Progres lain tetap pause.
