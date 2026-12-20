# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-20T06:30:07.107Z. Baris 15, menunggu 1.

## Putusan: BELUM SAH
- Kemajuan 6/150 trade terisi, 3/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 14 | 6 | 2 | 4 | 0 | 33.3% | -0.02 | -1.025 s/d 1.979 | 0.97 | 4.07 |
| Live | 14 | 6 | 2 | 4 | 0 | 33.3% | -0.02 | -1.025 s/d 1.979 | 0.97 | 4.07 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 14 | 6 | 2 | 4 | 0 | 33.3% | -0.02 | -1.025 s/d 1.979 | 0.97 | 4.07 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 14 | -0.01 | 0.46 | -0.20 | 0.19 (-0.78 s/d 1.827) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=6): butuh >= 60 trade TP/SL terisi (ada 6)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
| 2026-12-14 | SHORT | 2 | -1.01 | -2.02 |
