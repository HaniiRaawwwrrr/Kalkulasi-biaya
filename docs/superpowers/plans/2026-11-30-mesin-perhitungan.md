# Mesin Perhitungan Biaya Paket — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Satu kelas PHP murni yang menghitung rincian biaya penawaran (modul, basic sistem, biaya awal, perpanjangan, diskon, DPP, PPN, total) sesuai usulan §5.

**Architecture:** Kode di `app/Pricing/` tanpa ketergantungan database atau HTTP, sehingga bisa dipakai controller, PDF, dan tes. Semua uang dalam rupiah `int`, semua persen dalam basis poin `int` (1% = 100) supaya tidak ada pembulatan float. Aturan perpanjangan dan tarif PPN masuk sebagai parameter, bukan konstanta, karena belum final (MASTER_PLAN pertanyaan 1–4).

**Tech Stack:** PHP 8.4, Laravel 13, Pest 5.

**Spec:** [docs/usulan-aplikasi.md](../../usulan-aplikasi.md) §5; asumsi sementara di [docs/MASTER_PLAN.md](../../MASTER_PLAN.md) "Pertanyaan terbuka".

## Global Constraints

- Uang: rupiah, `int`, tidak boleh negatif.
- Persen: basis poin `int`; diskon 0–10000, PPN 0–10000, perpanjangan persen ≥ 0.
- Biaya awal = biaya modul + basic sistem.
- Diskon = persen × (biaya awal + perpanjangan).
- DPP = biaya awal + perpanjangan − diskon.
- PPN = DPP × tarif, hanya jika PPN dipilih; jika tidak, PPN = 0.
- Total = DPP + PPN.
- Pembulatan: ke rupiah terdekat, 0,5 ke atas, di setiap komponen (perpanjangan, diskon, PPN) — asumsi sementara.
- Tidak ada `float` di jalur perhitungan.

## Review Focus

1. Pembulatan pecahan rupiah (diskon 12,5%, PPN dari DPP ganjil) → dibulatkan terdekat, total konsisten = DPP + PPN.
2. Penawaran tanpa modul (hanya basic sistem) → tetap terhitung, bukan error.
3. Diskon 100% → DPP 0, PPN 0, total 0.
4. Bulan perpanjangan 0 → perpanjangan 0.
5. Input tidak valid (harga negatif, bulan negatif, diskon > 100%) → `InvalidArgumentException`, bukan hasil diam-diam salah.

---

### Task 1: QuoteCalculator

**Files:**
- Create: `app/Pricing/ExtensionMode.php`
- Create: `app/Pricing/ExtensionRule.php`
- Create: `app/Pricing/QuoteInput.php`
- Create: `app/Pricing/QuoteBreakdown.php`
- Create: `app/Pricing/QuoteCalculator.php`
- Test: `tests/Unit/Pricing/QuoteCalculatorTest.php`

**Interfaces:**
- Consumes: —
- Produces (dipakai tahap 5–9):
  - `enum ExtensionMode: string { case PercentOfInitial = 'percent_of_initial'; case FlatPerModule = 'flat_per_module'; }`
  - `final readonly class ExtensionRule { __construct(public ExtensionMode $mode, public int $value) }` — `value` = basis poin per bulan untuk `PercentOfInitial`, rupiah per modul per bulan untuk `FlatPerModule`. Static helper `percentOfInitial(int $bps): self`, `flatPerModule(int $rupiah): self`.
  - `final readonly class QuoteInput { __construct(public array $itemPrices /* list<int> */, public int $basicSystem, public int $months, public ExtensionRule $extensionRule, public int $discountBps, public bool $includePpn, public int $ppnBps) }` — validasi di konstruktor, lempar `InvalidArgumentException`.
  - `final readonly class QuoteBreakdown { public int $modules, $basicSystem, $initial, $extension, $discount, $dpp, $ppn, $total; }` plus `toArray(): array<string,int>`.
  - `final class QuoteCalculator { public function calculate(QuoteInput $input): QuoteBreakdown }`

- [ ] **Step 1: Tulis tes yang gagal** di `tests/Unit/Pricing/QuoteCalculatorTest.php` (Pest). Helper `input(array $overrides = [])` dengan default: `itemPrices [1_500_000, 1_500_000]`, `basicSystem 2_000_000`, `months 12`, `percentOfInitial(200)`, `discountBps 0`, `includePpn true`, `ppnBps 1100`.

| Nama tes | Input (selain default) | Harapan `toArray()` |
| --- | --- | --- |
| `contoh usulan bagian 5` | — | modules 3_000_000, basicSystem 2_000_000, initial 5_000_000, extension 1_200_000, discount 0, dpp 6_200_000, ppn 682_000, total 6_882_000 |
| `tanpa PPN` | includePpn false | ppn 0, total 6_200_000 |
| `harga custom dan diskon 10 persen` | itemPrices [1_500_000, 2_500_000], months 6, discountBps 1000 | modules 4_000_000, initial 6_000_000, extension 720_000, discount 672_000, dpp 6_048_000, ppn 665_280, total 6_713_280 |
| `perpanjangan tarif tetap per modul` | itemPrices 3 × 1_500_000, `flatPerModule(50_000)` | extension 1_800_000, initial 6_500_000, dpp 8_300_000, ppn 913_000, total 9_213_000 |
| `pembulatan rupiah terdekat` | itemPrices [1_333_333], months 0, discountBps 1250 | initial 3_333_333, extension 0, discount 416_667, dpp 2_916_666, ppn 320_833, total 3_237_499 |
| `tanpa modul hanya basic sistem` | itemPrices [], months 0 | modules 0, initial 2_000_000, total 2_220_000 |
| `diskon 100 persen` | discountBps 10000 | discount 6_200_000, dpp 0, ppn 0, total 0 |
| `input tidak valid ditolak` (dataset) | harga −1; months −1; discountBps 10001; ppnBps −1; basicSystem −1 | `InvalidArgumentException` |

- [ ] **Step 2: Jalankan, pastikan gagal**
  Run: `php artisan test --filter=QuoteCalculator`
  Expected: FAIL, class `App\Pricing\QuoteCalculator` not found.

- [ ] **Step 3: Implementasi** kelas-kelas di Interfaces. Pembagian dengan pembulatan terdekat untuk bilangan non-negatif:

```php
private static function divRound(int $numerator, int $denominator): int
{
    return intdiv(2 * $numerator + $denominator, 2 * $denominator);
}
```

  Perpanjangan `PercentOfInitial` = `divRound(initial * bps * months, 10000)`; `FlatPerModule` = `value * count(itemPrices) * months`. Diskon = `divRound((initial + extension) * discountBps, 10000)`. PPN = `divRound(dpp * ppnBps, 10000)`.

- [ ] **Step 4: Jalankan, pastikan lulus**
  Run: `php artisan test --filter=QuoteCalculator`
  Expected: PASS, 12 tes (7 tes bernama + 5 kasus dataset input tidak valid).

- [ ] **Step 5: Jalankan seluruh tes dan Pint**
  Run: `php artisan test && vendor/bin/pint --test app/Pricing tests/Unit/Pricing`
  Expected: semua PASS, Pint tanpa pelanggaran.

- [ ] **Step 6: Dokumentasi & commit** (Aturan 1 & 3 AGENTS.md): entri WORKLOG, tahap 4 di MASTER_PLAN jadi ✅, lalu commit.

```bash
git add app/Pricing tests/Unit/Pricing docs/
git commit -m "feat: mesin perhitungan biaya paket dengan tes kasus usulan"
```
