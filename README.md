# Data Entry Roadmap (PWA)

## Upload ke GitHub Pages (sekitar 10 menit, gratis)

1. Bikin akun di github.com (skip kalau udah punya).
2. Klik **+** di kanan atas, pilih **New repository**.
   - Nama: `de-roadmap` (bebas)
   - Pilih **Public**, terus klik **Create repository**.
3. Di halaman repo, klik **uploading an existing file**.
4. Extract zip ini, terus drag **semua isinya** (index.html, manifest.webmanifest, sw.js, folder icons) ke halaman upload. Jangan folder luarnya ya.
5. Klik **Commit changes**.
6. Masuk **Settings**, terus **Pages** (di menu kiri).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)**, terus klik **Save**.
7. Tunggu 1–2 menit, refresh. Nanti muncul link kayak gini:
   `https://USERNAME.github.io/de-roadmap/`

## Install di HP

- **Android (Chrome):** buka link-nya, ketuk menu ⋮, terus pilih **Install app** atau **Tambahkan ke layar utama**.
- **iPhone (Safari):** buka link-nya, ketuk **Share**, terus pilih **Add to Home Screen**.

Abis itu app-nya kebuka full screen dan bisa dipake offline.

## Mau file APK?

1. Buka **pwabuilder.com**.
2. Paste link GitHub Pages lo, terus klik **Start**.
3. Pilih **Android**, terus **Generate Package**, abis itu download zip-nya.
4. Di dalemnya ada file `.apk` yang bisa langsung di-install di HP (izinin "install dari sumber tidak dikenal").

## Catatan penting

- Data kesimpen di HP itu aja. **Rutin backup** lewat Setting, terus Download backup.
- Pindah HP? Download backup di HP lama, terus Import file di HP baru.
- Abis edit file, naikin versi di `sw.js` (`de-roadmap-v1` jadi `v2`) biar HP ambil versi terbaru.
- Mau ganti materi roadmap? Edit array `ROADMAP` di `index.html`.
