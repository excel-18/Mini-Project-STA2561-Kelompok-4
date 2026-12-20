# Mini-Project-STA2561-Kelompok-4

---
# "Analisis hubungan antara Indeks Pembangunan Manusia (IPM) terhadap Tingkat Kemiskinan menggunakan model Regresi Linier Sederhana yang diestimasi dengan metode Ordinary Least Squares (OLS) melalui pendekatan komputasi matriks, serta divalidasi menggunakan metode Bootstrap"
---

# 📚 Pendahuluan

Project ini menganalisis pengaruh IPM terhadap Kemiskinan di 38 Provinsi di Indonesia dengan membandingkan metode OLS (*Ordinary Least Squares*) dan Bootstrap. Perbandingan ini dilakukan untuk melihat hasil *Standard Error* (SE) dari kedua metode tersebut.

# 💡 Latar Belakang

Indeks Pembangunan Manusia (IPM) dan persentase penduduk miskin (PM) merupakan dua indikator utama untuk melihat kondisi sosial-ekonomi antarwilayah di Indonesia. Secara konseptual, peningkatan kualitas manusia melalui kesehatan, pendidikan, dan standar hidup layak berkaitan erat dengan penurunan tingkat kemiskinan.

Ketimpangan capaian kesejahteraan antarwilayah tersebut tergambar jelas melalui disparitas persentase penduduk miskin di 38 provinsi Indonesia pada tahun 2025. Di satu sisi, beberapa provinsi mampu menekan angka kemiskinan hingga ke level terendah, seperti Bali sebesar 3,57%, Kalimantan Selatan sebesar 3,79%, dan DKI Jakarta sebesar 4,16%. Namun di sisi lain, provinsi-provinsi di kawasan timur Indonesia masih menghadapi beban kemiskinan yang sangat tinggi, terutama Papua Tengah yang mencapai 29,18% serta Papua Pegunungan sebesar 28,62%, sehingga menciptakan jurang ketimpangan tingkat kemiskinan antarprovinsi hingga 25,61 poin persentase. Fenomena ini mengindikasikan bahwa upaya pengentasan kemiskinan memerlukan intervensi yang menyasar akar persoalan struktural di tiap daerah, salah satunya melalui penguatan kualitas modal manusia (*human capital*).

Dalam kajian komputasi statistika, pendugaan parameter regresi linier sederhana dapat ditelusuri secara eksplisit melalui operasi aljabar matriks *Ordinary Least Squares* (OLS), $\hat{\boldsymbol{\beta}} = (\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{y}$. Namun, pada data lintas wilayah berukuran terbatas ($n = 38$ provinsi) yang memiliki variasi antarwilayah cukup lebar serta potensi titik ekstrem, validasi inferensi menggunakan *Pairs Bootstrap* membantu memeriksa kestabilan galat baku (*standard error*) dan selang kepercayaan tanpa bergantung penuh pada asumsi parametrik klasik.

## 🎯 Tujuan Analisis

1. Mengeksplorasi karakteristik deskriptif, korelasi, dan pola kelinearan antara **IPM** dan **Kemiskinan** pada 38 provinsi.
2. Melakukan komputasi regresi linier sederhana secara matriks menggunakan metode **OLS** serta memverifikasinya dengan fungsi `lm()`.
3. Memeriksa diagnostik model dan mengidentifikasi provinsi dengan pengaruh tinggi (*Cook's Distance*).
4. Memvalidasi penduga parameter menggunakan **Pairs Bootstrap** ($B = 10.000$) dan membandingkan hasilnya dengan inferensi OLS klasik.

---

# 📊 Data & Variabel

| Logo | Informasi Data |
| --- | --- |
| ![Logo BPS](Lambang_Badan_Pusat_Statistik_(BPS)_Indonesia.svg.png) | **📌 Sumber Data:** Badan Pusat Statistik<br>📅 **Tahun:** 2025<br>👨‍👨‍👦‍👦 **Populasi:** 38 Provinsi di Indonesia<br>🔎 **Variabel:** 2 Variabel |

## Variabel

| Kode | Nama Variabel | Definisi |
| --- | --- | --- |
| **X1** | Indeks Pembangunan Manusia | Penduduk yang memiliki rata-rata pengeluaran per kapita per bulan berada di bawah nilai ambang batas akumulasi kedua komponen tersebut yang disebut sebagai Garis Kemiskinan (GK) secara resmi dikategorikan sebagai penduduk miskin |
| **Y** | Kemiskinan | Indeks Pembangunan Manusia (IPM) adalah ukuran perbandingan dari harapan hidup, angka melek huruf, dan standar hidup. |

## Tampilan Data

| Provinsi | IPM | Kemiskinan |
| --- | --- | --- |
| Aceh | 75.80 | 12.86 |
| Sumatera Utara | 76.12 | 7.45 |
| Sumatera Barat | 76.85 | 5.51 |
| Riau | 75.99 | 6.37 |
| Jambi | 74.75 | 7.11 |
| Sumatera Selatan | 74.30 | 10.37 |
| Bengkulu | 75.30 | 12.51 |
| Lampung | 73.56 | 10.16 |
| Kep. Bangka Belitung | 74.91 | 4.79 |
| Kep. Riau | 80.21 | 4.71 |
| DKI Jakarta | 84.60 | 4.19 |
| Jawa Barat | 75.41 | 7.09 |
| Jawa Tengah | 74.32 | 9.73 |
| DI Yogyakarta | 82.05 | 10.39 |
| ... | ... | ... |
| Maluku Utara | 73.75 | 15.62 |
| Papua Barat | 72.18 | 5.94 |
| Papua Barat Daya | 68.09 | 20.75 |
| Papua | 70.10 | 17.63 |
| Papua Selatan | 74.26 | 18.08 |
| Papua Tengah | 60.45 | 28.93 |
| Papua Pegunungan | 50.67 | 29.97 |

# 📊 Metodologi Penelitian

*(Masih mau diisi)*

## A. Statistik Deskriptif

Statistik deskriptif digunakan untuk memberikan ringkasan atau gambaran mengenai data IPM dan Kemiskinan pada 38 Provinsi di Indonesia tahun 2025. Berdasarkan tabel di bawah ini, menampilkan nilai rata-rata, nilai minimum, nilai maksimum, kuantil 1, dan kuantil 3.

| Statistik | IPM | Kemiskinan |
| --- | --- | --- |
| Minimum | 54.91 | 3.57 |
| Q1 | 72.67 | 5.6025 |
| Median | 74.815 | 9.4175 |
| Mean | 74.2479 | 10.4328 |
| Q3 | 76.29 | 12.2013 |
| Maksimum | 85.05 | 29.175 |

## Pengujian Asumsi

### 1. Asumsi Normalitas

| Normalitas (*p-value*) |
| --- |
| 0.2714 |

![](Grafik_Uji_Normalitas_2025.png)

Berdasarkan hasil uji asumsi normalitas diperoleh *p-value* sebesar 0.2714, dibandingkan dengan $\alpha$ (0,05) maka asumsi normalitas terpenuhi. Dapat disimpulkan bahwa residual error berdistribusi normal.

### 2. Asumsi Heteroskedastisitas

| Heteroskedastisitas (*p-value*) |
| --- |
| 0.8269 |

![](Grafik_Uji_Heteroskedastisitas_2025.png)

Berdasarkan hasil uji asumsi heteroskedastisitas diperoleh *p-value* sebesar 0.8269, dibandingkan dengan $\alpha$ (0,05) maka asumsi heteroskedastisitas terpenuhi. Dapat disimpulkan bahwa data penelitian tidak terjadi heteroskedastisitas atau data bersifat homoskedastisitas.

## B. Metode OLS

**Ordinary Least Squares (OLS)** atau metode kuadrat terkecil biasa adalah teknik estimasi parameter dalam analisis regresi yang bekerja dengan meminimalkan jumlah kuadrat residual, yaitu selisih antara nilai observasi aktual ($y_i$) dan nilai prediksi atau dugaan model ($`\hat{y}_{i}`$). Secara matematis, fungsi objektif yang diminimalkan dirumuskan sebagai $S(\boldsymbol{\beta}) = \sum_{i=1}^{n}(y_i - \mathbf{x}_i'\boldsymbol{\beta})^2 = (\mathbf{y} - \mathbf{X}\boldsymbol{\beta})'(\mathbf{y} - \mathbf{X}\boldsymbol{\beta})$, sehingga apabila matriks desain $\mathbf{X}$ berperingkat kolom penuh dan $(\mathbf{X}'\mathbf{X})$ dapat dibalik (*invertible*), penduga vektor koefisiennya diperoleh secara tertutup melalui aljabar matriks sebagai $\hat{\boldsymbol{\beta}}_{\text{OLS}} = (\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{y}$.

Berdasarkan Teorema Gauss-Markov, penduga OLS memiliki sifat *Best Linear Unbiased Estimator* (BLUE) yakni penduga linier tak bias dengan varians terkecil apabila galat model memenuhi asumsi rata-rata nol, varians konstan (*homoskedastisitas*), dan tidak saling berkorelasi (*non-autokorelasi*). Namun, karena proses estimasinya mengkuadratkan residual, observasi dengan galat besar atau titik ekstrem berpotensi memengaruhi hasil secara lebih besar, sehingga dalam penerapan empiris metode ini kerap dilengkapi dengan uji diagnostik model serta pendekatan validasi berbasis *resampling* seperti *bootstrap*.

| Parameter / Metrik | Nilai Estimasi | Std. Error | Statistik ($t$ / $F$) | $p$-value | Keterangan |
| --- | --- | --- | --- | --- | --- |
| **Intersep ($\beta_0$)** | 85,0528 | 8,8718 | | | Signifikan |
| **Koefisien IPM ($\beta_1$)** | -1,0050 | 0,1192 | | | Berpengaruh negatif signifikan |
| **$R^2$ (*R-Squared*)** | 0,6638 | — | — | — | 66,38% variasi PM dijelaskan oleh IPM |
| **Adjusted $R^2$** | 0,6545 | — | — | — | Disesuaikan derajat bebas |
| **Uji Simultan ($F$-stat)** | 71,0818 | — | | | Model layak secara statistik |
| **Residual Std. Error** | 3,7675 | — | — | — | Simpangan baku residual |

- **Persamaan Regresi:**

$$\widehat{\text{PM}} = 85{,}05 - 1{,}0050(\text{IPM})$$

## C. Metode Bootstrap

**Bootstrap** adalah metode statistika nonparametrik berbasis *resampling* (penarikan sampel ulang) yang memperkirakan distribusi sampling suatu statistik atau parameter dengan cara mengambil sampel acak **dengan pengembalian** (*with replacement*) berukuran sama dengan data asli secara berulang sebanyak $B$ iterasi. Dari $B$ replikasi sampel tersebut, statistik yang diminati dihitung pada tiap ulangan untuk membentuk distribusi empiris penduga, sehingga kita dapat menilai bias, galat baku (*standard error*), serta selang kepercayaan tanpa harus bergantung sepenuhnya pada rumus teoretis atau asumsi distribusi populasi tertentu.

Dalam konteks analisis regresi khususnya **Pairs Bootstrap**, setiap unit observasi beserta pasangannya (misalnya pasangan `IPM` dan `PM` per provinsi) ditarik secara utuh dengan pengembalian sebanyak $n$ kali per iterasi ($B = 10.000$), lalu koefisien diestimasi ulang pada tiap sampel *bootstrap*. Pendekatan ini sangat berguna ketika ukuran sampel terbatas ($n = 38$), terdapat potensi ketidaklinieran ringan atau titik ekstrem, dan peneliti ingin menguji ketahanan hasil inferensi OLS secara empiris.

| Parameter / Metrik | Estimasi Awal (OLS) | Rata-rata Bootstrap | Bias | Bootstrap Std. Error | 95% Percentile CI |
| --- | --- | --- | --- | --- | --- |
| **Intersep ($\beta_0$)** | 85,0528 | 85,1277 | +0,0749 | 11,5378 | $[61{,}99 \; 107{,}70]$ |
| **Koefisien IPM ($\beta_1$)** | -1,0050 | -1,0061 | -0,0011 | 0,1528 | $[-1{,}3101 \; -0{,}7024]$ |
| **$R^2$ (*R-Squared*)** | 0,6638 | 0,6702 | +0,0064 | 0,0899 | $[0{,}4822 \; 0{,}8283]$ |

## D. Evaluasi dan Perbandingan Metode

| Parameter | Metode Estimasi | Nilai Estimasi | Bias | Std. Error | Interval Kepercayaan 95% | Kesimpulan Validasi |
| --- | --- | --- | --- | --- | --- | --- |
| **Intersep ($\beta_0$)** | OLS Klasik | 85,0528 | — | 8,8717 | $[67{,}0600 \; 103{,}0455]$ | Konsisten & stabil |
| **Intersep ($\beta_0$)** | Bootstrap ($B=10.000$) | 85,0893 | +0,0365 | 10,9651 | $[61{,}9913 \; 107{,}6969]$ | Bias sangat kecil |
| **Koefisien IPM ($\beta_1$)** | OLS Klasik | -1,0050 | — | 0,1192 | $[-1{,}2468 \; -0{,}7633]$ | Signifikan negatif |
| **Koefisien IPM ($\beta_1$)** | Bootstrap ($B=10.000$) | -1,0063 | -0,0012 | 0,1467 | $[-1{,}3101 \; -0{,}7024]$ | **Tervalidasi signifikan** |

### Kesimpulan Validasi

- **Bias Hampir Nol:** Selisih antara estimasi OLS dan rata-rata Bootstrap untuk koefisien IPM hanya $-0{,}0012$ (sekitar $0{,}1\%$), yang membuktikan bahwa estimator OLS pada model Anda tidak bias.
- **Signifikansi Terkonfirmasi:** Rentang *95% Bootstrap Confidence Interval* untuk $\beta_1$ berada di $[-1{,}3101 \; -0{,}7024]$ dan tidak melintasi angka nol, sehingga pengaruh negatif IPM terhadap persentase penduduk miskin terbukti kuat (*robust*) secara empiris.
- **Catatan Teknis (*Standard Error*):** Nilai *Bootstrap Standard Error* sedikit lebih lebar ($0{,}1467$ vs. $0{,}1192$) dibandingkan OLS standar karena Bootstrap secara alami menangkap variabilitas akibat adanya titik-titik provinsi ekstrem di wilayah Papua dan DKI Jakarta.

# Visualisasi
![](Hasil_Regresi_Bootstrap_10000_2025.png)

![](Hasil_Regresi_OLS_2025.png)
# Manfaat Penelitian

# Tim Penyusun
1. Excel Muhammad Hendri - M0501261013 
2. Indarto Nurcahyo - M0501261083 
3. Uswatun Hasanah - M0501261021

## Sumber Data
https://www.bps.go.id/id/statistics-table/2/NjIxIzI=/persentase-penduduk-miskin-menurut-kabupaten-kota.html
https://www.bps.go.id/id/statistics-table/3/V25GaFNHaExaMnhITm1sWmRrUlJZelJzYUc1SGR6MDkjMw==/indeks-pembangunan-manusia-menurut-provinsi--2022.html?year=2025

## Hasil dan Pembahasan

