# DQMART OMI — Website Pengelolaan Produk & Artikel

Website katalog produk **DQMART OMI Mitra Indogrosir** berbasis Laravel 12 + Supabase (PostgreSQL).

## Akun Default (setelah seeder)

| Role           | Email                | Password    |
| -------------- | -------------------- | ----------- |
| Admin (Walsan) | admin@dqmart.com     | password123 |
| Pelanggan      | pelanggan@dqmart.com | password123 |

## Langkah Instalasi

```bash
# 1. Install dependensi
composer install

# 2. Salin environment
cp .env.example .env
php artisan key:generate

# 3. Isi kredensial Supabase di .env
# DB_HOST=db.xxxx.supabase.co
# DB_PASSWORD=your-password

# 4. Jalankan migrasi & seeder
php artisan migrate
php artisan db:seed

# 5. Symlink storage
php artisan storage:link

# 6. Jalankan server
php artisan serve
```

Akses di: http://localhost:8000
Admin panel: http://localhost:8000/admin/dashboard

## Konfigurasi Supabase (.env)

```env
DB_CONNECTION=pgsql
DB_HOST=db.xxxxxxxxxxxxxxxxxxxx.supabase.co
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=your-supabase-db-password
DB_SSLMODE=require
SESSION_DRIVER=database
```

## Struktur URL Publik

| URL              | Halaman        |
| ---------------- | -------------- |
| /                | Beranda        |
| /produk          | Katalog produk |
| /produk/{slug}   | Detail produk  |
| /artikel         | Daftar artikel |
| /artikel/{slug}  | Detail artikel |
| /login           | Login          |
| /register        | Registrasi     |
| /admin/dashboard | Panel admin    |

## Tech Stack

- **Backend:** Laravel 12 + PHP 8.2
- **Database:** Supabase (PostgreSQL)
- **Frontend:** Blade + Tailwind CSS (CDN)
- **Auth:** Session database
- **Storage:** Laravel Storage (public disk)
