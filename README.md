# Visualisasi Data Film IMDb

Analisis dan visualisasi dataset film IMDb menggunakan **Pandas, NumPy, Matplotlib, dan Seaborn**. Proyek ini dibuat untuk memenuhi Penugasan Kelompok Modul 5 Pemrograman Fungsional Informatika UMM.

## Identitas Kelompok

**Nomor kelompok: 16**

| Nama | NIM |
|---|---|
| Rico Shandika Jovial Agista | 202410370110433 |
| Mohamad Akbar Noviandi | 202410370110388 |

## Dataset

- **Nama file:** `movie_data.csv`
- **Sumber:** [IMDb Movie Ratings Dataset - Kaggle](https://www.kaggle.com/datasets/thedevastator/imdb-movie-ratings-dataset)
- **Ukuran awal:** 5.043 baris dan 15 kolom
- **Lisensi:** Other (specified in description)
- **Deskripsi:** Dataset ini berisi informasi tentang film, termasuk judul, tahun rilis, durasi, genre, negara produksi, bahasa, sutradara, jumlah voter dan ulasan pengguna, serta skor IMDb.
- **Laporan**: [docs/388_433_Modul5_Laporan.pdf](docs/388_433_Modul5_Laporan.pdf)

Kolom utama yang digunakan:

| Kolom | Keterangan |
|---|---|
| `movie_title` | Judul film |
| `title_year` | Tahun rilis |
| `duration` | Durasi film dalam menit |
| `genres` | Genre film yang dipisahkan dengan tanda `\|` |
| `country` | Negara produksi |
| `language` | Bahasa film |
| `director_name` | Nama sutradara |
| `num_voted_users` | Jumlah pengguna yang memberikan vote |
| `num_user_for_reviews` | Jumlah ulasan pengguna |
| `imdb_score` | Skor IMDb |

## Pertanyaan Analisis

Analisis dalam notebook menjawab pertanyaan berikut:

1. Bagaimana rata-rata skor film berubah dari tahun ke tahun pada periode 1980–2016?
2. Apakah film dengan jumlah voter lebih banyak cenderung memiliki skor IMDb lebih tinggi?
3. Genre mana yang memiliki skor rata-rata paling tinggi dan sebaran skor paling bervariasi?
4. Bagaimana sebaran skor film USA dibandingkan dengan film Non-USA?

## Pengolahan Data

Notebook `388_433_Modul5.ipynb` melakukan tahapan berikut:

1. Membaca dataset ke dalam `df_raw` dan membuat salinan `df_snapshot` sebagai pembanding.
2. Memeriksa struktur data, statistik ringkas, nilai kosong, dan duplikat.
3. Menghapus baris duplikat tanpa memperhitungkan kolom `index`.
4. Menangani nilai kosong:
   - `duration` diisi menggunakan median.
   - `director_name`, `country`, dan `language` diisi dengan `"Tidak diketahui"`.
   - `title_year` dan `num_user_for_reviews` dibiarkan kosong agar tidak mengarang data.
5. Membuat fitur turunan:
   - `dekade`
   - `genre_utama`
   - `jumlah_genre`
   - `voter_per_ulasan`
   - `asal` (`USA`, `Non-USA`, atau `Tidak diketahui`)
6. Membuat subset film tahun 1980–2016 dan film populer dengan minimal 25.000 voter.
7. Mengurutkan film populer untuk mendapatkan 10 film dengan skor tertinggi.

Data asli tidak ditimpa. Hasil setiap tahap disimpan pada DataFrame baru seperti `df_bersih`, `df_fitur`, `df_modern`, dan `df_populer`.

## Analisis dan Visualisasi

### 1. Rata-rata skor per tahun

Line plot digunakan untuk menunjukkan perubahan rata-rata skor IMDb dari tahun ke tahun. Rata-rata skor turun dari sekitar **6,97 pada 1980** menjadi **6,05 pada 2015**, meskipun trennya tidak selalu menurun. Jumlah film per tahun juga meningkat, sehingga perubahan ini tidak otomatis berarti kualitas film menurun.

### 2. Jumlah voter dan skor IMDb

Scatter plot menggunakan skala log pada sumbu jumlah voter karena jumlah voter sangat timpang, yaitu sekitar 5 hingga 1,6 juta. Korelasi antara `log10(num_voted_users)` dan `imdb_score` adalah **0,35**, yang menunjukkan hubungan positif lemah hingga sedang.

Film dengan voter sedikit dapat memiliki skor rendah maupun tinggi. Sebaliknya, 109 film dengan lebih dari 500 ribu voter memiliki skor minimal 6,5 dengan median 8,3. Korelasi ini tidak membuktikan bahwa jumlah voter menyebabkan skor lebih tinggi.

### 3. Rata-rata skor per genre

Kolom genre dipecah menggunakan `explode()` sehingga satu film dapat dianalisis pada setiap genre yang dimilikinya. Hanya genre dengan minimal 100 film yang digunakan.

Genre dengan rata-rata skor tertinggi adalah:

- **Documentary:** 7,18
- **Biography:** 7,15
- **History:** 7,08

Genre dengan rata-rata terendah adalah **Horror**, yaitu 5,83. Selisih antara genre tertinggi dan terendah sekitar 1,35 poin.

### 4. Sebaran skor IMDb

Histogram menunjukkan bahwa sekitar:

- **64,7%** film memiliki skor 6 sampai kurang dari 8.
- **6,5%** film memiliki skor minimal 8.
- **9,5%** film memiliki skor di bawah 5.

Rata-rata skor keseluruhan adalah **6,44**, sedangkan mediannya **6,60**. Sebaran skor memiliki ekor yang memanjang ke arah skor rendah.

### 5. Perbandingan film USA dan Non-USA

KDE plot digunakan untuk membandingkan sebaran skor film USA dan Non-USA. Film Non-USA memiliki rata-rata dan median sedikit lebih tinggi:

| Kelompok | Rata-rata | Median | Jumlah film |
|---|---:|---:|---:|
| USA | 6,37 | 6,50 | 3.772 |
| Non-USA | 6,67 | 6,80 | 1.219 |

Kedua kurva sebagian besar masih tumpang tindih. Hasil ini juga tidak berarti bahwa film Non-USA selalu lebih baik karena dataset dapat lebih banyak memuat film non-USA yang cukup dikenal.

### 6. Sebaran skor berdasarkan genre

Boxplot memperlihatkan median, kuartil, dan pencilan setiap genre. **Documentary** memiliki median tertinggi, yaitu 7,4, sedangkan **Horror** memiliki median terendah, yaitu 5,9.

Berdasarkan standar deviasi, genre yang paling bervariasi adalah:

- **Musical:** 1,23
- **Sci-Fi:** 1,21

Genre yang paling seragam adalah **Biography**, dengan standar deviasi 0,72.

## Dashboard

Notebook menggabungkan empat visualisasi ke dalam dashboard 2 × 2:

1. Tren rata-rata skor berdasarkan tahun.
2. Hubungan jumlah voter dan skor IMDb.
3. Sebaran skor keseluruhan.
4. Sebaran skor berdasarkan genre.

Dashboard memperlihatkan bahwa skor film umumnya berkumpul pada rentang 6–8. Perbedaan sebaran antarfilm lebih besar daripada perubahan rata-rata skor berdasarkan tahun, sehingga tahun rilis saja tidak cukup untuk memprediksi skor sebuah film.

## Teknologi

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook atau Google Colab

## Cara Menjalankan

1. Clone repository ini.
2. Pastikan `movie_data.csv` berada di direktori yang sama dengan notebook.
3. Instal library yang diperlukan:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

4. Buka notebook:

   ```bash
   jupyter notebook 388_433_Modul5.ipynb
   ```

5. Jalankan semua cell dari atas ke bawah.

Jika menggunakan Google Colab, upload `movie_data.csv` terlebih dahulu sebelum menjalankan cell pembacaan data.

## Struktur Repository

```text
.
├── 388_433_Modul5.ipynb
├── movie_data.csv
└── README.md
```

## Kesimpulan

- Rata-rata skor film cenderung lebih rendah pada film yang lebih baru dalam periode 1980–2016, tetapi penurunan tersebut tidak berlangsung secara konsisten.
- Jumlah voter memiliki hubungan positif, tetapi tidak kuat, dengan skor IMDb.
- Documentary, Biography, dan History memiliki rata-rata skor tertinggi, sedangkan Horror memiliki rata-rata terendah.
- Musical dan Sci-Fi memiliki variasi skor terbesar.
- Visualisasi Seaborn memudahkan pembuatan KDE plot dan boxplot, sedangkan Matplotlib memberikan kontrol langsung terhadap fungsi dan elemen grafik.
- Penggunaan DataFrame baru pada setiap tahap menjaga data asli tetap tidak berubah. Notebook juga memverifikasi hal tersebut dengan `df_raw.equals(df_snapshot)`.
