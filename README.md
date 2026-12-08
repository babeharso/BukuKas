# Buku Kas

Aplikasi Android untuk mencatat pemasukan dan pengeluaran harian.
Ada 5 kolom: Tanggal, Keterangan, Masuk, Keluar, dan Saldo (dihitung otomatis).

## Cara mendapatkan APK (tanpa install apa pun di komputer)

1. Buat akun di https://github.com (gratis) kalau belum punya.
2. Klik **+** di pojok kanan atas → **New repository**. Beri nama `BukuKas`, pilih **Public** atau Private, lalu klik **Create repository**.
3. Di halaman repo yang masih kosong, klik link **uploading an existing file**.
4. Ekstrak `BukuKas.zip`, lalu seret **semua isinya** (folder `app`, `.github`, dan file-file lain) ke halaman itu. Klik **Commit changes**.
   - Folder `.github` kadang tersembunyi. Di Windows, aktifkan View → Hidden items. Kalau gagal diseret, buat file manual lewat **Add file → Create new file**, beri nama `.github/workflows/build-apk.yml`, lalu tempel isinya.
5. Buka tab **Actions**. Proses build berjalan sekitar 3–5 menit sampai tanda centang hijau muncul.
6. Buka halaman utama repo → **Releases** (kolom kanan) → unduh **BukuKas.apk** langsung dari HP.
7. Di HP, buka file APK-nya. Kalau diminta, izinkan "Instal dari sumber tidak dikenal", lalu pasang.

## Catatan penting

- Data tersimpan **di HP saja** (offline). Kalau aplikasi dihapus atau HP hilang, data ikut hilang.
  Rutin tekan **Backup** dan kirim filenya ke WhatsApp/Drive/Email sendiri.
- Untuk memindahkan data ke HP baru: buka file backup, salin semua isinya, lalu tekan **Pulihkan** dan tempel.
- APK ditandatangani dengan kunci tetap (`app/bukukas.jks`), jadi versi baru bisa dipasang di atas versi lama tanpa kehilangan data. Jangan hapus file itu. Kunci ini cocok untuk dipakai sendiri, bukan untuk Play Store.
