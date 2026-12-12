# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-12T00:46:59.705Z. Baris 10, menunggu 2.

## Putusan: BELUM SAH
- Kemajuan 3/150 trade terisi, 2/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 8 | 3 | 2 | 1 | 0 | 66.7% | 0.98 | n/a | 3.84 | 1.03 |
| Live | 8 | 3 | 2 | 1 | 0 | 66.7% | 0.98 | n/a | 3.84 | 1.03 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 8 | 3 | 2 | 1 | 0 | 66.7% | 0.98 | n/a | 3.84 | 1.03 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 7 | 0.56 | 1.55 | -0.59 | 1.16 (0.419 s/d 3) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=3): butuh >= 60 trade TP/SL terisi (ada 3)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
| 2026-12-07 | SHORT | 1 | -1.03 | -1.03 |
