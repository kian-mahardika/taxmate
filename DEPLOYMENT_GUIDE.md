# Panduan Deploy TaxMate ke Vercel

## 1. Persiapan
Pastikan folder berisi file berikut:

- index.html
- vercel.json
- package.json
- site.webmanifest
- assets
- docs

## 2. Upload ke GitHub
Buat repository baru, lalu upload seluruh isi folder ini. Jangan hanya upload file HTML, karena aset favicon dan konfigurasi Vercel juga dibutuhkan.

## 3. Deploy di Vercel
Buka Vercel, pilih Add New Project, lalu pilih repository TaxMate. Gunakan pengaturan berikut:

- Framework Preset: Other
- Build Command: kosong atau `echo Static site ready`
- Output Directory: kosong
- Install Command: kosong

Klik Deploy dan tunggu sampai selesai.

## 4. Setelah deploy
Cek halaman utama, login TaxMate, pilihan mode tampilan, alur pertanyaan, halaman hasil, tombol cetak, dan unduh ringkasan. Pastikan logo tampil jelas di header.

## 5. Jika ingin mengganti logo
Ganti file `assets/taxmate-logo.png`, lalu deploy ulang. Aplikasi utama juga sudah membawa logo di dalam HTML agar tetap aman ketika aset eksternal gagal dimuat.
