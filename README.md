# Rapor Digital PWA (Siap GitHub Pages)

## Isi Paket
- `index.html` — Halaman utama aplikasi beserta meta tag PWA & handler tombol instalasi.
- `manifest.webmanifest` — Konfigurasi aplikasi PWA dengan ikon PNG (`192x192` dan `512x512`).
- `sw.js` — Service Worker untuk caching aset statis di jalur relatif `./`.
- `icon-192.png` & `icon-512.png` — Ikon aplikasi untuk layar utama Android, iOS, dan desktop.

## Langkah Unggah ke GitHub Pages
1. Buat repositori baru di GitHub (misalnya `rapor-digital`).
2. Unggah **semua isi di dalam folder** ke root repositori (bukan zip-nya, dan pastikan `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, serta `icon-512.png` berada sejajar di root).
3. Masuk ke tab **Settings** → **Pages** pada repositori.
4. Pada bagian **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu beberapa saat hingga tautan `https://<username>.github.io/<nama-repo>/` aktif.
