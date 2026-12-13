# Testing: KuliahTodo

## Environment
- Python 3.15.2, Windows
- Tanggal pengujian: 13/12/2026
- Setiap test dimulai dari `tasks.json` kosong, kecuali ada catatan "(setelah Tx)"

## Run 1

| ID | Req | Input | Expected | Actual | Result |
|----|-----|-------|----------|--------|--------|
| T1 | R1 | `add PBO 2026-12-15 23:59 Tugas 1` | `Tugas ditambahkan: Tugas 1 (PBO, 2026-12-15 23:59)` | `Tugas ditambahkan: Tugas 1 (PBO, 2026-12-15 23:59)` | Pass |
| T2 | R1 | `add` | `Format salah. Gunakan: add <mata_kuliah> <YYYY-MM-DD> <HH:MM> <judul>` | `Format salah. Gunakan: add <mata_kuliah> <YYYY-MM-DD> <HH:MM> <judul>` | Pass |
| T3 | R1 | `add PBO 2026-02-30 10:00 Tugas A` | `Format tanggal harus YYYY-MM-DD` | `Format tanggal harus YYYY-MM-DD` | Pass |
| T4 | R1 | `add PBO 2026-2-3 10:00 Tugas A` | `Format tanggal harus YYYY-MM-DD` | `Format tanggal harus YYYY-MM-DD` | Pass |
| T5 | R1 | `add PBO 2026-12-15 25:70 Tugas A` | `Format jam harus HH:MM (00:00 - 23:59)` | `Format jam harus HH:MM (00:00 - 23:59)` | Pass |
| T6 | R1 | (setelah T1) `add PBO 2026-12-16 10:00 Tugas 1` | `Tugas dengan judul 'Tugas 1' sudah ada` | `Tugas dengan judul 'Tugas 1' sudah ada` | Pass |
| T7 | R1 | (setelah T1) `add PBO 2026-12-16 10:00 tugas 1` | `Tugas ditambahkan: tugas 1 (PBO, 2026-12-16 10:00)` | `Tugas ditambahkan: tugas 1 (PBO, 2026-12-16 10:00)` | Pass |
| T8 | R2 | `list` (belum ada tugas) | `Belum ada tugas` | `Belum ada tugas` | Pass |
| T9 | R2 | `add PBO 2026-12-20 10:00 Tugas C`, `add PBO 2026-12-18 08:00 Tugas B`, `add PBO 2026-12-18 07:00 Tugas A`, lalu `list` | Urutan: 1 Tugas A, 2 Tugas B, 3 Tugas C | `1. Tugas A \| PBO \| 2026-12-18 07:00 \| belum`<br>`2. Tugas B \| PBO \| 2026-12-18 08:00 \| belum`<br>`3. Tugas C \| PBO \| 2026-12-20 10:00 \| belum` | Pass |
| T10 | R2 | `add PBO 2027-01-05 10:00 Tugas Tahun Depan`, `add PBO 2026-12-20 10:00 Tugas Tahun Ini`, lalu `list` | Tugas Tahun Ini tampil sebelum Tugas Tahun Depan | `4. Tugas Tahun Ini \| PBO \| 2026-12-20 10:00 \| belum`<br>`5. Tugas Tahun Depan \| PBO \| 2027-01-05 10:00 \| belum` | Pass |
| T11 | R2 | (setelah T9) `done Tugas A`, lalu `list` | Tugas A berstatus selesai, tugas lain belum | `Tugas 'Tugas A' selesai` | Pass |
| T12 | R3 | `add PBO 2026-12-15 23:59 Tugas 1`, lalu `done Tugas 1` | `Tugas 'Tugas 1' selesai` | `Tugas 'Tugas 1' selesai` | Pass |
| T13 | R3 | `done Tugas Tidak Ada` | `Tugas tidak ditemukan` | `Tugas tidak ditemukan` | Pass |
| T14 | R3 | `add PBO 2026-12-15 23:59 Tugas 1`, lalu `done tugas 1` | `Tugas tidak ditemukan` | `Tugas tidak ditemukan` | Pass |
| T15 | R3 | `done` (tanpa judul) | `Judul tidak boleh kosong` | `Judul tidak boleh kosong` | Pass |

## Run 2 (setelah perbaikan)

| ID | Actual | Result |
|----|--------|--------|
| | | |

## Summary
.. test cases. Run 1: .. pass, .. fail.
Run 2: ... . Bug yang ditemukan: ... .