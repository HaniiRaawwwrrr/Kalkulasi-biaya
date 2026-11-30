# Master Plan — Kalkulasi Biaya Paket

Sumber kebenaran untuk tahapan dan progres. Wajib diperbarui setiap kali status
tahap berubah (lihat Aturan 2 di [AGENTS.md](../AGENTS.md)).
Kebutuhan produk: [usulan-aplikasi.md](usulan-aplikasi.md).

Status: ✅ selesai · 🔄 berjalan · ⏳ belum

## Tahapan

| No | Tahap | Status | Tahap di usulan §9 | Catatan |
| -- | ----- | ------ | ------------------ | ------- |
| 1 | Fondasi aturan agen & dokumentasi | ✅ | — | AGENTS.md, CLAUDE.md, MASTER_PLAN, WORKLOG |
| 2 | Pemahaman usulan, master plan, instal teknologi | ✅ | — | Laravel 13, Breeze (Blade+Pest), DomPDF, MariaDB via Docker |
| 3 | Konfirmasi aturan harga dengan perusahaan | ⏳ | 1 | Jawab [pertanyaan terbuka](#pertanyaan-terbuka) |
| 4 | Mesin perhitungan + tes kasus contoh | ⏳ | 3 | Plan: [mesin perhitungan](superpowers/plans/2026-11-30-mesin-perhitungan.md). Bisa dimulai sebelum tahap 3 karena aturan dibuat bisa diatur |
| 5 | Database & master data (modul, klien, pengaturan) | ⏳ | 3 | Migrasi 6 tabel di usulan §6.3, halaman master modul & pengaturan |
| 6 | Login & peran (staf sales, admin, manajer) | ⏳ | 4 | Login pakai username, otorisasi per peran |
| 7 | Kalkulator & riwayat penawaran | ⏳ | 4 | Buat, simpan (harga saat itu), buka, cari, hapus |
| 8 | Cetak PDF & salin teks | ⏳ | 4 | DomPDF |
| 9 | Dashboard, laporan, persetujuan diskon manajer | ⏳ | 4 | Aturan persetujuan menunggu tahap 3 |
| 10 | Uji hasil hitung vs spreadsheet + uji fungsi | ⏳ | 2, 5 | 3–5 penawaran lama dari perusahaan jadi tes otomatis |
| 11 | Deploy ke hosting, pelatihan, serah terima | ⏳ | 6 | Butuh info hosting & versi PHP kantor |

Tiap tahap 4–9 mendapat plan implementasi sendiri di `docs/superpowers/plans/`
sebelum dikerjakan.

## Kriteria PASS

Semua tahap 1–11 ✅, dan:

1. Hasil hitung aplikasi sama dengan spreadsheet pada seluruh kasus uji dari perusahaan.
2. Semua fitur di ruang lingkup usulan §4 berfungsi sesuai hak akses peran §6.1.
3. Seluruh tes otomatis (`php artisan test`) lulus.
4. Aplikasi berjalan di hosting perusahaan dengan cadangan database harian.
5. Waktu menyusun satu penawaran lebih singkat dibanding cara manual.

## Progres

2 dari 11 tahap selesai → **18%**.

## Pertanyaan terbuka

Harus dijawab perusahaan (tahap 3). Sampai dijawab, aplikasi memakai asumsi di kolom kanan.

| No | Pertanyaan | Asumsi sementara |
| -- | ---------- | ---------------- |
| 1 | Aturan perpanjangan: persen dari biaya awal per bulan, atau tarif tetap per modul per bulan? Berapa nilainya? | Dua cara disediakan di pengaturan; default 2% dari biaya awal per bulan |
| 2 | Pembulatan: perpanjangan, diskon, dan PPN dibulatkan ke rupiah penuh? Ke atas, ke bawah, atau terdekat? | Dibulatkan ke rupiah terdekat (0,5 ke atas) di setiap komponen |
| 3 | Diskon: boleh desimal (misal 12,5%)? Di atas berapa persen butuh persetujuan manajer? | Desimal 2 angka diizinkan; batas persetujuan belum diterapkan |
| 4 | PPN 11% dihitung dari DPP penuh, atau memakai DPP nilai lain (11/12) sesuai aturan pajak terbaru? | DPP penuh × tarif di pengaturan (default 11%) |
| 5 | Hosting dan versi PHP di kantor? | Dikembangkan dengan PHP 8.4 dan MariaDB 11.4 |
| 6 | Contoh spreadsheet dan 3–5 penawaran lama untuk kasus uji | Belum ada; dipakai contoh di usulan §5 |

## Workstream

Belum ada workstream. Workstream baru didaftarkan di sini dan didokumentasikan di
`docs/workstreams/<nama>.md`.
