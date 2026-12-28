# FlipPlay

FlipPlay adalah platform media berbasis web untuk menjelajahi koleksi anime, drama, manga, dan novel. Project ini menggunakan Laravel sebagai REST API backend dan frontend statis berbasis HTML, CSS, serta JavaScript.

## Tujuan Project

FlipPlay dibuat sebagai aplikasi katalog media yang memiliki alur pengguna lengkap: pengunjung dapat melihat koleksi media, pengguna dapat membuat akun dan login, sedangkan creator dapat mengelola konten mereka melalui Creator Studio.

## Fitur

- Homepage dengan koleksi media dari REST API Laravel.
- Pencarian berdasarkan judul dan filter kategori.
- Featured Media dan Latest Uploads.
- Registrasi dan login berbasis token JWT.
- Navigasi yang menyesuaikan status login dan role pengguna.
- Creator Studio dengan overview dashboard.
- Upload media menggunakan `multipart/form-data`.
- Upload thumbnail/cover berformat JPG, JPEG, PNG, atau WEBP.
- Preview thumbnail sebelum upload.
- Daftar media creator.
- Edit dan hapus media creator.
- Validasi form dan pesan error dari API.
- Penyimpanan thumbnail melalui Laravel public storage.
- Responsive layout untuk desktop, tablet, dan mobile.

## Teknologi

### Backend

- PHP `^8.2`
- Laravel `^12.0`
- Laravel Sanctum `^4.0` sebagai dependency project
- `php-open-source-saver/jwt-auth` `^2.8` untuk autentikasi API JWT
- MySQL atau SQLite sebagai database
- Composer

### Frontend

- HTML5
- CSS3
- JavaScript vanilla
- Fetch API
- Frontend statis di folder `fronted/`
- Vite tersedia untuk asset Laravel di `resources/`, tetapi halaman FlipPlay utama dijalankan langsung dari `fronted/`

## Struktur Folder

```text
flipplay-demo4/
├── app/
│   ├── Http/
│   │   ├── Controllers/       # AuthController, MediaController, UserController
│   │   ├── Middleware/        # CheckRole untuk pembatasan role
│   │   ├── Requests/          # Validasi login, register, dan media
│   │   └── Resources/         # Format response User dan Media
│   └── Models/                # User dan Media
├── config/                    # Konfigurasi Laravel, auth, filesystem, database
├── database/
│   ├── migrations/            # Struktur tabel users, media, collection, token
│   └── seeders/               # Data user, creator, dan media demo
├── fronted/
│   ├── index.html             # Homepage
│   ├── login.html             # Halaman login
│   ├── register.html          # Halaman registrasi
│   ├── creator.html           # Creator Studio
│   ├── css/style.css          # Styling seluruh halaman frontend
│   └── js/
│       ├── api.js             # Helper API, auth state, thumbnail, media card
│       └── config.js          # API base URL frontend
├── public/                    # Document root Laravel dan public storage link
├── routes/
│   ├── api.php                # REST API endpoint
│   └── web.php                # Homepage Laravel dan fallback storage
├── storage/app/public/        # File upload pada disk public
├── composer.json              # Dependency dan script Laravel
├── package.json               # Dependency asset frontend Laravel
└── vite.config.js             # Konfigurasi Vite untuk resources Laravel
```

## Persyaratan Instalasi

Pastikan sudah tersedia:

- PHP 8.2 atau lebih baru.
- Composer.
- MySQL 8 atau SQLite.
- Node.js dan npm hanya diperlukan jika ingin menjalankan/build asset Laravel di `resources/`.
- Git, jika project diambil dari repository.

## Instalasi dari Awal

Jalankan perintah berikut dari folder project:

```bash
git clone <url-repository>
cd flipplay-demo4
composer install
```

Buat file environment:

```bash
copy .env.example .env
php artisan key:generate
```

> Pada macOS/Linux, gunakan `cp .env.example .env` sebagai pengganti `copy`.

## Konfigurasi `.env`

File `.env.example` pada project menggunakan SQLite sebagai konfigurasi default. Untuk memakai MySQL, ubah bagian database menjadi:

```dotenv
APP_NAME=FlipPlay
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=flipplay
DB_USERNAME=root
DB_PASSWORD=

FILESYSTEM_DISK=local
```

Sesuaikan `DB_USERNAME` dan `DB_PASSWORD` dengan instalasi MySQL lokal. Jangan commit file `.env` karena file tersebut berisi konfigurasi lokal dan kredensial.

### Opsi SQLite

Jika ingin memakai SQLite, biarkan `DB_CONNECTION=sqlite` sesuai `.env.example`, lalu pastikan file database tersedia:

```bash
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
```

## Membuat Database MySQL

Buka MySQL client, phpMyAdmin, atau tool database lain, lalu jalankan:

```sql
CREATE DATABASE flipplay
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

Setelah itu isi `DB_DATABASE=flipplay` dan kredensial MySQL di `.env`.

## Menjalankan Migration dan Seeder

Jalankan migration:

```bash
php artisan migrate
```

Untuk mengisi data demo user, creator, dan media:

```bash
php artisan db:seed
```

Atau jalankan keduanya sekaligus pada database baru:

```bash
php artisan migrate --seed
```

Seeder menyediakan akun creator demo berikut:

```text
Email    : imel@flipplay.test
Password : 270605
Role     : creator
```

## Laravel Public Storage

Thumbnail di-upload menggunakan disk `public` ke folder `storage/app/public/thumbnails`. Buat link agar file dapat diakses dari browser:

```bash
php artisan storage:link
```

Link tersebut menghubungkan `public/storage` ke `storage/app/public`. Jalankan perintah ini setelah setup awal atau ketika `public/storage` belum tersedia.

## Menjalankan Backend Laravel

```bash
php artisan serve --host=127.0.0.1 --port=8000
```

Backend dapat diakses di:

```text
http://127.0.0.1:8000
```

Base URL API yang digunakan frontend berada di [fronted/js/config.js](fronted/js/config.js) dan default-nya adalah:

```text
http://localhost:8000/api
```

Jika backend dijalankan dengan host atau port berbeda, sesuaikan `API_BASE_URL` di file tersebut.

## Menjalankan Frontend

Frontend berada di folder `fronted/` dan tidak menggunakan route Blade Laravel. Jalankan dengan salah satu cara berikut.

### Opsi 1: VS Code Live Server

1. Pasang extension **Live Server** di VS Code.
2. Buka folder project.
3. Klik kanan `fronted/index.html`.
4. Pilih **Open with Live Server**.

### Opsi 2: Static server lain

Gunakan static server yang tersedia di komputer, kemudian arahkan document root ke folder `fronted/`. Contoh alamat yang umum digunakan:

```text
http://127.0.0.1:5500/fronted/index.html
```

Pastikan backend Laravel tetap berjalan di port `8000` dan browser dapat mengakses API tersebut.

## Alamat Akses Aplikasi

Dengan konfigurasi default:

| Bagian | Alamat |
| :--- | :--- |
| Homepage | `http://127.0.0.1:5500/fronted/index.html` |
| Login | `http://127.0.0.1:5500/fronted/login.html` |
| Register | `http://127.0.0.1:5500/fronted/register.html` |
| Creator Studio | `http://127.0.0.1:5500/fronted/creator.html` |
| Backend Laravel | `http://127.0.0.1:8000` |
| REST API | `http://127.0.0.1:8000/api` |

Port frontend dapat berbeda tergantung static server yang digunakan.

## REST API yang Tersedia

Semua endpoint berikut menggunakan prefix `/api` dari Laravel.

### Authentication

| Method | Endpoint | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Publik | Membuat akun baru |
| `POST` | `/api/auth/login` | Publik | Login dan mendapatkan token |
| `GET` | `/api/auth/me` | Auth | Mengambil user yang sedang login |
| `POST` | `/api/auth/logout` | Auth | Logout user |

### Media publik

| Method | Endpoint | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/media` | Publik/Auth | Daftar media, mendukung query `title` dan `category` |
| `GET` | `/api/media/{media}` | Publik/Auth | Detail satu media |

### Collection user

| Method | Endpoint | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/users/{user}/collection` | Auth | Melihat collection user |
| `POST` | `/api/users/{user}/collection` | Auth | Menambahkan media ke collection |
| `DELETE` | `/api/users/{user}/collection/{media}` | Auth | Menghapus media dari collection |

### Creator Studio

Endpoint Creator Studio membutuhkan token Bearer dan role `creator`.

| Method | Endpoint | Akses | Keterangan |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/creator-studio/media` | Creator | Membuat media baru dan upload thumbnail |
| `PUT/PATCH` | `/api/creator-studio/media/{media}` | Creator | Mengubah media |
| `DELETE` | `/api/creator-studio/media/{media}` | Creator | Menghapus media dan thumbnail lokalnya |

## Cara Menggunakan Creator Studio

1. Jalankan backend Laravel dan frontend static server.
2. Buka `register.html` untuk membuat akun, atau gunakan akun creator dari seeder.
3. Login melalui `login.html`.
4. Setelah login sebagai creator, buka menu **Creator Studio** atau `creator.html`.
5. Pada form upload, isi:
   - Judul.
   - Kategori: Anime, Drama, Manga, atau Novel.
   - Genre, dipisahkan dengan koma.
   - Rating 0 sampai 10.
   - Jumlah episode/chapter/unit.
   - Sinopsis.
   - Thumbnail JPG, JPEG, PNG, atau WEBP maksimal 10 MB.
6. Klik **Simpan** untuk mengirim media ke API.
7. Gunakan tombol **Edit** pada media untuk memperbarui data.
8. Gunakan tombol **Hapus** untuk menghapus media.

User dengan role biasa tidak dapat menggunakan endpoint Creator Studio. Backend akan mengembalikan `403 Forbidden` untuk request yang membutuhkan role `creator`.

## Troubleshooting Singkat

### API tidak dapat diakses

- Pastikan `php artisan serve` masih berjalan.
- Pastikan `API_BASE_URL` di `fronted/js/config.js` sesuai alamat backend.
- Periksa konfigurasi CORS jika frontend dijalankan dari origin yang berbeda.

### Thumbnail tidak muncul

- Jalankan `php artisan storage:link`.
- Pastikan file berada di `storage/app/public/thumbnails`.
- Pastikan URL `APP_URL` dan alamat backend sesuai.
- Refresh halaman setelah backend dan storage link aktif.

### Migration gagal

- Pastikan database sudah dibuat.
- Pastikan konfigurasi `DB_*` di `.env` benar.
- Pastikan service MySQL sedang berjalan.
- Jalankan `php artisan config:clear` setelah mengubah `.env` jika konfigurasi lama masih terbaca.

## Menjalankan Test

Test Laravel dapat dijalankan dengan:

```bash
php artisan test
```

## Lisensi

Project ini menggunakan struktur aplikasi Laravel dan ditujukan untuk kebutuhan pembelajaran, praktikum, serta presentasi project FlipPlay.
