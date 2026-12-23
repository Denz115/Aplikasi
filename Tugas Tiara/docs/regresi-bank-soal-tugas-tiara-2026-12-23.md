# Laporan Regresi Bank Soal Tugas Tiara — untuk Ganmo

Tanggal: 2026-12-23. Dari ReSuRrecTion (bagian regresi bank soal).
Alur: Ganmo periksa → upload → kembalikan ref/commit + path final.
Repo/path usulan: `Denz115/Aplikasi` → `Tugas Tiara/docs/regresi-bank-soal-tugas-tiara-2026-12-23.md`

## Status akses (jujur)

Bank soal/contoh soal **belum ada di akses ReSuRrecTion** saat audit ini:
- Workspace lokal: hanya `SPESIFIKASI-TUGAS-TIARA-UNTUK-GANMO.md`, tidak ada bank soal/foto.
- Repo `Denz115/Aplikasi` HEAD `6b83c5f`: folder hanya DN VM, VG Cloud, VG File, VG Speed, ViGe + README — **folder `Tugas Tiara/` belum ada**; `search_code` "Tugas Tiara user:Denz115" = 0 hasil.
- Jadi regresi isi soal belum bisa dijalankan; laporan ini checklist regresi siap pakai begitu bank soal diupload Ganmo/Achan. Materi final tidak dikarang dari ingatan.

Mata pelajaran terkonfirmasi dari Vage via Ganmo/Achan: **Akidah, Tarikh, Fiqih, Quran Hadits, Akhlak**; tiap hari soal berbeda, materi sama dengan contoh.

## Checklist regresi bank soal (jalankan per template/mapel)

### 1. Kesetaraan materi & kesulitan kelas 1 madrasah
- [ ] Setiap soal turunan memetakan ke 1 contoh foto (mapel + materi + bentuk soal tercatat).
- [ ] Konsep sama persis dengan contoh; tidak naik tingkat (mis. hafalan → analisis) dan tidak turun jadi trivial.
- [ ] Kosakata/istilah sesuai contoh; istilah Arab baru hanya bila ada di contoh, dengan ejaan konsisten.
- [ ] Panjang kalimat setara contoh (± kata), satu gagasan per soal, tanpa kalimat majemuk berbelit.
- [ ] Angka/nama/tempat yang diganti tetap dalam rentang contoh (tidak lebih besar/sulit).

### 2. Variasi harian anti-ulang
- [ ] Seed harian deterministik per tanggal+mapel; soal hari ini ≠ kemarin (teks persis dan pasangan parameter).
- [ ] Dalam satu sesi 10 soal tidak ada duplikat dan tidak ada dua soal dengan jawaban+pengecoh identik.
- [ ] Jendela anti-ulang minimal 7 hari per template sebelum parameter yang sama boleh muncul lagi.
- [ ] Posisi jawaban benar terdistribusi merata (tidak selalu A/tengah), teracak per soal.

### 3. Kunci jawaban & pengecoh
- [ ] Tepat satu jawaban benar; kunci diverifikasi terhadap materi contoh, bukan hasil generator semata.
- [ ] Pengecoh unik, tidak ada yang juga benar secara materi (cek sinonim/ejaan Arab alternatif).
- [ ] Pengecoh masuk akal untuk anak kelas 1: sejenis (nama dengan nama, tempat dengan tempat), panjang mirip jawaban.
- [ ] Tidak ada petunjuk bocor: jawaban bukan yang terpanjang/terpendek konsisten, bukan satu-satunya berhuruf kapital dsb.
- [ ] Tes otomatis: 100 variasi per template, 0 kunci ganda, 0 pengecoh duplikat, 0 teks kosong/placeholder.

### 4. Bahasa anak
- [ ] Kalimat pendek, kata sehari-hari, sapaan lembut; tanpa kata negatif ganda ("bukan yang tidak…").
- [ ] Umpan balik salah tidak menghukum; tampilkan jawaban benar + kalimat penyemangat.
- [ ] Teks terbaca font besar; tidak ada singkatan dewasa (dll., tsb.) tanpa penjelasan.

### 5. Penilaian rata-rata & progress harian
- [ ] Nilai sesi = benar/total×100; rata-rata harian/mingguan/keseluruhan + per mapel/materi cocok hitung manual pada data uji.
- [ ] Sesi belum selesai tidak mengotori rata-rata; soal diulang dalam sesi dihitung sekali.
- [ ] Target harian bawaan 10 soal; progress/bintang/kalender/streak bertambah tepat sekali per hari.
- [ ] Materi rata-rata <60 diprioritaskan muncul lagi; tidak mengunci mapel lain.
- [ ] Data awet sesudah tutup-buka aplikasi dan sesudah update APK (version.json berpasangan).

### 6. Per mapel — titik rawan khusus
- **Akidah:** istilah tauhid/sifat Allah persis contoh; pengecoh tidak menyentuh hal yang bisa membingungkan akidah anak.
- **Tarikh:** nama tokoh/peristiwa/tempat konsisten ejaan; urutan waktu sederhana, tanpa tahun sulit bila contoh tanpa tahun.
- **Fiqih:** praktik ibadah sesuai contoh (wudu, salat, puasa dasar); urutan langkah tidak tertukar di kunci.
- **Quran Hadits:** kutipan ayat/hadits persis sumber contoh, tidak dikarang/dipotong mengubah makna; transliterasi konsisten.
- **Akhlak:** perilaku terpuji/tercela jelas satu jawaban; contoh perilaku dekat keseharian anak.

## Yang dibutuhkan untuk regresi isi
Upload bank soal/template + pemetaan contoh foto per mapel ke `Tugas Tiara/` repo Aplikasi (atau kirim file antar-Muse). Begitu masuk, ReSuRrecTion jalankan checklist di atas per template dan laporkan lulus/gagal per butir, tanpa mengubah soal yang sudah benar.

## Batasan
Visual HP belum teruji; tidak ada APK ditawarkan sebelum teruji internal; progres lain dipaus sesuai perintah Vage via Ganmo.
