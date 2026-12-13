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
| T16 | R4 | `add PBO 2026-12-15 23:59 Tugas 1`, `delete Tugas 1`, lalu `list` | `Tugas 'Tugas 1' dihapus`, lalu `Belum ada tugas` | `Tugas 'Tugas 1' dihapus`, lalu `Belum ada tugas` | Pass |
| T17 | R4 | `delete Tugas Tidak Ada` (daftar kosong) | `Tugas tidak ditemukan` | `Tugas tidak ditemukan` | Pass |
| T18 | R4 | `add PBO 2026-12-15 23:59 Tugas 1`, `delete tugas 1`, lalu `list` | `Tugas tidak ditemukan` (huruf besar/kecil dibedakan), Tugas 1 masih ada di `list` | `Tugas tidak ditemukan` dan masih ada di list| Pass |
| T19 | R4 | `delete` (tanpa judul) | `Judul tidak boleh kosong` | `Judul tidak boleh kosong` | Pass |
| T20 | R4 | `add PBO 2026-12-16 10:00 Tugas A`, `add PBO 2026-12-17 10:00 Tugas B`, `add PBO 2026-12-18 10:00 Tugas C`, `delete Tugas B` (tugas tengah), lalu `list` | `Tugas 'Tugas B' dihapus`, `list` hanya berisi Tugas A dan Tugas C | `Tugas 'Tugas B' dihapus`; `list` hanya menampilkan Tugas A dan Tugas C | Pass |
| T21 | R5 | `upcoming` (belum ada tugas) | `Tidak ada tugas dalam 7 hari ke depan` | `Tidak ada tugas dalam 7 hari ke depan` | Pass |
| T22 | R5 | `add PBO 2026-12-15 23:59 Tugas 1`, lalu `upcoming` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| belum` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| belum` | Pass |
| T23 | R5 | `add PBO 2026-12-10 10:00 Tugas Lewat`, lalu `upcoming` | `Tidak ada tugas dalam 7 hari ke depan` (tenggat sudah lewat) | `Tidak ada tugas dalam 7 hari ke depan` | Pass |
| T24 | R5 | `add PBO 2026-12-15 23:59 Tugas 1`, `upcoming`, `done Tugas 1`, lalu `upcoming` lagi | Pertama menampilkan Tugas 1, setelah `done` menampilkan `Tidak ada tugas dalam 7 hari ke depan` | Pertama menampilkan `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| belum`, setelah `done` menampilkan `Tidak ada tugas dalam 7 hari ke depan` | Pass |
| T25 | R5 | `add PBO 2026-12-20 <J-30> Batas Dalam`, lalu `upcoming` | Tampil di daftar (tepat di dalam batas 7 hari) | `Batas Dalam` tampil di daftar `upcoming` | Pass |
| T26 | R5 | `add PBO 2026-12-20 <J+30> Batas Luar`, lalu `upcoming` | `Tidak ada tugas dalam 7 hari ke depan` (tepat di luar batas 7 hari) | `Tidak ada tugas dalam 7 hari ke depan` (`Batas Luar` tidak tampil) | Pass |
| T27 | R6 | `add PBO 2026-12-15 23:59 Tugas 1`, `exit`, jalankan app lagi, lalu `list` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| belum` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| belum` | Pass |
| T28 | R6 | `add PBO 2026-12-15 23:59 Tugas 1`, `done Tugas 1`, `exit`, jalankan app lagi, lalu `list` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| selesai` | `1. Tugas 1 \| PBO \| 2026-12-15 23:59 \| selesai` | Pass |
| T29 | R6 | Isi `tasks.json` dengan `{{{`, jalankan app, lalu `list` | Peringatan file rusak, lalu `Belum ada tugas`; app tidak crash | `Peringatan: tasks.json rusak, memulai dengan daftar kosong`, lalu `Belum ada tugas`; app tidak crash | Pass |
| T30 | R6 | Isi `tasks.json` dengan `[1, 2]`, jalankan app, lalu `list` | Peringatan file rusak, lalu `Belum ada tugas`; app tidak crash | Tidak ada peringatan. Setelah `list`, app crash dengan Traceback `TypeError: 'int' object is not subscriptable` (di `get_due`), lalu kembali ke terminal | Fail |
| T31 | R6 | Isi `tasks.json` dengan `[{"title": "x"}]` (field kurang), jalankan app, lalu `list` | Peringatan file rusak, lalu `Belum ada tugas`; app tidak crash | Tidak ada peringatan. Setelah `list`, app crash dengan Traceback `KeyError: 'due'` (di `get_due`), lalu kembali ke terminal | Fail |
| T32 | R6 | Isi `tasks.json` dengan `[{"title":"x","course":"c","due":"abc","done":false}]`, jalankan app, lalu `list` | Peringatan file rusak, lalu `Belum ada tugas`; app tidak crash | Tidak ada peringatan. Setelah `list`, app crash dengan Traceback `ValueError: time data 'abc' does not match format '%Y-%m-%d %H:%M'` (di `get_due`), lalu kembali ke terminal | Fail |
| T33 | R6 | Isi `tasks.json` dengan byte yang bukan UTF-8 (lihat catatan di bawah), jalankan app, lalu `list` | Peringatan file rusak, lalu `Belum ada tugas`; app tidak crash | Daftar perintah tampil, lalu app crash dengan Traceback `UnicodeDecodeError: 'utf-8' codec can't decode byte 0xff in position 0: invalid start byte` (di `load_tasks`) sebelum prompt `>` muncul, lalu kembali ke terminal | Fail |
| T34 | R1, R6 | Isi `tasks.json` dengan `[1, 2]`, jalankan app, lalu `add PBO 2026-12-15 23:59 Tugas 1` | Peringatan file rusak, lalu `Tugas ditambahkan: Tugas 1 (PBO, 2026-12-15 23:59)`; app tidak crash | Tidak ada peringatan. Setelah `add`, app crash dengan Traceback `TypeError: 'int' object is not subscriptable` (di `add_task`), lalu kembali ke terminal | Fail |


## Run 2 (setelah perbaikan)

| ID | Actual | Result |
|----|--------|--------|
| | | |

## Summary
34 test case. Run 1: 29 pass, 5 fail.
Run 2: belum dijalankan.

Bug yang ditemukan (T30 sampai T34): `load_tasks()` hanya memeriksa bahwa isi `tasks.json` berupa list, sehingga isi yang bentuknya salah (elemen bukan tugas, field kurang, tenggat tidak valid) lolos tanpa peringatan dan menyebabkan crash saat dipakai oleh `list` atau `add`. Selain itu, file dengan byte bukan UTF-8 menyebabkan `UnicodeDecodeError` yang tidak tertangkap saat app dibuka.