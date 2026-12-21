# Contoh Landing Page Emergent.sh: Workshop Kayu

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Ini contoh edukasi, bukan bisnis sungguhan.** Repo ini menunjukkan seperti apa landing page satu halaman yang dibuat dengan AI builder [Emergent.sh](https://emergent.sh), dengan contoh iklan workshop industri kayu yang dijual di Purworejo. Cocok untuk pemula yang mau belajar struktur landing page lalu mengubahnya untuk bisnisnya sendiri. Tidak ada penjualan, pemesanan, atau layanan di sini.

**Lihat contoh langsung: https://alfindigital.github.io/lp-emergent-ex-kriyaworks/**

Catatan: tombol WhatsApp di contoh memakai nomor placeholder (`YOUR_WHATSAPP_NUMBER`), jadi tidak mengarah ke siapa pun. Halaman langsung memuat skrip dan lencana milik Emergent.

## Isi halaman

Satu halaman (`frontend/src/App.js`) dengan bagian: hero (judul, harga contoh, tombol WhatsApp dan Maps), ringkasan angka, alasan memilih, galeri, spesifikasi, persona pembeli, dan FAQ. Di `frontend/public/index.html` ada meta tag SEO dan data terstruktur JSON-LD.

## Cara pakai sebagai template

1. Fork atau clone repo ini.
2. Edit `frontend/src/App.js`: ganti `YOUR_WHATSAPP_NUMBER` dengan nomor WhatsApp kamu (format `628xx`), lalu ganti nama bisnis, deskripsi, harga, alamat, dan tautan peta.
3. Edit meta tag di `frontend/public/index.html` (judul, deskripsi, gambar og, URL).
4. Deploy ke hosting statis (Netlify, Vercel, Cloudflare Pages, atau GitHub Pages).

## Menjalankan di komputer sendiri

Butuh Node.js dan npm. Frontend ada di folder `frontend/`.

```bash
git clone https://github.com/alfindigital/lp-emergent-ex-kriyaworks.git
cd lp-emergent-ex-kriyaworks/frontend
npm install
npm run start    # server dev
npm run build    # hasil build ke frontend/build
```

Folder `backend/` (FastAPI + MongoDB) adalah bawaan Emergent dan tidak dipakai oleh halaman ini.

## Teknologi

React 19 dan Create React App (lewat CRACO). Tampilan utama memakai gaya inline di `App.js`.

## Deploy otomatis

Setiap push ke `main` menjalankan GitHub Actions `Deploy to GitHub Pages` yang membangun `frontend/` dan menerbitkannya ke alamat contoh di atas.

## Lisensi

[MIT](LICENSE)
