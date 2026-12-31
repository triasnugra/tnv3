# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-31T00:38:13.325Z. Baris 21, menunggu 2.

## Putusan: BELUM SAH
- Kemajuan 10/150 trade terisi, 4/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 19 | 11 | 2 | 6 | 3 | 25.0% | -0.14 | -0.968 s/d 0.915 | 0.78 | 5.69 |
| Live | 18 | 10 | 2 | 5 | 3 | 28.6% | -0.05 | -0.935 s/d 1.228 | 0.92 | 5.69 |
| Shadow | 1 | 1 | 0 | 1 | 0 | 0.0% | -1.02 | n/a | 0.00 | 1.02 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 18 | 10 | 2 | 5 | 3 | 28.6% | -0.05 | -0.935 s/d 1.228 | 0.92 | 5.69 |
| SHORT/shadow | 1 | 1 | 0 | 1 | 0 | 0.0% | -1.02 | n/a | 0.00 | 1.02 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 18 | -0.03 | 0.24 | -0.04 | 0.01 (-0.782 s/d 1.163) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=8): butuh >= 60 trade TP/SL terisi (ada 8)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
| 2026-12-14 | SHORT | 3 | -0.87 | -2.62 |
| 2026-12-21 | SHORT | 3 | 0.08 | 0.24 |
| 2026-12-28 | SHORT | 1 | -1.02 | -1.02 |
