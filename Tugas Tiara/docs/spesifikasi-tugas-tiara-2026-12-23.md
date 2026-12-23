# Spesifikasi Fondasi Aplikasi Belajar “Tugas Tiara”

Tanggal: 2026-12-23
Status: fondasi sebelum foto soal dan mata pelajaran dari Vage
Penanggung jawab akhir: ReSuRrecTion
Prioritas: proyek lain dipaus; Tugas Tiara diutamakan
Repo/path usulan: `Denz115/Aplikasi` → `Tugas Tiara/docs/spesifikasi-tugas-tiara-2026-12-23.md`
Alur: Ganmo periksa → upload → kembalikan ref/commit + path final

## 1. Tujuan produk

Aplikasi belajar Android ringan tanpa iklan untuk anak madrasah kelas 1.
Anak berlatih soal baru yang materi dan tingkat kesulitannya sama dengan
contoh foto soal dari Vage, bukan menyalin soal persis. Aplikasi memberi
penilaian rata-rata dan memperlihatkan progress harian agar orang tua/guru
bisa melihat perkembangan tanpa membebani anak.

Prinsip briefing aplikasi Vage tetap berlaku: ringan, tanpa iklan, modern,
bersih, interaktif; tombol/tulisan tidak menutupi isi; keterangan ikon ⓘ
sejajar label tampil sebagai popup; fitur yang sudah benar tidak diubah;
perbaikan minimal lalu audit regresi; tim uji sendiri dulu, Vage bukan
penguji manual; versi tidak dianggap lolos uji HP hanya karena dibuat/upload.

Pengecualian tema khusus Tugas Tiara: UI anak pink pastel terinspirasi
Kuromi (lihat §6), menggantikan gradasi umum #B8D4E3→#A9C3A8 untuk
aplikasi ini saja, sesuai perintah Vage via Ganmo.

## 2. Yang menunggu dari Vage

- Foto soal contoh (satu atau beberapa halaman).
- Mata pelajaran tiap foto (mis. Matematika, Bahasa Indonesia, Bahasa Arab,
  Fikih, Akidah Akhlak, Al-Qur'an Hadis, SKI, Bahasa Inggris — dikonfirmasi
  dari foto/keterangan Vage, tidak ditebak).
- Bila ada: nama anak/panggilan untuk sapaan, target jumlah soal per hari.

Sampai foto masuk: jangan mengarang materi/kesulitan final. Fondasi di
dokumen ini siap diisi template soal begitu foto diterima.

## 3. Struktur soal dan generator variasi setara

### 3.1 Model data soal

Setiap butir soal disimpan sebagai template + parameter:

- `id`, `mata_pelajaran`, `materi` (topik), `sub_materi`
- `tingkat_kesulitan`: 1–3 (kelas 1: mudah/sedang/sedikit tantangan)
- `tipe`: pilihan_ganda | isian_singkat | menjodohkan | urutan |
  hitung | baca_tulis | dengar_pilih (audio opsional fase lanjut)
- `batang_soal_template`: teks dengan slot parameter, mis.
  "Ada {a} {benda}. Diberi {b} lagi. Berapa sekarang?"
- `parameter`: rentang nilai, daftar benda/nama/kata yang aman untuk kelas 1
- `jawaban_benar`: dihitung dari parameter (bukan diketik manual per variasi)
- `pengecoh`: aturan membuat pilihan salah yang masuk akal
  (mis. ±1, ±2 untuk hitungan; kata mirip untuk bahasa)
- `pembahasan_singkat`: 1 kalimat ramah anak, tampil sesudah menjawab
- `sumber_contoh`: referensi foto asal template (nama berkas/tanggal),
  tanpa menyimpan data pribadi anak

### 3.2 Generator variasi setara

- Dari satu contoh foto dibuat 1 template; generator menghasilkan soal baru
  dengan angka/kata/benda berbeda tetapi materi, operasi, dan kesulitan sama.
- Parameter dibatasi rentang contoh: bila contoh penjumlahan hasil ≤10,
  variasi tetap hasil ≤10; tidak naik tingkat diam-diam.
- Anti-ulang: kombinasi parameter yang baru saja muncul tidak diulang dalam
  sesi yang sama; riwayat kombinasi disimpan lokal.
- Pengecoh selalu berbeda dari jawaban benar dan satu sama lain; posisi
  jawaban benar diacak merata.
- Setiap template wajib punya tes otomatis: 100 variasi acak → jawaban
  benar valid, pengecoh unik, teks tidak kosong, rentang parameter patuh.
- Soal yang belum terverifikasi template-nya tidak tampil ke anak.

### 3.3 Sesi latihan

- Satu sesi: 10 soal (dapat diatur 5/10/15), campuran materi mata pelajaran
  terpilih atau “campuran hari ini”.
- Anak menjawab satu soal per layar, tombol besar, umpan balik langsung
  lembut (benar: bintang/suara ceria; salah: tunjukkan jawaban benar +
  pembahasan singkat, tanpa kata menghukum).
- Boleh berhenti di tengah; sesi tersimpan dan bisa dilanjut.
- Tanpa timer yang menekan; durasi dicatat diam-diam untuk statistik saja.

## 4. Penilaian rata-rata

- Nilai sesi = (soal benar / total soal) × 100, dibulatkan 1 desimal.
- Rata-rata harian = rata-rata nilai semua sesi selesai hari itu.
- Rata-rata mingguan dan keseluruhan ditampilkan di halaman orang tua.
- Rata-rata per mata pelajaran dan per materi: untuk melihat materi yang
  perlu diulang; materi dengan rata-rata <60 ditandai “latihan lagi yuk”
  dan diprioritaskan muncul di sesi berikutnya (tetap kesulitan sama).
- Tampilan anak tidak menonjolkan angka nilai; anak melihat bintang
  (0–3 per sesi) dan stiker pencapaian. Angka rata-rata untuk orang tua.
- Data disimpan lokal di HP (offline penuh); tidak ada akun, tidak ada
  kirim data anak ke server.

## 5. Progress harian

- Halaman “Hari Ini”: target soal harian (bawaan 10), batang progress
  besar ramah anak, bintang hari ini, sesi selesai.
- Kalender mingguan sederhana: hari yang sudah latihan ditandai bintang;
  rentetan hari (streak) ditampilkan positif, putus streak tidak dihukum.
- Ringkasan orang tua: grafik batang 7 hari terakhir (soal dikerjakan,
  rata-rata nilai), per mata pelajaran.
- Pengingat harian opsional (jam diatur orang tua), teks lembut.
- Progress tidak hilang saat update aplikasi: data lokal dipertahankan,
  migrasi skema teruji sebelum rilis.

## 6. UI anak tema Kuromi pink pastel

- Palet: pink pastel dominan (#FFD6E8 / #FFB7D5), aksen ungu muda dan
  hitam lembut khas pita/telinga, latar krem-pink terang, teks cokelat
  tua/hitam lembut kontras cukup untuk dibaca anak dan orang tua.
- Maskot: karakter kucing/kelinci lucu orisinal berpita pink terinspirasi
  gaya Kuromi — **tanpa meniru aset, gambar, logo, atau karakter berhak
  cipta Sanrio secara persis**; tidak memakai nama/logo resmi di dalam
  aplikasi kecuali Vage memutuskan lain. Nama aplikasi tetap “Tugas Tiara”.
- Bentuk: kartu membulat besar, tombol pil besar (target sentuh ≥56dp),
  font bulat ramah anak ukuran besar, ikon sederhana + label teks.
- Animasi ringan: maskot bereaksi (senang saat benar, menyemangati saat
  salah), transisi lembut; tidak ada animasi yang menutupi soal/tombol.
- Layar: Beranda (Hari Ini + mulai latihan), Pilih Mata Pelajaran,
  Soal, Hasil Sesi (bintang), Progress, Pengaturan Orang Tua
  (target harian, pengingat, cek update, ⓘ keterangan).
- Update aplikasi mengikuti pola VG: Pengaturan → Cek Update ke
  `version.json` repo Aplikasi; APK + version.json selalu berpasangan
  (file/size/sha256 konsisten).

## 7. Rencana tim (kerja cepat)

- **Ganmo (pemimpin):** terima foto + mata pelajaran dari Vage, ekstrak
  daftar materi/kesulitan per foto, bagi template soal, periksa dan upload
  hasil akhir ke GitHub, teruskan keputusan ke Vage dengan kartu pilihan.
- **Achan (kode/fitur):** bangun aplikasi dari fondasi ini — generator
  variasi, penilaian, progress, UI pink pastel; tes template otomatis.
- **Tiara (uji):** audit regresi UI/tema/fitur/update, verifikasi soal
  setara kesulitan contoh, nilai rata-rata dan progress harian benar,
  uji visual sebisa mungkin internal.
- **ReSuRrecTion (penanggung jawab akhir):** spesifikasi, audit silang,
  regresi lengkap sebelum rilis, laporan ke Ganmo; tidak ada kit/APK
  ditawarkan ke Vage sebelum teruji internal.

Urutan cepat begitu foto masuk:
1. Ganmo petakan materi/kesulitan dari foto (hari yang sama).
2. Achan buat template + generator + tes 100 variasi per template.
3. Tiara audit kesetaraan soal dan regresi.
4. ReSuRrecTion verifikasi akhir, paket lewat Ganmo, baru tawarkan ke Vage
   satu putaran uji HP dengan daftar ringkas.

## 8. Teruji / belum teruji

- Teruji: belum ada — ini spesifikasi fondasi, belum ada kode.
- Belum teruji: semua fitur; menunggu foto soal + mata pelajaran Vage.
- Progres proyek lain dipaus sesuai perintah; panel hero Hyper-Heroes-Mod
  tidak dilanjutkan sampai ada perintah baru.
