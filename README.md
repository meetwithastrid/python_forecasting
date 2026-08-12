# Prediksi Hasil Panen Padi Kabupaten Lamongan Tahun 2024-2033 Menggunakan Model Verhulst dengan Metode Numerik Adams-Bashforth-Moulton

# Tujuan Penelitian
Penelitian ini bertujuan untuk memprediksi hasil panen padi di Kabupaten Lamongan periode 2024-2033 guna mendukung strategi ketahanan pangan daerah berbasis tren matematis.

# Metode
Penelitian ini menggunakan model pertumbuhan Verhulst yang diselesaikan dengan metode numerik Adams-Bashforth-Moulton (ABM). Model numerik diselesaikan menggunakan metode Runge-Kutta untuk nilai awal, kemudian dilanjutkan dengan metode ABM untuk memperoleh prediksi jangka panjang.

# Data yang Digunakan
Penelitian ini menggunakan data historis hasil panen padi Kabupaten Lamongan tahun 2014-2023 yang bersumber dari publikasi tahunan Badan Pusat Statistik (BPS) Kabupaten Lamongan. Jenis data yang digunakan adalah data Gabah Kering Panen (GKP) dalam satuan ton.

Data historis sebanyak 10 tahun digunakan sebagai input untuk memprediksi 10 tahun ke depan (2024-2033).

# Hasil dan Validasi
Berdasarkan model Verhulst dengan metode ABM, diperoleh estimasi laju pertumbuhan rata-rata sebesar 0,0078. Prediksi menunjukkan tren peningkatan hasil panen sebesar ±2.000 ton per tahun.

Hasil prediksi dan nilai validasi galat relatif adalah sebagai berikut:

| Periode | Total Panen (ton) | Galat Relatif |
|----------|-------------------|---------------|
| 2033 | 1.055.760 | 0,0000004238 |

Galat relatif yang sangat kecil (mendekati 0) menunjukkan tingkat akurasi model yang sangat tinggi, sehingga prediksi yang dihasilkan dapat diandalkan untuk penyusunan kebijakan distribusi dan cadangan pangan.

# Implementasi Kode
Kode dalam penelitian ini tersedia dalam 1 file Google Colaboratory (`.ipynb`):

- `01_forecasting.ipynb`

# Dataset
Dataset berupa data hasil panen padi Kabupaten Lamongan tahun 2014-2023 yang bersumber dari BPS Kabupaten Lamongan. Data disimpan dalam 1 file:

- `02_dataset.xlsx`
