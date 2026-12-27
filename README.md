# tubes-visdat
- **Nama Dataset** : Rata-rata Konsumsi dan Pengeluaran Perkapita Seminggu Menurut Komoditi Makanan dan Golongan Pengeluaran per Kapita Seminggu di Provinsi Jawa Tengah 2018-2026
- **Nama Tugas Besar** : Analisis Pola Pengeluaran Pangan Per Kapita Berdasarkan Golongan Pengeluaran di Jawa Tengah (2018-2026)
- **Sumber/Link Dataset** : [BPS Jawa Tengah] https://www.bps.go.id/id/statistics-table/1/MjE2NyMx/rata-rata-konsumsi-dan-pengeluaran-perkapita-seminggu-menurut-komoditi-makanan-dan-golongan-pengeluaran-per-kapita-seminggu-di-provinsi-jawa-tengah--2018-2026.html 
- **Link Google Collab** : [Cleaning & Export Colab] https://colab.research.google.com/drive/1odjN5J2dAsrKaKmOKl80YJpUMDQJyE8U?usp=sharing 

Dataset terdiri dari 2 file, yaitu **pengeluaran_14_kategori** dan **total_makanan**. 
- pengeluaran_14_kategori_tidy.csv berisi rincian komoditas untuk analisis komposisi,
- total_makanan_tidy.csv berisi nilai agregat untuk KPI dan tren. Tujuan dari pemisahan file ini untuk mencegah double counting saat agregasi dan mengurangi resiko bug filter pada visualisasi data.

Dataset yang digunakan berupa Rata-rata Pengeluaran Perkapita Seminggu Menurut Komditi Makanan dan Golongan Pengeluaran per Kapita Seminggu di Provinsi Jawa Tengah periode 2018-2026. Dataset diambil hanya berdasarkan kategori, tahun, wilayah, golongan pengeluaran, dan nilai rupiah. 
