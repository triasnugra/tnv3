# Laporan forward test mesin 915e23ff72ebfcb6

Dibuat 2026-12-07T01:28:32.424Z. Baris 7, menunggu 0.

## Putusan: BELUM SAH
- Kemajuan 2/150 trade terisi, 1/20 minggu. Angka sebelum syarat terpenuhi hanya kemajuan, bukan bukti.

## Ringkasan

| Set | Selesai | Terisi | TP | SL | Kedaluwarsa | Win% | E bersih (R) | CI 95% | PF | MaxDD (R) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Semua | 7 | 2 | 2 | 0 | 0 | 100.0% | 1.98 | n/a | inf | 0.00 |
| Live | 7 | 2 | 2 | 0 | 0 | 100.0% | 1.98 | n/a | inf | 0.00 |
| Shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/live | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| LONG/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |
| SHORT/live | 7 | 2 | 2 | 0 | 0 | 100.0% | 1.98 | n/a | inf | 0.00 |
| SHORT/shadow | 0 | 0 | 0 | 0 | 0 | n/a | n/a | n/a | n/a | 0.00 |

## Baseline (R bersih per sinyal)

| Arah | n | Mesin | MARKET | MIRROR | Mesin - MIRROR (CI) |
| --- | --- | --- | --- | --- | --- |
| LONG | 0 | n/a | n/a | n/a | n/a  |
| SHORT | 5 | 0.79 | 1.98 | -1.02 | 1.81 (1.021 s/d 3) |

## Saringan fitur (penemuan 60% awal, validasi 40% terbaru)

- **LONG** (n=0): butuh >= 60 trade TP/SL terisi (ada 0)
- **SHORT** (n=2): butuh >= 60 trade TP/SL terisi (ada 2)

## Per minggu

| Minggu | Arah | n | E (R) | Total (R) |
| --- | --- | --- | --- | --- |
| 2026-11-23 | SHORT | 2 | 1.98 | 3.96 |
