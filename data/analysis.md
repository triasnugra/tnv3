# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-18T06:41:47.253Z. Baris 14, menunggu 4.

## Putusan: BELUM SAH
- Kemajuan 5/150 trade terisi, 3/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 10 | 5 | 2 | 3 | 0 | 40.0% | 0.18 | -1.025 s/d 1.979 | 1.29 | 3.06 |
| Live | 10 | 5 | 2 | 3 | 0 | 40.0% | 0.18 | -1.025 s/d 1.979 | 1.29 | 3.06 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 10 | 5 | 2 | 3 | 0 | 40.0% | 0.18 | -1.025 s/d 1.979 | 1.29 | 3.06 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 7 | 0.56 | 1.55 | -0.59 | 1.16 (0.419 s/d 3) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=5): butuh >= 60 trade TP/SL terisi (ada 5)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 2 | -1.02 | -2.05 |
| 2026-12-14 | SHORT | 1 | -1.01 | -1.01 |
