# Pelacak Jadwal Murojaah Tahfidz — Project Android (Auto-Build GitHub Actions)

Project ini membungkus aplikasi web **Pelacak Murojaah Tahfidz Mingguan** menjadi aplikasi Android (`.apk`) menggunakan Android WebView, lengkap dengan dukungan penyimpanan progres otomatis (`localStorage`), ekspor/impor cadangan JSON, dan laporan WhatsApp.

## Cara Build Menjadi File `.apk` via GitHub (Gratis Tanpa Install Compiler di HP)

1. **Ekstrak File ZIP**
   Ekstrak seluruh isi file ZIP ini menggunakan **ZArchiver** ke dalam satu folder baru.

2. **Buat Repository Baru di GitHub**
   - Buka [github.com](https://github.com) dan login ke akun Anda.
   - Tekan tombol **+** (pojok kanan atas) -> **New repository**.
   - Beri nama repository (misalnya: `pelacak-murojaah-tahfidz`), pilih **Public** atau **Private**, lalu klik **Create repository**.

3. **Unggah Seluruh File Project ke Repository**
   - **Cara Termudah (via Git / Termux / PC):** Push seluruh folder hasil ekstrak ke branch `main`.
   - **Cara via Browser HP:**
     - Klik **uploading an existing file**, lalu unggah seluruh file dan folder (`settings.gradle`, `build.gradle`, `gradle.properties`, `app/`, dll.).
     - *Catatan penting untuk browser HP:* Browser HP sering kali menyembunyikan folder berawalan titik (`.github`). Jika folder `.github` tidak ikut terunggah, klik **Add file -> Create new file**, ketik nama file persis:
       `.github/workflows/build-apk.yml`
       lalu salin-tempel isi file `build-apk.yml` dari hasil ekstrak ZIP dan klik **Commit changes**.

4. **Unduh File `.apk` yang Sudah Jadi**
   - Buka tab **Actions** di repository GitHub Anda.
   - Klik workflow **Build Android APK** yang sedang berjalan (tunggu sekitar 1–2 menit hingga muncul tanda centang hijau ✅).
   - Gulir ke bagian paling bawah halaman tersebut pada bagian **Artifacts**, lalu klik **`Pelacak-Murojaah-Tahfidz-APK`** untuk mengunduh file `.apk` siap pasang di HP Android Anda.
