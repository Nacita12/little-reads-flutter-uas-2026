# Little Reads – UAS

Aplikasi pembaca berita berbasis Flutter yang menggunakan FreeNewsAPI.

## Fitur
- Beranda untuk menampilkan berita dari API.
- Pencarian berita berdasarkan kata kunci.
- Halaman Kategori dengan pilihan Teknologi, Olahraga, Ekonomi, Hiburan, dan Kesehatan.
- Berita kategori dimuat berdasarkan kata kunci melalui endpoint pencarian FreeNewsAPI.
- Halaman detail berita.
- Membuka artikel lengkap melalui browser.
- Menyimpan dan menghapus berita favorit selama aplikasi berjalan.
- Tampilan loading, error, dan tombol coba lagi.
- Navigasi bawah: Beranda, Kategori, dan Favorit.

## Teknologi
- Flutter dan Dart
- `http` untuk mengambil data API
- `url_launcher` untuk membuka tautan artikel

## Menjalankan aplikasi
1. Pastikan Flutter SDK dan Android Studio sudah terpasang.
2. Buka folder project di Android Studio atau VS Code.
3. Jalankan:
   ```bash
   flutter pub get
   flutter run
   ```

## API
Aplikasi menggunakan endpoint pencarian FreeNewsAPI:
`https://freenewsapi.ai/v1/search?q=<kata_kunci>&size=20`

## Catatan
- Kategori bekerja dengan mengirimkan kata kunci kategori ke parameter `q` pada endpoint pencarian.
- Favorit disimpan sementara di memori aplikasi. Data favorit akan kembali kosong setelah aplikasi ditutup.
- Deskripsi dan tautan berita mengikuti data yang diberikan oleh API.
