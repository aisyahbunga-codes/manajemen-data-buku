# Sistem Informasi Manajemen Data Buku

Aplikasi web berbasis **Laravel** dan **MySQL** untuk mengelola inventaris dan pendataan koleksi buku secara terstruktur, cepat, dan mudah digunakan.

## ✨ Fitur Utama
- **Manajemen Data Buku (CRUD):** Menambah, melihat detail, memperbarui, dan menghapus data buku (judul, penulis, penerbit, tahun terbit, kategori, dan stok).
- **Pencarian & Filter Data:** Memudahkan pencarian koleksi buku berdasarkan judul, penulis, atau kategori tertentu.
- **Validasi Input:** Memastikan setiap data buku yang masuk tersimpan dengan format yang akurat dan konsisten.
- **Antarmuka Responsif:** Tampilan tabel dan formulir yang rapi serta nyaman diakses dari berbagai ukuran layar.

## 🛠️ Teknologi yang Digunakan
- **Backend:** PHP, Laravel
- **Frontend:** Blade Template, Tailwind CSS, JavaScript
- **Database:** MySQL

## 🚀 Cara Menjalankan di Lokal
1. Clone repository ini:
   `git clone https://github.com/aisyahbunga-codes/manajemen-data-buku.git`
2. Masuk ke direktori proyek dan install dependensi:
   `cd manajemen-data-buku` lalu jalankan `composer install` dan `npm install`
3. Salin file `.env.example` menjadi `.env` lalu jalankan `php artisan key:generate`
4. Atur koneksi database pada file `.env`, lalu jalankan `php artisan migrate` dan `php artisan serve`
