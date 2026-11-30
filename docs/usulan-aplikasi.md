# Spesifikasi: Aplikasi Kalkulasi Biaya Paket Custom

Sumber: dokumen usulan "Usulan Aplikasi Kalkulasi Biaya Paket Custom",
PT Webekspres Teknologi Indonesia (PDF dari user, 2026-11-30). File ini adalah
salinan isi usulan dalam Markdown dan menjadi **sumber kebenaran kebutuhan produk**.
Bagian bertanda `[isi]` masih kosong di dokumen aslinya.

## 1. Ringkasan

Aplikasi web internal untuk menghitung biaya paket custom secara otomatis.
Saat ini penghitungan dilakukan manual di spreadsheet. Aplikasi menghitung modul,
basic sistem, perpanjangan bulanan, diskon, dan PPN, menyimpan riwayat penawaran,
dan menghasilkan rincian biaya yang siap diberikan kepada klien.

## 2. Masalah saat ini

1. Setiap penawaran dihitung ulang manual di spreadsheet, sehingga lambat.
2. Staf harus mencari harga modul, menghitung perpanjangan per bulan, lalu menghitung PPN terpisah.
3. Risiko salah hitung karena rumus dan angka diubah manual.
4. Harga custom untuk modul tertentu sulit dicatat secara konsisten.
5. Riwayat penawaran tidak tersimpan rapi dan sulit dicari kembali.

Harga yang berlaku: **Rp1.500.000 per modul** ditambah **basic sistem Rp2.000.000**.
Sebagian modul kadang memiliki harga berbeda (custom).

## 3. Tujuan dan ukuran keberhasilan

- Mempercepat pembuatan penawaran menjadi beberapa klik.
- Mengurangi salah hitung dengan satu rumus untuk semua staf.
- Mencatat harga custom per item dengan jelas.
- Menyimpan riwayat penawaran yang bisa dicari dan dibuka kembali.
- Menjaga konsistensi harga dan aturan PPN di seluruh tim.

**Ukuran keberhasilan:** hasil hitung aplikasi sama dengan hasil spreadsheet pada
seluruh kasus uji, dan waktu penyusunan satu penawaran lebih singkat dibanding
manual. Waktu manual rata-rata saat ini: `[isi menit]`.

## 4. Ruang lingkup

**Termasuk:**

- Login dan peran pengguna.
- Master modul dan data klien.
- Penawaran berisi item modul: pilih dari master, tambah modul baru, ubah harga custom per item.
- Perhitungan otomatis: modul, basic sistem, perpanjangan bulanan, diskon, PPN, total.
- Simpan, buka, dan hapus riwayat penawaran.
- Cetak PDF dan salin teks penawaran.
- Pengaturan: harga standar modul, basic sistem, tarif PPN, aturan perpanjangan.

**Tidak termasuk:** pembayaran, invoice resmi, pembukuan keuangan.

## 5. Aturan perhitungan

| Komponen | Cara hitung |
| --- | --- |
| Biaya modul | Jumlah harga seluruh item modul (harga standar atau custom) |
| Basic sistem | Rp2.000.000 (dapat diubah di pengaturan) |
| Biaya awal | Biaya modul + basic sistem |
| Perpanjangan | Sesuai aturan perusahaan × jumlah bulan: `[isi aturan: persen per bulan atau tarif tetap per modul]` |
| Diskon | Persentase dari (biaya awal + perpanjangan) |
| DPP | Biaya awal + perpanjangan − diskon |
| PPN | DPP × 11% (opsional per penawaran) |
| Total | DPP + PPN |

**Contoh hitungan** (aturan perpanjangan contoh: 2% dari biaya awal per bulan, belum final):

| Komponen | Nilai |
| --- | --- |
| 2 modul standar (2 × Rp1.500.000) | Rp3.000.000 |
| Basic sistem | Rp2.000.000 |
| Biaya awal | Rp5.000.000 |
| Perpanjangan 12 bulan (2% × 12 × Rp5.000.000) | Rp1.200.000 |
| Diskon 0% | Rp0 |
| DPP | Rp6.200.000 |
| PPN 11% | Rp682.000 |
| Total | Rp6.882.000 |

## 6. Rancangan sistem

### 6.1 Peran pengguna

| Peran | Hak akses |
| --- | --- |
| Staf sales | Login, kelola data klien, buat penghitungan, simpan penawaran, cetak PDF, lihat riwayat |
| Admin | Kelola master modul, kelola pengguna, atur PPN dan aturan perpanjangan |
| Manajer | Setujui diskon dan lihat laporan |

### 6.2 Alur proses

Login → input data klien → tambah item modul → isi perpanjangan dan diskon →
hitung otomatis → pilih PPN ya/tidak → simpan penawaran → cetak PDF atau salin teks.

### 6.3 Rancangan data

| Tabel | Isi utama | Relasi |
| --- | --- | --- |
| users | id, nama, username, password, role | Satu pengguna membuat banyak penawaran |
| clients | id, nama klien, perusahaan, kontak | Satu klien memiliki banyak penawaran |
| modules | id, nama modul, harga standar, deskripsi | Satu modul dipakai di banyak item penawaran |
| quotations | id, klien, pengguna, nama proyek, basic sistem, bulan perpanjangan, diskon, PPN, total, tanggal | Satu penawaran memiliki banyak item |
| quotation_items | id, penawaran, modul, harga saat itu | Menyimpan harga saat penawaran dibuat, termasuk harga custom |
| settings | harga standar modul, basic sistem, tarif PPN, aturan perpanjangan | Pengaturan global |

Kolom "harga saat itu" membuat perubahan harga di master tidak mengubah penawaran lama.

### 6.4 Rancangan antarmuka

| Halaman | Isi |
| --- | --- |
| Login | Username, password, tombol masuk |
| Dashboard | Jumlah penawaran bulan ini, total nilai, klien aktif, modul terlaris, tombol buat penawaran baru |
| Kalkulator | Data klien dan proyek, daftar item modul (nama, harga, tanda Custom, hapus), tambah item (nama, harga custom opsional), perpanjangan, diskon, pilihan PPN, rincian biaya dengan total, tombol simpan, cetak PDF, salin teks |
| Master modul | Daftar modul, tambah, ubah, hapus |
| Riwayat | Pencarian klien, daftar penawaran, buka dan hapus |
| Pengaturan | Harga standar modul, basic sistem, PPN, cara hitung perpanjangan |

## 7. Teknologi

| Bagian | Pilihan |
| --- | --- |
| Bahasa dan framework | PHP + Laravel |
| Database | MySQL atau MariaDB |
| Login dan peran | Laravel Breeze |
| Tampilan | Blade, Tailwind CSS, Alpine.js |
| Cetak PDF | DomPDF |
| Pengujian rumus | PHPUnit atau Pest |
| Kode dan versi | Git dan GitHub |

Dapat disesuaikan dengan hosting kantor: `[isi hosting dan versi PHP di kantor]`.
Versi yang benar-benar terpasang dicatat di [README.md](../README.md).

## 8. Prototype

Prototype berbasis browser (data disimpan di browser, hanya untuk uji coba):
https://claude.ai/artifact/SmipsCAza1AvJzkmCwuhRR (pribadi sampai dibagikan pembuatnya).
Fitur: item modul standar/custom, tambah modul baru, perpanjangan dan PPN, master
modul, riwayat, pengaturan, cetak, salin teks.

## 9. Rencana pelaksanaan (dari usulan)

| Tahap | Kegiatan | Waktu |
| --- | --- | --- |
| 1 | Konfirmasi aturan harga, perpanjangan, diskon, dan PPN bersama perusahaan | `[isi]` |
| 2 | Uji prototype dengan 3 sampai 5 penawaran lama | `[isi]` |
| 3 | Perancangan final dan pembuatan database | `[isi]` |
| 4 | Pembuatan aplikasi dan login | `[isi]` |
| 5 | Pengujian hasil hitung vs spreadsheet dan uji fungsi | `[isi]` |
| 6 | Penyerahan, pelatihan singkat, dan masukan | `[isi]` |

Pemetaan ke tahapan pengerjaan ada di [MASTER_PLAN.md](MASTER_PLAN.md).

## 10. Yang dibutuhkan dari perusahaan

- Aturan resmi perpanjangan bulanan, diskon, dan PPN.
- Contoh penawaran dan spreadsheet yang dipakai sekarang.
- Daftar modul dan harga, termasuk contoh harga custom.
- Akses hosting atau server.
- Waktu dan staf untuk uji coba.

## 11. Risiko dan penanganan

| Risiko | Penanganan |
| --- | --- |
| Aturan perpanjangan atau diskon berbeda dari rancangan | Aturan dibuat sebagai pengaturan yang bisa diubah, dan dikonfirmasi sebelum tahap pembuatan |
| Hasil hitung berbeda dari spreadsheet | Uji dengan kasus nyata, rumus dipusatkan di satu tempat |
| Data hilang | Cadangan database harian |
| Harga berubah di masa depan | Harga saat penawaran disimpan, sehingga penawaran lama tidak berubah |

## 12. Persetujuan

Pengusul dan atasan/pihak perusahaan: `[isi]`.
