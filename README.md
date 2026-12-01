# Sistem Informasi Rental Kendaraan (RentCar)

## 1. Deskripsi Proyek

Sistem Informasi Rental Kendaraan (RentCar) merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pengelolaan data pada usaha rental kendaraan.

Aplikasi ini dibuat sebagai salah satu proyek perkuliahan Program Studi Sistem Informasi dengan menggunakan framework Laravel dan database MySQL.

Sistem ini dirancang untuk mempermudah pengelolaan data pelanggan, kendaraan, serta transaksi penyewaan agar informasi dapat tersimpan secara terstruktur dan lebih mudah dikelola.

## 2. Fitur Aplikasi

Beberapa fitur yang tersedia dalam aplikasi RentCar antara lain:

- **Dashboard:** Menampilkan ringkasan jumlah pelanggan, kendaraan, dan penyewaan.
- **Manajemen Pelanggan:** Menambahkan, melihat, mengubah, dan menghapus data pelanggan.
- **Manajemen Kendaraan:** Mengelola data kendaraan yang tersedia untuk disewakan, termasuk mobil dan motor.
- **Manajemen Penyewaan:** Mengelola data transaksi penyewaan kendaraan.
- **Validasi Data:** Memastikan data yang dimasukkan sesuai dengan ketentuan.
- **Notifikasi:** Menampilkan pesan ketika proses pengelolaan data berhasil atau mengalami kesalahan.

## 3. Teknologi yang Digunakan

Teknologi dan tools yang digunakan dalam pengembangan aplikasi ini:

- PHP
- Laravel
- MySQL
- HTML
- CSS
- Bootstrap
- JavaScript
- XAMPP
- Visual Studio Code

## 4. Struktur Database

Aplikasi ini menggunakan tiga tabel utama yang saling berhubungan, yaitu:

| Nama Tabel | Fungsi |
|---|---|
| Pelanggan | Menyimpan informasi data pelanggan |
| Kendaraan | Menyimpan informasi kendaraan yang disewakan |
| Penyewaan | Menyimpan data transaksi penyewaan kendaraan |

## 5. Persyaratan Sistem

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

- Windows atau sistem operasi lain yang mendukung PHP.
- XAMPP.
- PHP sesuai kebutuhan versi Laravel yang digunakan.
- Composer.
- MySQL.
- Web Browser.

## 6. Cara Menjalankan Proyek

Ikuti langkah-langkah berikut untuk menjalankan aplikasi RentCar secara lokal menggunakan XAMPP.

### A. Download Proyek

1. Buka repository GitHub ini.
2. Klik tombol **Code**.
3. Pilih **Download ZIP**.
4. Ekstrak file ZIP yang sudah diunduh.
5. Pindahkan folder proyek ke direktori:

   ```text
   C:\xampp\htdocs\rentcar
   ```

### B. Menjalankan XAMPP

1. Buka XAMPP Control Panel.
2. Jalankan Apache.
3. Jalankan MySQL.
4. Pastikan keduanya sudah berjalan.

### C. Membuat Database

1. Buka browser.
2. Akses phpMyAdmin melalui alamat:

   ```text
   http://localhost/phpmyadmin
   ```

3. Buat database baru dengan nama:

   ```text
   rentcar
   ```

### D. Konfigurasi Aplikasi

1. Buka folder proyek RentCar melalui Visual Studio Code.
2. Buka terminal pada folder proyek.
3. Jalankan perintah berikut untuk menginstal dependency:

   ```bash
   composer install
   ```

4. Salin file `.env.example` dan ubah nama salinannya menjadi `.env`.
5. Buka file `.env`, kemudian sesuaikan konfigurasi database:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=rentcar
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. Generate application key:

   ```bash
   php artisan key:generate
   ```

### E. Membuat Tabel Database

Jalankan perintah berikut pada terminal:

```bash
php artisan migrate
```

Perintah tersebut digunakan untuk membuat tabel berdasarkan migration yang tersedia di dalam proyek.

### F. Membuka Aplikasi

1. Pastikan Apache dan MySQL masih berjalan di XAMPP.
2. Buka browser.
3. Masukkan alamat berikut:

   ```text
   http://localhost/rentcar/public
   ```

4. Aplikasi Sistem Informasi Rental Kendaraan siap digunakan.

## 7. Tujuan Pengembangan

Pengembangan aplikasi ini bertujuan untuk menerapkan pengetahuan yang diperoleh selama perkuliahan, khususnya dalam pengembangan sistem informasi berbasis web, pengelolaan basis data, serta penerapan operasi CRUD menggunakan framework Laravel.

Melalui proyek ini, diharapkan proses pengelolaan data rental kendaraan dapat dilakukan secara lebih terstruktur dan efisien.

## 8. Pengembang

**Ghea Sika Aurelia**

Program Studi Sistem Informasi  
Fakultas Teknologi Informasi  
Universitas Teknologi Digital Indonesia

---

*Proyek ini dikembangkan sebagai bagian dari kegiatan pembelajaran dan pengembangan kemampuan di bidang Sistem Informasi.*
