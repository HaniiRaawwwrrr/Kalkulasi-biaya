# Worklog

Catatan setiap pekerjaan di workspace ini. Entri terbaru di paling atas.
Tujuannya agar agen AI mana pun punya konteks yang sama 1:1 (Aturan 1 di [AGENTS.md](../AGENTS.md)).

Format entri:

```markdown
## YYYY-MM-DD — <judul singkat>

- **Agen:** <nama agen/model>
- **Permintaan user:** <ringkasan>
- **Yang dikerjakan:** <daftar perubahan>
- **File:** <daftar file yang diubah/dibuat>
- **Keputusan/asumsi:** <jika ada>
- **Status git:** <branch, PR, merge, atau alasan tertunda>
- **Tahap master plan:** <tahap> — <selesai/belum>
```

---

## 2026-11-30 — Pemahaman usulan, master plan, dan instal teknologi

- **Agen:** Claude Code (Opus 5.5)
- **Permintaan user:** Pahami PDF "Usulan Aplikasi Kalkulasi Biaya Paket Custom",
  buat plan sesuai usulan, dan instal teknologi yang diperlukan.
- **Yang dikerjakan:**
  - Menyalin isi usulan ke `docs/usulan-aplikasi.md` sebagai spesifikasi produk.
  - Menyusun ulang `docs/MASTER_PLAN.md`: 11 tahap dipetakan ke rencana
    pelaksanaan usulan §9, kriteria PASS, dan 6 pertanyaan terbuka beserta
    asumsi sementara.
  - Menulis plan implementasi tahap 4 (mesin perhitungan) di
    `docs/superpowers/plans/2026-11-30-mesin-perhitungan.md`; angka tes dihitung
    dari contoh usulan §5 (total Rp6.882.000).
  - Memasang Laravel 13.44 (`composer create-project`), Breeze 2.4 stack Blade
    dengan Pest 5, dan barryvdh/laravel-dompdf 3.1. Tailwind 3, Alpine.js 3,
    Vite 8 ikut dari Breeze.
  - Menambah `compose.yaml` untuk MariaDB 11.4 di port 3307 (port 3306 dipakai
    MariaDB sistem yang butuh sudo). `.env.example` diubah ke `mariadb`,
    locale `id`. Migrasi bawaan berhasil di MariaDB.
  - Menulis `README.md` (versi terpasang dan cara menjalankan).
  - `AGENTS.md`: Aturan 0 ditambah langkah baca spesifikasi dan larangan
    menjalankan `boost:install`.
- **File:** seluruh kerangka Laravel (`app/`, `bootstrap/`, `config/`, `database/`,
  `public/`, `resources/`, `routes/`, `storage/`, `tests/`, `composer.*`,
  `package*.json`, dll.), `compose.yaml`, `README.md`, `AGENTS.md`,
  `docs/usulan-aplikasi.md`, `docs/MASTER_PLAN.md`,
  `docs/superpowers/plans/2026-11-30-mesin-perhitungan.md`, `docs/WORKLOG.md`
- **Keputusan/asumsi:**
  - `AGENTS.md`/`CLAUDE.md` bawaan skeleton Laravel 13 (instruksi memasang
    Laravel Boost) dibuang agar tidak menimpa aturan paten; Boost tidak ada di usulan.
  - `README.md` bawaan Laravel diganti README proyek.
  - Database dev lewat Docker agar tidak perlu sudo; tes memakai SQLite in-memory
    (bawaan `phpunit.xml`).
  - Uang disimpan sebagai rupiah `int` dan persen sebagai basis poin di plan
    mesin perhitungan, untuk menghindari salah pembulatan float.
- **Verifikasi:** `php artisan migrate` di MariaDB berhasil; `php artisan test`
  25 tes lulus (tes bawaan Breeze).
- **Status git:** branch `feat/fondasi-laravel` → PR → merge.
- **Tahap master plan:** Tahap 2 — selesai.

---

## 2026-11-30 — Sinkronisasi pertama ke GitHub

- **Agen:** Claude Code (Opus 5.5)
- **Permintaan user:** User sudah mengundang `MuBiinnz` sebagai collaborator;
  masukkan semua file ke repo.
- **Yang dikerjakan:**
  - Memastikan izin `MuBiinnz` sekarang `WRITE` dan repo masih kosong.
  - Push bootstrap `main` (commit `19fab65`, `6d6e2e0`) sesuai pengecualian
    bootstrap di AGENTS.md.
  - Memperbarui WORKLOG dan MASTER_PLAN lewat branch `docs/sinkronisasi-github`
    dan PR (alur penuh Aturan 3 untuk pertama kali).
- **File:** `docs/WORKLOG.md`, `docs/MASTER_PLAN.md`
- **Status git:** `main` ter-push; perubahan ini masuk lewat PR lalu di-merge.
- **Tahap master plan:** Tahap 1 — selesai.

---

## 2026-11-30 — Percobaan push ke repo GitHub

- **Agen:** Claude Code (Opus 5.5)
- **Permintaan user:** Masukkan semua kegiatan dan file yang sudah dibuat ke repo
  `https://github.com/HaniiRaawwwrrr/Kalkulasi-biaya`.
- **Yang dikerjakan:** Cek akses repo, lalu mencoba push `main`.
- **Hasil:** Repo sudah ada (publik, kosong), tetapi akun `MuBiinnz` hanya punya
  izin `READ`. Push ditolak dengan HTTP 403 dan tidak ada undangan collaborator
  yang tertunda untuk `MuBiinnz`.
- **File:** `docs/WORKLOG.md`
- **Status git:** Commit lokal di `main`, push tertunda sampai `MuBiinnz` diberi
  akses write atau `gh` login memakai akun `HaniiRaawwwrrr`.
- **Tahap master plan:** Tahap 1 — file selesai, sinkronisasi ke GitHub tertunda.

---

## 2026-11-30 — Fondasi aturan paten agen

- **Agen:** Claude Code (Opus 5.5)
- **Permintaan user:** Membuat aturan paten: (1) format laporan progres di setiap
  respons, (2) mekanisme git pull → commit → PR → cek konflik → merge otomatis →
  hapus branch → cek ulang → bersihkan residu, (3) agen wajib membaca aturan paten
  sebelum bekerja, (4) semua pekerjaan didokumentasikan ke `.md` dan masuk ke repo
  `HaniiRaawwwrrr/Kalkulasi-biaya`.
- **Yang dikerjakan:** Membuat aturan paten dan kerangka dokumentasi.
- **File:** `AGENTS.md`, `CLAUDE.md`, `docs/MASTER_PLAN.md`, `docs/WORKLOG.md`
- **Keputusan/asumsi:**
  - `AGENTS.md` dipakai sebagai file aturan lintas agen; `CLAUDE.md` mengimpornya
    agar Claude Code memuatnya otomatis di awal sesi.
  - Repo masih kosong, jadi commit pertama memakai pengecualian bootstrap
    (langsung ke `main`).
  - Master plan baru berisi tahap fondasi; tahapan proyek dan kriteria PASS
    menunggu penjelasan kebutuhan dari user.
- **Status git:** Commit lokal di `main`. Push tertunda: akun yang login (`MuBiinnz`)
  belum bisa mengakses repo `HaniiRaawwwrrr/Kalkulasi-biaya` (GitHub mengembalikan
  404: repo belum dibuat atau akun belum diundang sebagai collaborator).
- **Tahap master plan:** Tahap 1 — selesai.
