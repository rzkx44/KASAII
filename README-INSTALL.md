# KasPintar AI — Proyek Aplikasi Android (APK)

Proyek ini sudah membungkus `KasPintar AI.html` lengkap dengan:
- Ikon aplikasi emerald KasPintar AI (semua resolusi Android)
- Dukungan penyimpanan lokal (`localStorage`)
- Izin mikrofon & Web Speech API untuk **Catat via Suara**
- Dukungan **Export CSV & Backup JSON** langsung ke folder `Download` HP
- Dukungan **Pulihkan Backup JSON** via pemilih file Android
- Manifest & Service Worker (`manifest.json`, `sw.js`) untuk mode PWA

---

## Cara 1: Build APK Otomatis Tanpa Install Android Studio (GitHub Actions)
1. Buat repository baru di GitHub (bisa Private).
2. Ekstrak ZIP ini lalu unggah semua isinya (termasuk folder `.github`) ke repository tersebut.
3. Buka tab **Actions** → pilih workflow **Build KasPintar AI APK** → tunggu sekitar 2–3 menit.
4. Unduh artifact **KasPintarAI-APK** (`KasPintarAI-ready-to-install.apk`), salin ke HP Android, lalu install.

## Cara 2: Build APK Lokal via Android Studio
1. Ekstrak ZIP ini.
2. Buka **Android Studio** → pilih **Open** → arahkan ke folder hasil ekstrak.
3. Tunggu proses Gradle Sync selesai.
4. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File `.apk` siap install akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Cara 3: Install Cepat Sebagai PWA (Tanpa File APK)
Gunakan file `KasPintarAI-PWA.zip`, unggah ke hosting HTTPS gratis (Netlify Drop / Vercel / GitHub Pages), lalu buka URL-nya di Google Chrome Android → ketuk menu **⋮ → Instal aplikasi / Tambahkan ke layar utama**.

> **Catatan:** Karena antarmuka memakai Tailwind CDN, FontAwesome, dan Chart.js dari internet, pastikan HP memiliki koneksi internet saat pertama kali membuka aplikasi.
