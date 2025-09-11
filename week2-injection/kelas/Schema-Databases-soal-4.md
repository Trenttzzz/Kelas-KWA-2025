# Schema Databases
- Kelas: KWA
- Tanggal: 04/09/2025
- Nama Mahasiswa: Azza Farichi Tjahjono
- NRP: 5027231071

## Langkah-langkah

1. Pertama, saya mencurigai bahwa celah kerentanan yang dimaksud ada pada query di sisi server, khususnya pada fitur search dari aplikasi web. Biasanya, endpoint pencarian rawan disisipkan payload SQL Injection.

2. Saya kemudian mencoba mengamati endpoint yang digunakan oleh fitur pencarian. Dengan memeriksa parameter yang dikirimkan, terlihat adanya kemungkinan query yang tidak difilter dengan baik.

3. Setelah konfirmasi kerentanan, saya melanjutkan dengan payload yang dirancang untuk mendapatkan informasi struktur database, contohnya menggunakan perintah `UNION SELECT`. Menggunakan payload ini `test')) UNION SELECT 1, 2, 3, 4, 5, 6, 7, 8, sql FROM sqlite_schema--` Dengan cara ini saya dapat membaca tabel-tabel yang ada.

4. coba akses link `localhost:3000/rest/products/search?q=<payload>` di browser dan hasilnya adalah:

    ![tampilan schema](https://github.com/user-attachments/assets/3f4689cb-2b38-4026-b8f5-56d7703ef93d)

    ![tampilan berhasil](https://github.com/user-attachments/assets/df0237cc-5e66-417a-8589-75d802902cc6)