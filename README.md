<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>


## Web Ticketing App | Bimbingan Karir 2025

Web Ticketing App dirancang untuk publikasi, pemesanan, dan pengelolaan acara secara efisien. Proyek ini dikembangkan menggunakan Laravel yang fokus pada kecepatan performa dan antarmuka pengguna yang intuitif.

### Sisi Pengguna (Client Side):

- Eksplorasi Acara: Katalog acara interaktif (Konser, Seminar, Workshop).
- Penyaringan Cerdas: Filter berdasarkan kategori untuk pencarian cepat.
- Sistem Reservasi: Alur pembelian tiket yang aman dan terintegrasi.
- Profil Personal: Manajemen riwayat pesanan dan data pengguna.

### Sisi Administrator (Admin Panel):

- Dashboard Manajemen: Statistik penjualan dan jumlah peserta.
- Olah Data Acara: CRUD (Create, Read, Update, Delete) informasi acara.
- Manajemen Inventori: Kontrol stok tiket dan harga.


### Teknologi
- Backend: Laravel
- Frontend: Tailwind CSS & Vite
- Template Engine: Blade Templating
- Database: MySQL
- Tools: NodeJs

### Langkah Instalasi
1. Clone Repository

- git clone https://github.com/gent0nk/Project_BK_2025-web-ticketing-app
- cd WBK-2025_Ticketing-App

2. Instal Dependensi

- masuk terminal
- composer install
- npm install
- Konfigurasi .env

4. Salin .env.example menjadi .env.

5. Sesuaikan DB_DATABASE, DB_USERNAME, dan DB_PASSWORD.

6. Setup Database
- Buat database di phpMyAdmin sesuai nama di .env. 
- contoh nama db disini ticketing_app maka buat db dengan nama ticketing_app 

7. Generate Key & Migrasi

- php artisan key:generate
- php artisan storage:link
- php artisan migrate --seed

8. Running App / Menjalankan
- Buka dua terminal:
- Terminal 1: php artisan serve
- Terminal 2: npm run dev
- Akses: http://127.0.0.1:8000