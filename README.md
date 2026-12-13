# KuliahTodo

Aplikasi to-do list untuk terminal yang membantu mahasiswa mencatat tugas kuliah beserta tenggatnya (tanggal dan jam), lalu menampilkan mana yang paling mendesak.

## Members
- Gede Nararya Vatsa (NRP: 5025251236)
- Gede Panji Dana Putra Ricedes (NRP: 5025251247)

## How to Run
Butuh Python 3.10 atau lebih baru. Tidak perlu install library tambahan.

```
python src/todo.py
```

Jika `python` tidak dikenali, coba `python3 src/todo.py`.

## Commands

| Command | Fungsi |
|---------|--------|
| `add <mata_kuliah> <YYYY-MM-DD> <HH:MM> <judul>` | Tambah tugas baru |
| `list` | Tampilkan semua tugas, urut dari tenggat terdekat |
| `done <judul>` | Tandai tugas selesai |
| `delete <judul>` | Hapus tugas |
| `upcoming` | Tampilkan tugas belum selesai dengan tenggat dalam 7 hari ke depan |
| `exit` | Tutup app |

Catatan:
- Nama mata kuliah ditulis satu kata, misalnya `PBO`.
- Judul boleh berisi spasi dan tidak boleh sama dengan tugas lain. Huruf besar/kecil dibedakan, jadi `tugas1` dan `Tugas1` dianggap berbeda.
- Tugas disimpan otomatis ke `src/tasks.json` dan dimuat kembali saat app dibuka.

## Example
Tanggal tenggat pada contoh ini perlu diganti dengan tanggal yang dekat dari hari ini agar `upcoming` menampilkan tugas.

```
> add PBO 2026-12-15 23:59 Tugas 1
Tugas ditambahkan: Tugas 1 (PBO, 2026-12-15 23:59)
> add Fisika 2026-12-20 08:00 Laporan Praktikum
Tugas ditambahkan: Laporan Praktikum (Fisika, 2026-12-20 08:00)
> list
1. Tugas 1 | PBO | 2026-12-15 23:59 | belum
2. Laporan Praktikum | Fisika | 2026-12-20 08:00 | belum
> done Tugas 1
Tugas 'Tugas 1' selesai
> delete Laporan Praktikum
Tugas 'Laporan Praktikum' dihapus
> exit
Bye!
```