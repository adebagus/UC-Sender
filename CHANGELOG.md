# UC Sender Pro: riwayat versi

Sender CNC Urban Creator versi Tauri + Rust (penerus UC CONTROL, fork OpenBuilds CONTROL).
Installer Windows x64 (NSIS).

## 0.6.8 (Des 2026)
**Penting untuk pengguna 0.5.5 dan 0.4.14:** di versi itu, Mulai dari Baris pada bit kedua (GRBL Mythos dengan ATC menyala) bisa memotong dengan kedalaman salah atau berhenti dengan ALARM:4. Sudah diperbaiki di versi ini, dan masih diuji bersama kelompok kecil pemakai TLS.

- **Jog:** klik = 1 langkah, tahan = jog terus sampai dilepas. Tombol Jog Kontinu dihapus. Jog tahan berhenti sebelum ujung mesin kalau mesin sudah homing.
- **Stop dan Esc:** Stop tetap cepat selama file besar dibuka atau dijalankan. Selama mesin bergerak, Esc selalu menghentikan mesin dulu, baru menutup jendela.
- **USB putus saat job:** satu pesan yang jelas, dan aplikasi mengingatkan bahwa nol harus diset ulang sebelum lanjut.
- **HP:** kartu Ganti bit, progres job, dan Wizard ATC dari HP. WiFi putus menghentikan jog.
- **Simulasi** mengikuti baris G-code. Klik baris di editor untuk melihat posisi bitnya.
- **Tampilan:** gambar spindle di 3D View, panel Probe dan Kalibrasi XYZ dengan gambar bergerak, 3D View terbuka dari sudut Iso.
- **Box Creator:** jari kecil tetap mendapat tab, dan sudut panel tidak lagi terpotong.
- **Ganti bit otomatis dengan TLS (ATC)** diberi label BETA: masih diuji terbatas. Tanpa TLS, biarkan tombol ATC mati (OFF).
- **Autolevelling** diberi label BETA: coba dulu di udara dan di bahan sisa.

## 0.5.5 (20 Des 2026)
- Jog dari HP lewat QR dengan PIN, Pulihkan Nol, Box Creator, Lubang dan kantong, Gandakan file.
- Pengaturan GRBL dengan tombol Info, Autolevelling dalam bahasa Inggris.

## 0.4.14 (19 Des 2026)
- Ukur Bit dihapus, tool change kembali ke ATC biasa (firmware Mythos yang mengukur di M6).
- Popup M6: sekali klik Lanjut mesin langsung jalan (status Hold lama tidak lagi menjeda ulang).
- Error perintah ganda (Ukur Bit + M6, ALARM:4) hilang bersama Ukur Bit.
- Uji TLS pindah ke tab Troubleshooting, grup Dukungan.
- Mulai dari Baris: ATC hidup = M6 terakhir dikirim ulang (bit diukur ulang); ATC mati = nol Z tersimpan dipakai.
- Perbaikan 0.4.13 (tidak minta ganti endmill untuk bit yang sama) sekarang benar-benar terkirim.

## 0.4.10 - 0.4.13 (19 Des)
- Mulai dari Baris setelah mati listrik: homing lalu lanjut dari baris.
- Uji TLS: 10 sentuhan pelan, selisih terbesar (<=0,02 mm bagus, <=0,05 cukup).
- Z tidak turun di samping TLS, alasan minta homing ditampilkan.
- Tombol Homing lebih besar, popup USB selective suspend dihapus.

## 0.4.5 - 0.4.9 (19 Des)
- Ukur Bit dan Pulihkan Z (kemudian dihapus di 0.4.14).
- Semua gerakan Z naik dibatasi tinggi setelah homing (tidak kena limit).
- Satu title bar Windows, nama port "STM32 USB Serial".

## 0.4.0 - 0.4.4 (19 Des)
- Jog gamepad (Xbox 360, LB/RB deadman, berhenti 0,8 s saat pad lepas).
- Tool lubang mur nanas (preset M4-M10), Grid SVG, default grid 0,5 mm.
- Tombol tahan 1 detik dan popup uji probe dihapus.

## 0.3.7 - 0.3.9 (19 Des)
- Menu Tools: Surfacing, Grid, Uji daya laser, Ubah posisi file.
- Ide dari ncSender (konsep saja, tanpa salin kode).

## 0.2.9 - 0.3.6 (18 Des)
- ATC dipulihkan setelah $H, sinkron Mythos 53c, file terakhir, tombol TATAH.
- Laser: Tembak Laser, cek S vs $30 lewat Periksa File.
- Job 3D panjang (uji 3 juta baris), perbaikan alarm limit "macet".
- Kalibrasi XYZ dan Autolevelling di grup Wizard, perbaikan Surfacing, ikon baru.

## 0.1.0 - 0.2.8 (17 Des)
- Tampilan, jog dan nol, job dari file, pemulihan job, Autolevelling.
- Editor setting, teks alarm/error bahasa Indonesia, probe rotasi.
- FluidNC: baca dan simpan config.yaml.
- Periksa file, Kode Otomatis, TLS dan popup M6, Wizard ATC.

Tiap versi diuji di controller tiruan. Versi 0.6 juga sudah dipakai memotong di mesin dengan UC-100 (GRBL Mythos). Autolevelling belum diuji di mesin.
