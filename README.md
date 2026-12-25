# Modul 3 - Pemrograman Lanjutan: Operasi File Python

Repository ini berisi contoh program Python untuk mempelajari **operasi file** (file handling). Materinya dibuat sederhana agar mudah dipahami oleh pemula.

## Materi yang Dipelajari

- Membuat dan menulis file
- Membaca isi file
- Menambahkan teks ke file yang sudah ada
- Membaca file baris demi baris
- Mengubah nama file
- Menghapus file

## Struktur Project

| File | Fungsi |
|---|---|
| `TulisFile.py` | Menulis teks ke file |
| `BacaFile.py`, `BacaFile2.py`, `BacaFile3.py` | Membaca isi file |
| `BacaTulisFile.py` | Membuat, menulis, lalu membaca file |
| `AppendFile.py` | Menambahkan teks ke file |
| `LoopFile.py` | Membaca file baris demi baris |
| `Latihan.py` | Contoh membaca file dengan metode `.read()` dan perulangan |
| `RenameFile.py` | Mengubah nama file |
| `HapusFile.py` | Menghapus file |
| `Tugas.py` | Contoh gabungan menulis, membaca, mengganti nama, dan menghapus file |

## Persiapan

Pastikan Python sudah terpasang di komputer.

Untuk mengecek Python, buka Terminal atau Command Prompt lalu jalankan:

```bash
python --version
```

Jika perintah tersebut menampilkan versi Python, Python sudah siap digunakan.

## Cara Menjalankan

1. Unduh atau clone repository ini.
2. Buka folder project menggunakan Terminal, Command Prompt, atau VS Code.
3. Jalankan salah satu file Python, misalnya:

```bash
python TulisFile.py
```

Contoh file lain:

```bash
python BacaFile.py
python AppendFile.py
python RenameFile.py
python HapusFile.py
```

> Jalankan perintah dari folder project agar file contoh dapat ditemukan dengan benar.

## Alur Operasi File Sederhana

Contoh operasi dasar menggunakan Python:

```python
from pathlib import Path

file_path = Path("data.txt")

# Menulis file
with open(file_path, "w", encoding="utf-8") as file:
    file.write("Hello, world!")

# Membaca file
with open(file_path, "r", encoding="utf-8") as file:
    print(file.read())
```

Penjelasan singkat:

- `"w"`: membuat file baru atau menimpa isi file yang sudah ada.
- `"r"`: membuka file untuk dibaca.
- `"a"`: menambahkan data di bagian akhir file.
- `encoding="utf-8"`: memastikan teks dibaca dan ditulis dengan encoding yang umum digunakan.
- `with open(...)`: akan menutup file secara otomatis setelah proses selesai.

## Catatan

Beberapa contoh program dapat membuat, mengubah, mengganti nama, atau menghapus file. Periksa kode dan nama file terlebih dahulu sebelum dijalankan agar tidak menghapus data penting.

## Lisensi

Belum ada lisensi yang ditambahkan. Repository dapat digunakan sebagai bahan pembelajaran.
