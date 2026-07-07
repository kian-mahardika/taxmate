# TaxMate Vercel Package

TaxMate adalah web statis siap deploy untuk Vercel. Paket ini berisi aplikasi utama, logo, favicon, manifest, dan konfigurasi deployment.

## Isi paket

- `index.html`: aplikasi utama TaxMate dalam satu file.
- `assets/taxmate-logo.png`: logo TaxMate yang sudah dipotong agar tampil jelas.
- `assets/favicon-32.png`, `assets/favicon-192.png`, `assets/apple-touch-icon.png`, `assets/icon-512.png`: ikon untuk browser dan PWA metadata.
- `site.webmanifest`: metadata aplikasi.
- `vercel.json`: konfigurasi Vercel untuk static hosting, clean URL, dan security headers dasar.
- `package.json`: metadata proyek dan script preview lokal.
- `docs/`: dokumen pendukung untuk essay dan framework.

## Cara preview lokal

Opsi paling cepat:

```bash
python3 -m http.server 3000
```

Lalu buka `http://localhost:3000` di browser.

## Cara deploy ke Vercel

1. Buat repository baru di GitHub.
2. Upload semua file dalam folder ini ke repository tersebut.
3. Masuk ke Vercel.
4. Klik Add New Project.
5. Pilih repository TaxMate.
6. Framework preset: Other.
7. Build command: kosongkan atau gunakan `echo Static site ready`.
8. Output directory: kosongkan.
9. Klik Deploy.

## Catatan keamanan produk

TaxMate tidak meminta password Coretax, NIK, NPWP asli, rekening bank, alamat lengkap, atau kredensial resmi pajak. Aplikasi ini memakai localStorage untuk menyimpan progres di browser pengguna.
