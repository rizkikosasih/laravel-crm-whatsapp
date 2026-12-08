# AGENTS.md - Workspace Rules (laravel-crm-whatsapp)

Aturan spesifik repositori `laravel-crm-whatsapp` (Laravel 12, PHP 8.2+, TALL Stack Tailwind CSS v4, Alpine.js 3, Livewire 3, Evolution API, ImageKit.io). Seluruh standar umum rekayasa, alur Git, isolasi linter/formatter, keamanan, dan aktivasi skill (`laravel-guidelines`, `database-standards`, `security-audit`, `impeccable`, `humanizer`, `docker-container-standards`, `architecture-decision-records`, `workspace-documentation`) diwarisi dari `AGENTS-GLOBAL.md`.

## 1. Arsitektur Lapisan & Modul Antarmuka

- Pemisahan tanggung jawab ditempatkan pada `app/Repositories/` dan `app/Services/`; komponen Livewire dan controller hanya memanggil lapisan Service tanpa mengeksekusi kueri Eloquent langsung.
- Aset CSS dan JS khusus modul dimuat selektif melalui `@push('styles')` dan `@push('scripts')` ke `@stack` pada layout utama.
- Pengelolaan hak akses berbasis peran dan izin menggunakan `spatie/laravel-permission`, sedangkan pembuatan invoice PDF memakai DomPDF dan penyimpanan media memakai ImageKit.io.

## 2. Konfigurasi Lingkungan & Infrastruktur

- Kredensial `EVOLUTION_*` dan `IMAGEKIT_*` wajib diisolasikan di `.env` serta diakses melalui `config/`.
- Nilai bawaan `EVOLUTION_INSTANCE_NAME=crm-whatsapp` pada konfigurasi, seeder, dan Docker adalah nama instance runtime Evolution API, bukan nama repositori, sehingga tidak diubah.
- Lingkungan pengembangan lokal memakai SQLite (`database/database.sqlite`), sedangkan komposisi container Docker menyediakan layanan MySQL dan Evolution API.

## 3. Dokumentasi & Verifikasi

- Berkas dokumentasi aktif proyek meliputi `docs/PRD.md`, `DEV_LOG.md`, `docs/adr/adr-xxx-<slug>.md`, dan `docs/dev-standar.md`.
- Saat dependensi lokal terpasang, jalankan validasi sebelum penyerahan perubahan:

```bash
php artisan test
```

```bash
npm run format
```

```bash
npm run build
```
