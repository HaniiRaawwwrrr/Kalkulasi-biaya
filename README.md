# Kalkulasi Biaya Paket

Aplikasi web internal PT Webekspres Teknologi Indonesia untuk menghitung biaya
paket custom (modul, basic sistem, perpanjangan, diskon, PPN) dan menyimpan
riwayat penawaran.

- Kebutuhan produk: [docs/usulan-aplikasi.md](docs/usulan-aplikasi.md)
- Tahapan & progres: [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md)
- Log pekerjaan: [docs/WORKLOG.md](docs/WORKLOG.md)
- Aturan untuk agen AI: [AGENTS.md](AGENTS.md)

## Teknologi terpasang

| Bagian | Versi |
| --- | --- |
| PHP | 8.4 |
| Laravel | 13.44 |
| Login & peran | Laravel Breeze 2.4 (stack Blade) |
| Tampilan | Blade, Tailwind CSS 3, Alpine.js 3, Vite 8 |
| Cetak PDF | barryvdh/laravel-dompdf 3.1 |
| Tes | Pest 5 |
| Database dev | MariaDB 11.4 (Docker, port 3307) |
| Node.js | 24 |

## Menjalankan di lokal

Prasyarat: PHP 8.4, Composer, Node.js, Docker.

```bash
composer install
npm install
cp .env.example .env          # isi DB_PASSWORD dengan nilai acak
php artisan key:generate
docker compose up -d --wait   # MariaDB di 127.0.0.1:3307
php artisan migrate
composer run dev              # server + Vite
```

Tes (memakai SQLite in-memory, tidak butuh Docker):

```bash
php artisan test
```
