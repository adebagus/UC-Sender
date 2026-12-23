# UC Sender Pro

Aplikasi sender CNC untuk Windows (64-bit) dari [Urban Creator](https://urbancreator.id). Dipakai dengan controller Urban Creator UC-100 (GRBL Mythos), dan juga mendukung controller grbl, grblHAL, dan FluidNC.

A CNC sender for Windows (64-bit) by Urban Creator, made for the UC-100 controller (GRBL Mythos) and also working with grbl, grblHAL and FluidNC controllers.

## Tangkapan layar / Screenshots

![Tampilan utama / Main screen](docs/screenshots/01-utama-terang.webp)

| | |
|---|---|
| ![Mode gelap / Dark mode](docs/screenshots/02-utama-gelap.webp)<br>**Mode gelap** · Dark mode | ![English](docs/screenshots/03-english.webp)<br>**Tampilan English** · English UI |
| ![Simulasi / Simulation](docs/screenshots/15-simulasi.webp)<br>**Simulasi per baris G-code** · Line-by-line simulation | ![Kalibrasi / Calibration](docs/screenshots/16-kalibrasi.webp)<br>**Kalibrasi steps/mm bergambar** · Illustrated steps/mm calibration |
| ![Menu Tools](docs/screenshots/04-menu-tools.webp)<br>**Menu Tools, 8 alat** · Tools menu, 8 gadgets | ![Mulai dari Baris / Start from line](docs/screenshots/11-mulai-dari-baris.webp)<br>**Mulai dari Baris** · Start from line |
| ![Box Creator](docs/screenshots/05-box-creator.webp)<br>**Box Creator (dogbone / T-bone)** · Finger-joint box maker | ![Lubang dan kantong / Holes and pockets](docs/screenshots/06-lubang-kantong.webp)<br>**Lubang dan kantong** · Holes and pockets |

<p align="center"><img src="docs/screenshots/17-probe.webp" alt="Panel Probe dengan gambar bergerak / Animated probe panel" width="300"> <img src="docs/screenshots/10-jog-hp.webp" alt="Jog dari HP / Phone jog page" width="250"><br><b>Probe dengan gambar bergerak, dan jog dari HP</b> · Animated probe panel, and phone jog</p>

## Fitur utama

- **Jog ala gSender:** tekan singkat = 1 langkah, tahan = jog terus sampai dilepas, termasuk 4 arah diagonal.
- **Jog dari HP:** buka lewat QR di tombol Jog HP (pakai PIN). Jalankan, Pause, Lanjut, Mulai Probe dan Home harus ditahan 1 detik supaya tidak kepencet. HP yang terputus saat job jalan hanya bisa melihat sampai job selesai (kecuali Stop), dan tombol yang ditekan saat putus tidak pernah terkirim belakangan.
- **Lanjut setelah mati listrik:** Mulai dari Baris, catatan job yang terputus, dan Pulihkan Nol (cadangan nol G54 di PC, 5 catatan terakhir, aktif setelah homing).
- **Tools tanpa CAM:** Surfacing, Grid, Lubang mur nanas, Uji daya laser, Ubah posisi, Gandakan file, Lubang dan kantong, Box Creator. Hasilnya G-code yang bisa dilihat dulu di tampilan 3D.
- **Autolevelling (BETA):** probe permukaan benda kerja, lalu tinggi Z job disesuaikan dengan peta itu. Coba dulu di udara dan di bahan sisa.
- **Probe dan ganti tool:** panel Probe (Z, XYZ pojok, pinggir, tengah, putar) dengan gambar bergerak sesuai urutan geraknya, Wizard ATC, Uji TLS. Ganti bit dengan TLS masih **BETA** dan diuji terbatas; tanpa TLS, biarkan ATC mati (OFF).
- **Simulasi:** bit di tampilan 3D mengikuti baris G-code, berguna untuk mencari baris setelah mati listrik.
- **Periksa File** sebelum jalan: area mesin, baris yang tidak dikenal, ganti tool, peta autolevel.
- Bahasa Indonesia dan English, mode terang dan gelap.

## Unduh

1. Buka tab [Releases](https://github.com/adebagus/uc-sender/releases/latest).
2. Di bagian **Assets**, unduh file `UC-Sender-Pro_<versi>_x64-setup.zip`.

## Pasang

1. Ekstrak file zip.
2. Jalankan installer (`.exe`) di dalamnya, lalu ikuti petunjuknya.

File `.exe` di halaman yang sama adalah installer yang sama tanpa zip. Hash SHA-256 kedua file ada di `SHA256SUMS.txt`.

Installer belum ditandatangani (code signing), jadi Windows SmartScreen bisa menampilkan peringatan "unrecognized publisher" saat pertama dijalankan.

Saat aplikasi pertama kali dibuka, Windows juga menanyakan izin jaringan. Klik **Allow access** (Izinkan akses) supaya Jog HP bisa dipakai.

Riwayat versi: [CHANGELOG.md](./CHANGELOG.md)

## Persyaratan

- Windows 10/11, 64-bit.
- Controller CNC berbasis GRBL Mythos (UC-100), grbl, grblHAL, atau FluidNC, lewat USB.

## Lisensi

GPL-3.0, lihat [LICENSE](./LICENSE). Berbasis [OpenBuilds CONTROL](https://github.com/OpenBuilds/OpenBuilds-CONTROL); tidak berafiliasi dengan OpenBuilds.

Kode sumber tiap versi ada di halaman [Releases](https://github.com/adebagus/uc-sender/releases), di samping installer-nya (`UC-Sender-Pro_<versi>_source.zip`).

## Tautan

- Situs: [urbancreator.id](https://urbancreator.id)
- Forum: [forum.urbancreator.id](https://forum.urbancreator.id)
