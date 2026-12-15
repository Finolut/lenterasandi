# Lentera Sandi

**Portal Literasi & Edukasi Keamanan Informasi**
Dinas Komunikasi dan Informatika Provinsi Jawa Timur — Bidang Persandian & Keamanan Informasi

---

## Tentang

Lentera Sandi adalah portal web yang menyediakan literasi dan edukasi keamanan informasi bagi ASN dan masyarakat Jawa Timur. Portal ini dibangun sebagai sarana distribusi pengetahuan terkait persandian, keamanan siber, dan literasi digital melalui koleksi e-book dan artikel informasi.

### Fitur Utama

- **Koleksi E-Book** — Perpustakaan digital berisi buku panduan keamanan informasi, keamanan siber, dan literasi digital. Mendukung baca online (PDF viewer) dan unduh langsung.
- **Artikel & Informasi** — Halaman berita dan pengumuman terkait keamanan informasi. Mendukung kategori: Pengumuman, Kegiatan, dan Informasi.
- **Sinkronisasi Berita Diskominfo** — Otomatis mengimpor artikel dari portal resmi [Diskominfo Jawa Timur](https://kominfo.jatimprov.go.id) via web scraping.
- **Sistem Berkas Pendukung** — Lampiran dokumen pada artikel dengan dua mode akses:
  - **Publik** — Siapa saja bisa mengunduh langsung.
  - **Perlu Ajukan** — Pemohon mengisi formulir, admin menyetujui, lalu token unduh sekali pakai (format `LS-XXXX-XXXX`) dikirim via WhatsApp.
- **E-Book Rekomendasi Mingguan** — Admin dapat menandai satu e-book sebagai rekomendasi yang ditampilkan di hero section beranda.
- **Panel Admin** — Dashboard lengkap untuk manajemen e-book, artikel, pesan masuk, permohonan akses berkas, dan pengelolaan user.

---

## Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Backend | PHP 8.3+, Laravel 13 |
| Frontend | Livewire 4, Flux UI, Tailwind CSS 4 |
| Database | SQLite (default) / MySQL / PostgreSQL |
| Storage | Local filesystem / Supabase S3 |
| Build Tool | Vite 8 |
| PDF | Inline PDF viewer untuk baca e-book online |

---

## Prasyarat

- **PHP** >= 8.3 dengan ekstensi: `curl`, `mbstring`, `openssl`, `pdo_sqlite` (atau driver DB lain)
- **Composer** >= 2.x
- **Node.js** >= 20.x dan **npm**
- **Git**

---

## Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/jatimprovcsirt/lenterasandi.git
cd lenterasandi
```

### 2. Install Dependencies

```bash
composer install
npm install
```

### 3. Konfigurasi Environment

```bash
cp .env.example .env
php artisan key:generate
```

Edit file `.env` sesuai kebutuhan:

```env
APP_NAME="Lentera Sandi"
APP_URL=http://localhost:8000

# Database (default SQLite)
DB_CONNECTION=sqlite

# Opsional: Supabase S3 untuk file storage
# AWS_ACCESS_KEY_ID=...
# AWS_SECRET_ACCESS_KEY=...
# AWS_ENDPOINT=https://your-project.supabase.co/storage/v1/s3
```

### 4. Migrasi Database & Seeder

```bash
php artisan migrate
php artisan db:seed
```

Seeder akan membuat akun admin default.

### 5. Build Frontend Assets

```bash
npm run build
```

### 6. Jalankan Development Server

```bash
composer dev
```

Atau secara manual:

```bash
php artisan serve
```

Akses portal di `http://localhost:8000`.

---

## Struktur Direktori

```
lenterasandi/
├── app/
│   ├── Console/Commands/      # Artisan commands (sync artikel)
│   ├── Livewire/              # Livewire components
│   │   └── Admin/             # Panel admin (Dashboard, EbookManager, NewsManager, dll)
│   ├── Models/                # Eloquent models
│   │   ├── Ebook.php          # Model e-book
│   │   ├── Informasi.php      # Model artikel/informasi
│   │   ├── PermohonanAkses.php # Model permohonan akses berkas
│   │   ├── BerkasToken.php    # Model token unduh sekali pakai
│   │   └── User.php           # Model user/admin
│   └── Services/
│       └── JatimprovArticleService.php  # Scraper berita Diskominfo Jatim
├── database/
│   ├── migrations/            # Skema database
│   └── seeders/               # Data awal (admin user)
├── resources/views/
│   ├── pages/                 # Halaman utama
│   │   ├── home.blade.php     # Beranda portal
│   │   ├── ebooks/            # Halaman publik e-book
│   │   ├── informasi/         # Halaman publik artikel
│   │   ├── admin/             # Halaman panel admin
│   │   └── auth/              # Halaman login
│   └── components/            # Komponen reusable (navbar, footer, sidebar)
├── routes/
│   └── web.php                # Routing: publik, auth, dan admin
└── .env.example               # Template konfigurasi environment
```

---

## Artisan Commands

### Sinkronisasi Artikel Diskominfo Jatim

```bash
# Impor maksimal 25 artikel baru dari 5 halaman pertama
php artisan artikel:sync-jatimprov

# Kustomisasi jumlah dan halaman
php artisan artikel:sync-jatimprov --limit=50 --pages=10 --start-page=3
```

---

## Halaman & Routes

| Route | Deskripsi |
|-------|-----------|
| `/` | Beranda portal |
| `/koleksi` | Koleksi e-book publik |
| `/koleksi/{id}` | Detail e-book |
| `/koleksi/{id}/baca` | Baca e-book online (PDF) |
| `/koleksi/{id}/download` | Unduh e-book |
| `/informasi` | Daftar artikel/informasi |
| `/informasi/{id}` | Detail artikel |
| `/login` | Login admin |
| `/admin` | Dashboard admin |
| `/admin/ebooks` | Manajemen e-book |
| `/admin/informasi` | Manajemen artikel |
| `/admin/pesan` | Pesan masuk & permohonan akses |
| `/admin/users` | Manajemen user admin |
| `/admin/ebook-mingguan` | E-Book rekomendasi mingguan |

---

## Kontributor

- **Lutfino Athallah Pratama** — Pengembang utama (Mahasiswa Magang, Bidang Persandian & Keamanan Informasi, Dinas Komunikasi dan Informatika Provinsi Jawa Timur)

---

## Lisensi

Hak cipta &copy; 2025-2026 Dinas Komunikasi dan Informatika Provinsi Jawa Timur.
Seluruh hak dilindungi.
