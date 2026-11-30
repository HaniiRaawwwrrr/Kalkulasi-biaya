# Aturan Paten Agen AI — Kalkulasi Biaya Paket

File ini adalah **aturan paten** (wajib, tidak boleh dilewati) untuk semua agen AI
(Claude, Codex, Cursor, Gemini, dll.) yang bekerja di workspace ini dan di semua
workstream baru di dalamnya.

- Repositori GitHub resmi: `HaniiRaawwwrrr/Kalkulasi-biaya`
  (`https://github.com/HaniiRaawwwrrr/Kalkulasi-biaya.git`)
- Branch utama: `main`

---

## Aturan 0 — Baca aturan paten terlebih dahulu

Setiap kali menerima perintah pertama dalam sebuah sesi, sebelum melakukan apa pun:

1. Baca file ini (`AGENTS.md`) sampai selesai.
2. Baca [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md) untuk mengetahui tahapan dan progres.
3. Baca [docs/WORKLOG.md](docs/WORKLOG.md) bagian paling atas untuk mengetahui pekerjaan terakhir.
4. Untuk pekerjaan fitur, baca juga kebutuhan produk di
   [docs/usulan-aplikasi.md](docs/usulan-aplikasi.md) dan plan tahap terkait di
   `docs/superpowers/plans/`.

Agen tidak boleh mulai mengubah file sebelum langkah-langkah ini selesai.

Catatan: jangan menjalankan `php artisan boost:install` atau alat lain yang menimpa
`AGENTS.md`/`CLAUDE.md`. Skeleton Laravel 13 membawa `AGENTS.md` bawaan yang
meminta pemasangan Laravel Boost; file itu sengaja dibuang (lihat WORKLOG 2026-11-30).

---

## Aturan 1 — Dokumentasi wajib 1:1 dengan memori AI

Semua yang dilakukan di workspace ini (termasuk workstream baru) **wajib
didokumentasikan ke file `.md`** di repositori, sehingga agen AI mana pun yang
membaca repo ini memiliki konteks yang sama 1:1.

- Memori internal agen (memori Claude, catatan Cursor, dll.) **bukan** sumber
  kebenaran. Apa pun yang disimpan di memori agen juga harus ada di file `.md` repo.
- Setiap pekerjaan dicatat di [docs/WORKLOG.md](docs/WORKLOG.md) (entri terbaru di atas)
  dengan format yang ada di file tersebut.
- Perubahan tahapan/progres dicatat di [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md).
- Keputusan, aturan bisnis, rumus kalkulasi, dan asumsi dicatat di file `.md`
  di folder `docs/` yang relevan (buat file baru bila belum ada, lalu tautkan
  dari WORKLOG).
- Workstream baru: buat `docs/workstreams/<nama-workstream>.md` berisi tujuan,
  ruang lingkup, keputusan, dan status, lalu daftarkan di MASTER_PLAN.
- Dokumentasi ikut di-commit dan masuk ke repo GitHub `HaniiRaawwwrrr/Kalkulasi-biaya`
  bersama pekerjaannya, dalam PR yang sama.

---

## Aturan 2 — Format wajib setiap respons AI

Setiap respons akhir agen kepada user **wajib** diakhiri dengan blok laporan
progres berikut (isi diambil dari [docs/MASTER_PLAN.md](docs/MASTER_PLAN.md)):

```markdown
### Laporan Progres

1. **Daftar tahapan master plan:**
   - Tahap 1 — <nama> [✅ selesai | 🔄 berjalan | ⏳ belum]
   - Tahap 2 — <nama> [...]
   - ...
2. **Tahapan yang sudah selesai:** <daftar tahap yang statusnya ✅>
3. **Tahapan sebelumnya (yang terakhir dikerjakan sebelum respons ini):** <tahap + ringkasan singkat>
4. **Tahapan aktual:** <tahap yang dikerjakan di respons ini> — **Status di respons ini:** <Selesai / Belum selesai, alasan>
5. **Tahapan selanjutnya:** <tahap berikutnya> — **Yang harus dilakukan:** <langkah konkret untuk user dan/atau AI>
6. **Progres menuju PASS:** <N>% (<tahap selesai>/<total tahap>, dibulatkan)
```

Ketentuan:

- Persentase dihitung dari jumlah tahap berstatus ✅ dibagi total tahap di
  MASTER_PLAN, kecuali MASTER_PLAN menetapkan bobot per tahap.
- **PASS** = semua tahap di MASTER_PLAN berstatus ✅ dan kriteria PASS di
  MASTER_PLAN terpenuhi.
- Jika tahap aktual belum selesai, tulis jujur apa yang tersisa. Jangan menandai
  ✅ tanpa verifikasi.
- MASTER_PLAN harus diperbarui di respons yang sama sebelum laporan ditulis.

---

## Aturan 3 — Mekanisme git & GitHub (wajib setiap prompt)

Akun yang dipakai adalah akun GitHub yang sedang login di `gh` (`gh api user --jq .login`).
User memberikan izin khusus kepada agen untuk melakukan merge PR secara otomatis
atas nama akun tersebut.

### 3.1 Awal setiap prompt — sinkronisasi 1:1

```bash
git checkout main
git fetch origin --prune
git pull --ff-only origin main
git status            # harus bersih; jika ada perubahan lokal, laporkan dulu ke user
```

Tujuan: data lokal dan GitHub identik sebelum bekerja, sehingga tidak ada konflik.
Jika `pull --ff-only` gagal (riwayat bercabang), berhenti dan laporkan ke user.

### 3.2 Kerjakan instruksi utama di branch kerja

```bash
git checkout -b <tipe>/<deskripsi-singkat>   # contoh: feat/rumus-biaya-paket, docs/aturan-agen
```

Kerjakan instruksi user. Perbarui WORKLOG dan MASTER_PLAN (Aturan 1 & 2).

### 3.3 Commit otomatis dengan pesan detail

Setelah instruksi selesai, commit otomatis. Pesan commit menjelaskan **hanya yang
berubah**, spesifik per file/fitur:

```text
<tipe>: <ringkasan perubahan, maks ~72 karakter>

- <file/area>: <apa yang berubah dan kenapa>
- <file/area>: <apa yang berubah dan kenapa>
```

Tipe: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`.
Jangan commit file rahasia (`.env`, kredensial, token).

### 3.4 Buat Pull Request

Hanya setelah semua instruksi selesai dan tidak ada yang sedang ditunggu
(tidak menunggu jawaban user, proses, atau tes):

```bash
git push -u origin <branch>
gh pr create --base main --head <branch> --title "<judul>" --body "<ringkasan + daftar perubahan>"
```

### 3.5 Cek konflik

```bash
gh pr view <branch> --json mergeable,mergeStateStatus
```

- `mergeable: MERGEABLE` → lanjut ke 3.6.
- `CONFLICTING` → rebase branch ke `origin/main`, selesaikan konflik, push ulang,
  cek lagi. Jika konflik menyentuh keputusan user, berhenti dan tanyakan.
- `UNKNOWN` → tunggu beberapa detik lalu cek ulang.

### 3.6 Merge otomatis

```bash
gh pr merge <branch> --merge --delete-branch
```

### 3.7 Pastikan merge bersih

```bash
gh pr view <branch> --json state,mergedAt,mergeCommit   # state harus MERGED
```

Jika belum `MERGED`, cari penyebab (check gagal, review wajib, konflik) dan laporkan.

### 3.8 Hapus branch kerja (lokal & remote)

```bash
git checkout main
git pull --ff-only origin main
git branch -d <branch>
git push origin --delete <branch> 2>/dev/null || true   # jika belum terhapus oleh --delete-branch
git fetch origin --prune
```

### 3.9 Cek ulang, tidak ada yang tertinggal

```bash
git status                       # bersih
git log origin/main..main        # kosong (tidak ada commit yang belum ter-push)
git log main..origin/main        # kosong
git branch -a                    # hanya main / origin/main (dan branch lain yang memang aktif)
gh pr list --state open --author @me
```

### 3.10 Bersihkan residu

- Hapus file sementara/residu yang dibuat selama proses (file scratch, log,
  patch, `*.orig`, `*.rej`, `*.bak`).
- Pastikan tidak ada stash yang tertinggal dari proses ini (`git stash list`).
- `git remote prune origin` bila masih ada referensi branch usang.
- Jangan menghapus file milik user yang tidak dibuat oleh agen.

### Pengecualian bootstrap

Jika `main` belum ada di GitHub (repo kosong), commit pertama boleh langsung
di-push ke `main` agar PR punya base branch. Setelah itu seluruh perubahan wajib
melalui alur PR di atas.

### Jika akses ditolak

Jika akun yang login tidak punya akses push/merge ke `HaniiRaawwwrrr/Kalkulasi-biaya`,
tetap commit lokal, catat di WORKLOG, dan laporkan ke user bahwa push/PR tertunda.
