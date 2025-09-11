# Login Admin
- Kelas: KWA
- Tanggal: 04/09/2025
- Nama Mahasiswa: Azza Farichi Tjahjono
- NRP: 5027231071

## Langkah-langkah

1. Overview Challenge
Challenge ini berjudul Christmas Offer, berada dalam kategori Injection dengan tingkat kesulitan 4 dari 6. Tujuannya adalah memanfaatkan kerentanan SQL Injection untuk mengakses produk spesial Christmas yang disembunyikan atau ditandai sebagai deleted di database 

2. Alat yang Digunakan
    - `Web Browser`: Untuk berinteraksi langsung dengan antarmuka aplikasi Juice Shop.

    - `Developer Tools`: Untuk memantau dan memodifikasi lalu lintas jaringan (network traffic) 

3. Metodologi dan Solusi

    - Langkah 1: Identifikasi Titik Injeksi
        Endpoint pencarian produk (/rest/products/search?q=payload) ditemukan rentan terhadap SQL Injection, mirip dengan tantangan sebelumnya 


    - Langkah 2: Menyusun Payload SQL Injection
        Payload yang digunakan:
        ```sql
        test')) UNION SELECT * FROM PRODUCTS WHERE deletedAt IS NOT NULL--
        ```
        Dengan menambahkan query ini ke parameter q, penulis berhasil memanggil produk yang ditandai sebagai deleted, seperti Christmas offer

    - Langkah 3: Mengambil ID Produk
        Query tersebut berhasil mengembalikan detail produk yang tidak terlihat di listing biasa. ID produk khusus (Christmas offer) ditemukan adalah 10 

    - Langkah 4: Menambahkan Produk ke Keranjang
        Menggunakan tools seperti developer tools, saya merekam request penambahan produk biasa ke keranjang, lalu memodifikasi productId menjadi 10, sehingga produk tersembunyi bisa ditambahkan ke keranjang meski tidak tampil di UI normal