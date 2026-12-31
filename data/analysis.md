# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-31T15:40:51.126Z. Baris 21, menunggu 1.

## Putusan: BELUM SAH
- Kemajuan 11/150 trade terisi, 4/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 20 | 12 | 2 | 6 | 4 | 25.0% | -0.17 | -0.968 s/d 0.823 | 0.72 | 5.95 |
| Live | 19 | 11 | 2 | 5 | 4 | 28.6% | -0.09 | -0.935 s/d 1.163 | 0.84 | 5.69 |
| Shadow | 1 | 1 | 0 | 1 | 0 | 0.0% | -1.02 | n/a | 0.00 | 1.02 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 19 | 11 | 2 | 5 | 4 | 28.6% | -0.09 | -0.935 s/d 1.163 | 0.84 | 5.69 |
| SHORT/shadow | 1 | 1 | 0 | 1 | 0 | 0.0% | -1.02 | n/a | 0.00 | 1.02 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 19 | -0.05 | 0.20 | -0.02 | -0.03 (-0.789 s/d 1.102) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=8): butuh >= 60 trade TP/SL terisi (ada 8)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
| 2026-12-14 | SHORT | 3 | -0.87 | -2.62 |
| 2026-12-21 | SHORT | 4 | -0.06 | -0.25 |
| 2026-12-28 | SHORT | 1 | -1.02 | -1.02 |
