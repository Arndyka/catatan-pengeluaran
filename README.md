# Website Catatan Pengeluaran

Project sederhana untuk mencatat pengeluaran harian.

## Fitur

- Pilih tanggal pengeluaran
- Pilih kategori tetap:
  - Makan
  - Transportasi
  - Belanja
  - Tagihan
  - Hiburan
- Input nominal
- Input keterangan
- Simpan data di localStorage browser
- Filter data berdasarkan tanggal dan kategori
- Download CSV
- Download Excel `.xlsx` dengan sheet berbeda untuk setiap tanggal

## Cara Menjalankan di VS Code

1. Extract file ZIP.
2. Buka folder `website_pengeluaran_vscode` di VS Code.
3. Klik kanan file `index.html`.
4. Pilih `Open with Live Server`.

Jika belum ada Live Server:

1. Buka menu Extensions di VS Code.
2. Cari `Live Server`.
3. Install extension dari Ritwick Dey.
4. Setelah itu klik kanan `index.html`.
5. Pilih `Open with Live Server`.

## Catatan Penting

CSV tidak bisa memiliki banyak sheet.  
Kalau ingin setiap tanggal dipisahkan menjadi sheet, gunakan tombol:

`Download Excel Sheet per Tanggal`

Data disimpan di localStorage browser. Jika cache/browser data dihapus, data bisa hilang. Backup data secara rutin dengan tombol CSV atau Excel.
