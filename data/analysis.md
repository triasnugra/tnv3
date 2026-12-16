# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-16T03:07:38.480Z. Baris 12, menunggu 3.

## Putusan: BELUM SAH
- Kemajuan 4/150 trade terisi, 2/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 9 | 4 | 2 | 2 | 0 | 50.0% | 0.48 | n/a | 1.93 | 2.05 |
| Live | 9 | 4 | 2 | 2 | 0 | 50.0% | 0.48 | n/a | 1.93 | 2.05 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 9 | 4 | 2 | 2 | 0 | 50.0% | 0.48 | n/a | 1.93 | 2.05 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 7 | 0.56 | 1.55 | -0.59 | 1.16 (0.419 s/d 3) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=4): butuh >= 60 trade TP/SL terisi (ada 4)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
