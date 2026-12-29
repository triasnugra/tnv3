# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-29T02:35:23.094Z. Baris 19, menunggu 3.

## Putusan: BELUM SAH
- Kemajuan 8/150 trade terisi, 4/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 16 | 8 | 2 | 5 | 1 | 28.6% | -0.22 | -1.021 s/d 1.228 | 0.70 | 5.69 |
| Live | 16 | 8 | 2 | 5 | 1 | 28.6% | -0.22 | -1.021 s/d 1.228 | 0.70 | 5.69 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 16 | 8 | 2 | 5 | 1 | 28.6% | -0.22 | -1.021 s/d 1.228 | 0.70 | 5.69 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 16 | -0.11 | 0.32 | -0.03 | -0.07 (-1.237 s/d 1.163) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=7): butuh >= 60 trade TP/SL terisi (ada 7)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
| 2026-12-14 | SHORT | 3 | -0.87 | -2.62 |
| 2026-12-21 | SHORT | 1 | -1.01 | -1.01 |
