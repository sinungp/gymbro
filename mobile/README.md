# GymBro mobile

Jalankan `python3 -m http.server 8000` dari direktori utama repositori dan buka http://localhost:8000/mobile/. Tidak perlu proses build.

- Pilih member untuk membuka barcode dan jurnal lokal. Profil hanya memisahkan data, tanpa autentikasi. Gunakan perangkat pribadi.
- Gambar barcode disimpan di IndexedDB dan catatan di localStorage. Data ini terpisah dari aplikasi utama dan tidak disinkronkan ke Google Sheets. Menghapus data situs juga menghapus salinan lokal.
- Menu Program dapat dibuka tanpa memilih member. Enam kelompok otot memuat 28 animasi GIF dengan gambar WebP saat animasi dihentikan atau pengurangan gerakan diaktifkan.
- Untuk fitur Google Sheets dan riwayat makan, kembali ke aplikasi utama.

## Uji manual

1. Buka tautan versi mobile dari halaman utama dan periksa pilihan member.
2. Unggah gambar uji, muat ulang, lalu pastikan member lain tidak menampilkan gambar tersebut.
3. Buka setiap paket latihan, hentikan dan putar GIF, lalu ketuk satu gerakan untuk memperbesar.
4. Kembali ke halaman utama dan periksa bahwa data jurnal utama tidak berubah.
