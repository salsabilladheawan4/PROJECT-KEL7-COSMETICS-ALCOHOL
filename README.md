# 📊 PROJECT-KEL7-COSMETICS-ALCOHOL

**Analisis Perbandingan dan Hubungan Kandungan *Drying Alcohol*, Harga, dan Rating Produk Skincare Berdasarkan Kategori dan Kecocokan Jenis Kulit Menggunakan Uji Statistik Non-Parametrik (Jalur A)**

Repository ini berisi dataset, kode program Python (Jupyter Notebook), dan dokumentasi pengolahan data untuk **Proyek UAS Mata Kuliah Probabilitas dan Statistika** — Program Studi Teknik Informatika, Politeknik Caltex Riau (TA 2026/2027).

---

## 👥 Identitas Kelompok
* **Kelas:** 3 TI E
* **Kelompok:** 7
* **Anggota:**
  1. Salsabilla Dheawan Shenza (`2455301173`)
  2. `[Nama Anggota 2]` (`[NIM]`)
  3. `[Nama Anggota 3]` (`[NIM]`)

---

## 📁 Struktur File Repository

| Nama File | Deskripsi |
| :--- | :--- |
| `3TIE_07_CosmeticsAlcohol.xlsx` | Dataset bersih (**1.258 produk × 12 variabel**, 0 *missing value*, 0 duplikat), lengkap dengan sheet `Dataset_Utama`, `Identifikasi_Dataset`, dan `Ringkasan_Jalur_A`. |
| `PROJECTSTATISTIKA_KEL7.ipynb` | Notebook Python berisi seluruh kode analisis: Statistika Deskriptif, Visualisasi Data, Uji Prasyarat Data Mentah, dan Uji Statistik Non-Parametrik (Jalur A). |

---

## 🗂️ Sumber & Deskripsi Dataset
* **Sumber Data Mentah:** [Kaggle — Cosmetics Datasets (`kingabzpro/cosmetics-datasets`)](https://www.kaggle.com/datasets/kingabzpro/cosmetics-datasets)
* **Jumlah Observasi:** 1.258 produk skincare (potong lintang / *cross-sectional*)
* **Variabel Utama:**
  * `Price` *(Rasio, USD)*: Harga produk ($3 – $370)
  * `Rank` *(Ordinal, 1,0–5,0)*: Rating ulasan pengguna
  * `Has_Alcohol` *(Nominal/Biner)*: Indikator kandungan *drying alcohol* (`0` = Bebas, `1` = Ada; mengecualikan *fatty alcohol*)
  * `Label` *(Nominal)*: 6 kategori produk (`Moisturizer`, `Cleanser`, `Face Mask`, `Treatment`, `Eye cream`, `Sun protect`)
  * `Sensitive` & `Oily` *(Nominal/Biner)*: Klaim kecocokan untuk kulit sensitif dan berminyak

---

## 🔬 Ringkasan Metodologi & Hasil (Jalur A — Non-Parametrik)

1. **Uji Prasyarat Data Mentah:** Uji Kolmogorov-Smirnov dan Shapiro-Wilk pada variabel mentah `Price` dan `Rank` menghasilkan $p < 0{,}001$ (tidak berdistribusi normal), sehingga seluruh pengujian diarahkan ke **Jalur A — Cabang Non-Parametrik** ($\alpha = 0{,}05$).
2. **Hasil Pengujian Hipotesis:**
   * **Mann-Whitney U (`Has_Alcohol` vs `Price`):** $U = 115.567{,}00$, $p = 0{,}0144$ (**Tolak $H_0$**, $|r_{rb}| = 0{,}099$ — efek kecil; produk beralkohol memiliki median harga lebih tinggi, \$48 vs \$42).
   * **Mann-Whitney U (`Has_Alcohol` vs `Rank`):** $U = 133.100{,}50$, $p = 0{,}3486$ (**Gagal Menolak $H_0$**).
   * **Kruskal-Wallis H (`Label` vs `Price`):** $H = 293{,}94$, $p < 0{,}001$ (**Tolak $H_0$**, $\epsilon^2 = 0{,}231$ — efek besar).
   * **Kruskal-Wallis H (`Label` vs `Rank`):** $H = 194{,}75$, $p < 0{,}001$ (**Tolak $H_0$**, $\epsilon^2 = 0{,}152$ — efek besar).
   * **Korelasi Rank Spearman (`Price` vs `Rank`):** $\rho = -0{,}0582$, $p = 0{,}0390$ (**Tolak $H_0$**, korelasi negatif sangat lemah secara praktis).
   * **Chi-Square (`Sensitive` vs `Has_Alcohol`):** $\chi^2 = 0{,}0173$, $p = 0{,}8955$ (**Gagal Menolak $H_0$**, Cramér's $V = 0{,}004$).
   * **Chi-Square (`Oily` vs `Has_Alcohol`):** $\chi^2 = 2{,}3338$, $p = 0{,}1266$ (**Gagal Menolak $H_0$**, Cramér's $V = 0{,}043$).

---

## ⚙️ Cara Menjalankan Notebook
1. Unduh file `3TIE_07_CosmeticsAlcohol.xlsx` dan `PROJECTSTATISTIKA_KEL7.ipynb`.
2. Buka `PROJECTSTATISTIKA_KEL7.ipynb` di **Google Colab** atau **Jupyter Notebook (VS Code)**.
3. Pastikan file `3TIE_07_CosmeticsAlcohol.xlsx` berada di direktori kerja yang sama (atau unggah ke panel *Files* di Google Colab).
4. Jalankan seluruh sel secara berurutan (**Runtime → Run all**). Pustaka yang digunakan: `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`, dan `openpyxl`.
