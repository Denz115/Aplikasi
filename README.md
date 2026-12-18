# Aplikasi

Kumpulan aplikasi Android buatan Vage — ringan, tanpa iklan. Unduh file `.apk` versi terbaru dari folder masing-masing aplikasi, lalu pasang di HP.

## Daftar Aplikasi

| Aplikasi | Versi terbaru | Keterangan |
|---|---|---|
| [VG Speed](VG%20Speed/) | v2.1 | Tes kecepatan internet (ping, jitter, download, upload) server Cloudflare, tema gradasi pastel, background foto sendiri, riwayat & bagikan hasil gambar. Sejak v2.1 bisa cek & pasang update langsung dari aplikasi. |

## Cara update

- **VG Speed v2.1 ke atas**: aplikasi memeriksa update sendiri saat dibuka. Kalau ada versi baru, muncul popup — ketuk **Update**, APK terunduh dan layar install Android terbuka. Bisa juga manual lewat **Pengaturan → Cek Update**.
- Versi lama / aplikasi lain: unduh APK terbaru dari folder aplikasinya di repo ini, lalu pasang menimpa versi lama (data & pengaturan tetap aman).

## Struktur repo

Setiap aplikasi punya folder sendiri berisi file APK per versi dan `version.json` (penunjuk versi terbaru yang dibaca aplikasi untuk cek update), contoh:

```
VG Speed/
├── VGSpeed-v2.0.apk
├── VGSpeed-v2.1.apk
└── version.json
```
