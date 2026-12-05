# Catatan Proyek Blokir Panggilan (per 5 Desember 2026)

## Status
- Versi 1.2, build berhasil. Belum diuji di ponsel.
- Unduhan: https://github.com/sasas699/BlokirPanggilan/releases/download/v1.2-5/app-debug.apk
- Kode sumber ada di dalam BlokirPanggilan.zip. Workflow: .github/workflows/build.yml
- Setiap push ke repository membuat rilis APK baru.

## Fitur
Daftar hitam (termasuk awalan, mis. 0812*), blokir nomor tersembunyi,
blokir nomor tidak dikenal, riwayat, banner AdMob.

## AdMob
- App ID: ca-app-pub-1962437998927599~9075397788
- Banner masih memakai ID UJI COBA (BANNER_ID di MainActivity.java).

## Belum dikerjakan
1. Uji pemblokiran di ponsel (nomor tidak dikenal dan nomor di kontak).
2. Ganti BANNER_ID dengan Ad unit ID asli.
3. Jika akan ke Play Store: kebijakan privasi, APK/AAB rilis bertanda tangan,
   tinjauan izin riwayat panggilan, persetujuan iklan.
