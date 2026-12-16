# Prediksi Estimasi Produksi Energi Listrik pada Pembangkit Listrik Global

Proyek kelompok untuk mata kuliah **Pengantar Data Sains**, Jurusan Ekonomi, Fakultas Ekonomi dan Bisnis, Universitas Andalas.

## Gambaran proyek

Proyek ini menggunakan pendekatan Machine Learning untuk memperkirakan estimasi produksi listrik pembangkit berdasarkan karakteristik pembangkit, seperti kapasitas, koordinat geografis, negara, sumber energi utama, dan tahun mulai beroperasi.

Dataset yang digunakan adalah **Global Power Plant Database versi 1.1.0 (Juni 2018)**. Presentasi menyebutkan dataset awal memiliki 28.664 pembangkit, 22 kolom, dan cakupan 164 negara. Target `estimated_generation_gwh` merupakan estimasi produksi listrik di dalam dataset, bukan pengukuran langsung produksi aktual.

## Tujuan

- Memahami karakteristik data pembangkit listrik global.
- Melakukan Exploratory Data Analysis (EDA).
- Membandingkan tiga algoritma regresi.
- Menilai performa model dengan MAE, MSE, RMSE, dan R².
- Mengidentifikasi variabel yang paling berkontribusi dan mencoba simulasi prediksi pembangkit baru.

## Berkas dalam repositori

- `MachineLearningGlobalPowerPlant.ipynb` — notebook Python untuk eksplorasi data, preprocessing, pelatihan model, evaluasi, visualisasi, dan simulasi.
- `Final-Project-Presentation.pdf` — slide presentasi proyek kelompok.
- `hasil_evaluasi_model.csv` — ringkasan metrik evaluasi model berdasarkan output notebook.

## Metode

1. Melakukan EDA untuk melihat struktur, nilai kosong, duplikasi, distribusi, dan korelasi data.
2. Menggunakan enam fitur input: `capacity_mw`, `latitude`, `longitude`, `commissioning_year`, `country`, dan `fuel1`.
3. Menghapus baris yang tidak memiliki nilai target `estimated_generation_gwh`, sehingga tersisa 27.536 baris.
4. Mengisi nilai kosong numerik dengan median dan kategorikal dengan modus; kategori negara dan sumber energi diproses dengan One-Hot Encoding.
5. Membagi data secara acak menjadi 80% training dan 20% testing dengan `random_state=42`.
6. Melatih Decision Tree Regressor, Random Forest Regressor, dan Gradient Boosting Regressor.
7. Membandingkan hasil menggunakan MAE, MSE, RMSE, dan R².

## Hasil evaluasi

| Model | MAE (GWh) | MSE (GWh²) | RMSE (GWh) | R² |
|---|---:|---:|---:|---:|
| Random Forest | 151.097416 | 826476.739364 | 909.107661 | 0.889705 |
| Decision Tree | 194.366271 | 956388.597602 | 977.951225 | 0.872368 |
| Gradient Boosting | 237.195126 | 976528.245416 | 988.194437 | 0.869680 |

**Model terbaik pada pengujian ini adalah Random Forest**, karena memiliki nilai MAE, MSE, dan RMSE terendah serta R² tertinggi di antara ketiga model yang dibandingkan.

### Cara membaca metrik

- **MAE**: rata-rata besar kesalahan absolut prediksi; lebih rendah lebih baik.
- **MSE**: rata-rata kuadrat kesalahan; memberi penalti lebih besar pada kesalahan besar. Satuannya GWh².
- **RMSE**: akar kuadrat MSE; satuannya sama dengan target, yaitu GWh. Lebih rendah lebih baik.
- **R²**: ukuran seberapa baik model menjelaskan variasi target pada data pengujian; pada perbandingan ini nilai yang lebih tinggi lebih baik.

## Feature importance dan simulasi

Pada analisis feature importance, `capacity_mw` menjadi fitur paling dominan dengan nilai kepentingan sekitar **0,8629**. Ini menunjukkan kontribusi relatif fitur dalam model, bukan bukti bahwa kapasitas menyebabkan perubahan produksi.

Notebook juga menjalankan simulasi pembangkit contoh dengan kapasitas 100 MW, sumber energi Solar, lokasi yang ditentukan, dan tahun operasional 2020. Random Forest menghasilkan estimasi **422,63 GWh**. Angka ini merupakan keluaran model berdasarkan pola dataset, bukan pengukuran produksi aktual dari pembangkit nyata.

## Keterbatasan

- Dataset yang digunakan merupakan versi Juni 2018 dan tidak mencerminkan pembaruan terbaru secara otomatis.
- Beberapa kolom memiliki banyak nilai kosong; baris tanpa target dikeluarkan dari pemodelan.
- Pembagian training/testing acak menguji data yang tidak masuk training, tetapi tidak secara khusus membuktikan kemampuan generalisasi ke negara yang sama sekali belum pernah dilihat model.
- Nilai RMSE masih relatif besar dan grafik residual menunjukkan kesalahan yang lebih menyebar pada nilai prediksi tinggi.
- Feature importance menunjukkan kontribusi prediktif relatif, bukan hubungan sebab-akibat.

## Cara menjalankan notebook

1. Buka [Google Colab](https://colab.research.google.com/).
2. Pilih **File → Upload notebook**, lalu unggah `MachineLearningGlobalPowerPlant.ipynb`.
3. Jalankan sel secara berurutan dari atas.
4. Saat notebook meminta dataset, unggah file dataset Global Power Plant Database yang sesuai dengan versi yang digunakan pada proyek.
5. Periksa kembali output metrik setelah seluruh sel selesai dijalankan.

Notebook menggunakan Python serta library Pandas, NumPy, Matplotlib, Seaborn, dan Scikit-learn. Nama file dataset harus sesuai dengan nama yang dirujuk oleh kode notebook.

## Identitas kelompok

- **Mata kuliah:** Pengantar Data Sains
- **Dosen pengampu:** Dr. Nadhifa Sofia, S.Kom
- **Program studi:** Ekonomi
- **Fakultas:** Ekonomi dan Bisnis
- **Universitas:** Universitas Andalas


## 👥. Informasi Kelompok

**Kelompok 9**

| No. | Nama Anggota | NIM |
|---|---|---|
| 1 | Raphael Joenifer | 2410512037 |
| 2 | Nada Dwi Rahmi | 2410511007 |
| 3 | Irvan Novery | 2310512042 |
| 4 | Nadif Ghaly Afta | 2410512021 |

---
Proyek ini dibuat untuk keperluan pembelajaran dan tugas akhir mata kuliah. Hasil model sebaiknya ditafsirkan sesuai karakteristik, keterbatasan, dan cakupan dataset.
