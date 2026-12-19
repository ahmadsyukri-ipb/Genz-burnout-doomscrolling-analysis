# 📱🔥 Dari Scroll Lima Menit Jadi Burnout Berat - Mengungkap Peta *Doomscrolling*, Kualitas Tidur, dan Risiko *Burnout* Gen Z

![Status](https://img.shields.io/badge/Status-Completed-2ecc71?style=for-the-badge)
![Bahasa](https://img.shields.io/badge/Bahasa-R-276DC3?style=for-the-badge)
![Metode](https://img.shields.io/badge/Metode-MCMC%20%7C%20Resampling%20%7C%20ML-8e44ad?style=for-the-badge)
![Topik](https://img.shields.io/badge/Topik-Burnout%20%26%20Digital%20Habits-e67e22?style=for-the-badge)

> *"Niatnya hanya mengecek ponsel lima menit sebelum memejamkan mata. Tahu-tahu jarum jam sudah melewati tengah malam, mata terasa perih, dan keesokan paginya tubuh bangun dalam keadaan sudah kelelahan sebelum hari benar-benar dimulai."*

Fenomena di atas—yang dikenal sebagai ***doomscrolling***—menjadi potret keseharian banyak anak muda di era serba digital. Namun, benarkah kebiasaan menatap layar sebelum tidur dan konsumsi kopi harian merupakan penyebab utama kelelahan mental (*burnout*) pada Generasi Z? Atau justru ada pola tersembunyi yang selama ini luput dari perhatian?

Proyek ini membedah pertanyaan tersebut menggunakan **pendekatan komputasi statistika dan *machine learning* di bahasa pemrograman R**. Mulai dari eksplorasi pola kebiasaan harian, simulasi probabilitas risiko, uji ketahanan statistik ribuan kali, hingga pemetaan persona digital anak muda—seluruhnya dirangkai menjadi satu cerita data yang utuh.

---

## 🧭 Alur Investigasi Data

Agar mudah diikuti dari hulu ke hilir, analisis dalam repositori ini berjalan melalui lima babak utama:

1. **🔍 Pembersihan & Fokus Segmen Gen Z** — Menyaring data mentah dan merumuskan skor komposit risiko *burnout*.
2. **📊 Membaca Pola Awal (EDA)** — Mengintip hubungan antara durasi layar, *doomscrolling*, kafein, tidur, dan stres lewat grafik.
3. **🎲 Simulasi Risiko (*MCMC Metropolis-Hastings*)** — Membangun ribuan skenario probabilistik untuk memetakan sebaran risiko *burnout*.
4. **🧪 Uji Ketahanan Statistik (*Resampling*)** — Memastikan temuan bukan sekadar kebetulan lewat *Bootstrap*, *Jackknife*, dan *Cross-Validation*.
5. **🤖 Detektif Pemicu & Pemetaan Persona (*Machine Learning*)** — Menebak risiko *burnout* dengan *Random Forest* dan mengelompokkan tipe gaya hidup Gen Z dengan *Clustering*.

---

## 📂 Mengenal Bahan Baku Data
Proyek ini menggunakan dataset publik berjudul **Sleep, Screen Time and Stress Analysis** yang dipublikasikan oleh **Jaykumar Joshi** di platform **Kaggle** (`sleep_mobile_stress_dataset_15000.csv`, berukuran 910,13 kB). Dataset berlisensi terbuka (**CC0: Public Domain**) dengan skor kelengkapan data (*Usability*) sempurna (**10.00**) ini memuat **15.000 baris catatan sintetis** dengan **13 variabel** yang dirancang khusus untuk memetakan keterkaitan antara gaya hidup, pola penggunaan ponsel, kualitas tidur, dan kesehatan mental.

Secara garis besar, variabel di dalam dataset ini terbagi menjadi empat kelompok informasi utama:

* 👤 **Profil Demografi:** Usia (`18–59 tahun`), jenis kelamin (`Male`, `Female`, `Other`), dan latar belakang pekerjaan (*Student*, *Software Engineer*, *Designer*, *Freelancer*, dan lainnya).
* 📱 **Pola Penggunaan Ponsel:** Total durasi layar harian (`daily_screen_time_hours`), lama bermain ponsel sebelum tidur (`phone_usage_before_sleep_minutes`), serta jumlah notifikasi yang diterima per hari (`notifications_received_per_day`).
* 😴 **Indikator Tidur:** Durasi tidur per malam (`sleep_duration_hours`) dan skor kualitas tidur (`sleep_quality_score`, skala 1–10).
* ☕ **Gaya Hidup & Tekanan Mental:** Konsumsi minuman berkafein harian (`caffeine_intake_cups`), durasi aktivitas fisik (`physical_activity_minutes`), tingkat stres (`stress_level`), serta skor kelelahan mental (`mental_fatigue_score`).

🔗 **Tautan Sumber Data Asli:** [Sleep, Screen Time and Stress Analysis — Kaggle](https://www.kaggle.com/datasets/jayjoshi37/sleep-screen-time-and-stress-analysis)

Untuk menjaga fokus penelitian pada generasi muda, data disaring khusus untuk rentang usia **18–25 tahun (Gen Z)** sehingga diperoleh **2.783 responden** yang bersih tanpa nilai kosong maupun data ganda. Untuk mengukur tingkat kelelahan secara lebih adil, dibentuk sebuah metrik gabungan bernama **`burnout_index`** (skala 1–10) yang memadukan tingginya tingkat stres dan buruknya kualitas tidur:

Indeks Burnout = (Tingkat Stres + (11 - Skor Kualitas Tidur)) / 2

Semakin tinggi angkanya, semakin berat tekanan kelelahan yang dialami responden. Dari titik tengah (median = **6,015**), responden kemudian dikelompokkan menjadi dua kategori: **Risiko Rendah** dan **Risiko Tinggi**.

---

## 📊 Babak 1: Apa yang Terlihat di Permukaan?

Sebelum masuk ke algoritma rumit, langkah pertama adalah membiarkan data bercerita secara visual. Peta korelasi berikut merangkum seberapa erat hubungan antar-kebiasaan harian responden Gen Z:

![Peta Korelasi Kebiasaan Digital dan Burnout](images/06_eda_heatmap_korelasi.png)

Kotak berwarna **merah** menandakan hubungan searah (jika satu naik, yang lain ikut naik), sedangkan warna **biru** menandakan hubungan berlawanan arah. Terlihat jelas bahwa semakin lama durasi layar harian dan kebiasaan memakai ponsel sebelum tidur, skor kualitas tidur cenderung merosot sementara tingkat stres dan indeks *burnout* ikut terdorong naik.

Pola penurunan kualitas tidur dan kenaikan stres akibat *doomscrolling* tersebut konsisten terlihat di seluruh kelompok gender:

| Dampak *Doomscrolling* ke Kualitas Tidur | Dampak *Doomscrolling* ke Tingkat Stres |
| :---: | :---: |
| ![Tren Doomscrolling vs Kualitas Tidur](images/03_eda_tidur_vs_hp.png) | ![Tren Doomscrolling vs Tingkat Stres](images/04_eda_stres_vs_hp.png) |

Menariknya, ketika faktor konsumsi kopi/kafein (0 hingga 4 cangkir per hari) dibandingkan terhadap tingkat stres, kotak sebarannya tampak hampir sejajar:

![Perbandingan Stres Berdasarkan Konsumsi Kafein](images/05_eda_kafein_stres.png)

Temuan awal ini memberi petunjuk menarik: **kopi tampaknya bukan biang keladi utama tingginya stres Gen Z.**

---

## 🎲 Babak 2: Simulasi Risiko dengan *MCMC Metropolis-Hastings*

Data skor risiko *burnout* di dunia nyata jarang berbentuk simetris sempurna seperti kurva lonceng (_bell-shaped_); sebarannya cenderung miring dan selalu bernilai positif. Untuk memodelkan peluang risiko secara realistis, digunakan simulasi **Markov Chain Monte Carlo (MCMC)** dengan algoritma ***Metropolis-Hastings*** sebanyak **10.000 iterasi** (dengan membuang 2.000 iterasi awal sebagai masa pemanasan/*burn-in*).

Simulasi ini menguji dua "mesin penjelajah" (*proposal distribution*) yang berbeda untuk meniru kurva target **Rayleigh**:

* **Proposal Chi-Square:** Bergerak secara asimetris dan selalu positif, selaras dengan sifat alami skor risiko.
* **Proposal Normal:** Bergerak secara simetris ke kiri dan kanan dari posisi sebelumnya.

| Metode | Rata-Rata (*Mean*) | Keragaman (*Variance*) | Tingkat Penerimaan (*Acceptance Rate*) |
| :--- | :---: | :---: | :---: |
| **Nilai Teoretis Rayleigh** | **5,5424** | **8,3935** | — |
| **MCMC Proposal Chi-Square** | 5,3805 | 8,1944 | 60,33% |
| **MCMC Proposal Normal** | 5,4297 | 7,9787 | 73,78% |

![Diagnostik Konvergensi MCMC](images/07_mcmc_diagnostik.png)

Dari grafik diagnostik di atas, terlihat bahwa baik *trace plot* (kestabilan rantai iterasi), histogram kerapatan peluang, maupun garis *QQ-plot* dari kedua proposal berhasil mengikuti kurva teoretis target dengan baik. Proposal Chi-Square sedikit lebih efisien dalam menjelajahi ruang sampel dibandingkan Proposal Normal yang tingkat penerimaannya cukup tinggi (73,78%).

---

## 🧪 Babak 3: Menguji Ketahanan Fakta (*Resampling*)

Apakah hubungan negatif antara bermain ponsel sebelum tidur dan kualitas tidur benar-benar nyata, atau hanya kebetulan pada sampel data ini? Untuk membuktikannya tanpa bergantung pada asumsi statistik yang kaku, dilakukan uji acak ulang data (*resampling*):

### 1. *Bootstrap* (5.000 Kali Pengambilan Sampel Ulang) & *Jackknife* (*Leave-One-Out*)

Bayangkan data yang ada diacak dan ditarik ulang sebanyak **5.000 kali** untuk melihat seberapa stabil angka yang dihasilkan:

* **Korelasi *Doomscrolling* vs Kualitas Tidur:** Bernilai **-0,3306**. Dengan *Bootstrap*, selang kepercayaan 95% berada di rentang **[-0,3634; -0,2975]** dengan bias mendekati nol (**-0,0000275**).
* **Validasi Silang *Jackknife*:** Menghasilkan selang kepercayaan yang nyaris identik, yakni **[-0,3633; -0,2980]** dengan *standard error* **0,0167**.
* Karena seluruh rentang selang kepercayaan berada di bawah angka nol, **kebiasaan *doomscrolling* terbukti secara statistik memperburuk kualitas tidur Gen Z.**

![Distribusi Bootstrap Korelasi](images/08_bootstrap_korelasi.png)

### 2. Uji Prediksi Sederhana (*10-Fold Cross-Validation*)

Bagaimana jika tingkat stres dicoba ditebak hanya bermodalkan dua informasi (*durasi ponsel sebelum tidur* dan *lama tidur*) menggunakan empat bentuk kurva regresi?

![Perbandingan Galat Prediksi 10-Fold CV](images/09_cv_perbandingan_model.png)

Model **Linier** keluar sebagai yang terbaik di antara keempatnya dengan galat kuadrat rata-rata (**CV MSE**) sebesar **7,3279** (**RMSE = 2,7070**). Namun, meleset sekitar 2,7 poin pada skala stres 1–10 menandakan bahwa dua variabel saja belum cukup untuk menjelaskan kerumitan *burnout*. Diperlukan algoritma yang mampu membaca seluruh gaya hidup secara bersamaan.

---

## 🤖 Babak 4: Detektif Pemicu *Burnout* (*Random Forest*)

Model **Random Forest** (gabungan 500 pohon keputusan) dilatih untuk menebak apakah seorang Gen Z masuk kategori **Risiko Tinggi** atau **Risiko Rendah**. Agar pengujian berlangsung jujur tanpa "contekan", variabel pembentuk target (`stress_level`, `sleep_quality_score`, dan `burnout_index`) sengaja disingkirkan dari fitur prediksi. Hasilnya diuji pada **558 data baru** yang belum pernah dilihat model sebelumnya:

![Ketepatan Prediksi Random Forest](images/11_rf_confusion_matrix.png)

* 🎯 **Akurasi & Balanced Accuracy:** **92,83%** (hanya meleset 40 dari 558 orang)
* 🎯 **Precision (Risiko Tinggi):** **93,45%**
* 🎯 **Recall (Risiko Tinggi):** **92,11%**
* 🎯 **F1-Score:** **92,78%**

Lalu, faktor apa yang paling menentukan tebakan model tersebut?

![Faktor Penentu Risiko Burnout](images/10_rf_feature_importance.png)

Grafik di atas membongkar pemicu utama *burnout* secara telak:

1. **Skor Kelelahan Mental (*Mental Fatigue*)** dan **Total Durasi Layar Harian (*Daily Screen Time*)** mendominasi jauh di puncak.
2. **Kebiasaan Memakai Ponsel Sebelum Tidur (*Doomscrolling*)** menyusul di peringkat ketiga.
3. Sebaliknya, faktor demografi (usia, gender, pekerjaan) dan konsumsi kafein berada di urutan bawah.

---

## 🎭 Babak 5: Dua Wajah Gen Z di Era Layar (*Clustering*)

Pada tahap terakhir, algoritma pengelompokan tanpa pengawasan (**K-Means** dan **K-Medoids**) digunakan untuk memetakan tipe persona gaya hidup digital Gen Z. Evaluasi *Silhouette Score* menunjukkan bahwa **2 kelompok (`k = 2`)** adalah pembagian paling tajam dan alami, dengan K-Means (**0,2887**) sedikit mengungguli K-Medoids (**0,2856**).

![Penentuan Jumlah Klaster Optimal](images/12_clustering_silhouette.png)

Ketika kedua kelompok tersebut dibandingkan secara langsung pada profil gaya hidupnya, muncul temuan paling mengejutkan dalam proyek ini:

![Perbandingan Profil Dua Persona Gen Z](images/15_clustering_profil_persona.png)

Data membelah Gen Z menjadi dua persona yang kontras:

| Indikator Gaya Hidup | 🔴 Klaster 1: *High Screen Time & Burnout Risk* (1.453 Orang) | 🟢 Klaster 2: *Controlled Digital & Low Stress* (1.330 Orang) |
| :--- | :---: | :---: |
| **Layar Harian** | **7,50 jam/hari** | **3,26 jam/hari** |
| **HP Sebelum Tidur** | **65,2 menit** | **55,2 menit** |
| **Durasi Tidur** | 6,47 jam/malam | 6,54 jam/malam |
| **Konsumsi Kafein** | 2,04 cangkir/hari | 2,02 cangkir/hari |
| **Kualitas Tidur (1–10)** | **4,98** (Buruk) | **7,63** (Baik) |
| **Tingkat Stres (1–10)** | **9,25** (Sangat Tinggi) | **4,54** (Rendah) |

*(Visualisasi pemisahan kedua klaster pada ruang 2D PCA juga menunjukkan pemisahan yang rapi dengan merangkum 62,5% total keragaman data — dapat dilihat pada [grafik PCA K-Means](images/13_clustering_pca_kmeans.png) dan [grafik PCA K-Medoids](images/14_clustering_pca_kmedoids.png).)*

---

## 💡 Kesimpulan Utama: Bukan Kopi, Bukan Pula Sekadar Jam Tidur

Rangkaian analisis dari statistika klasik hingga *machine learning* mengerucut pada satu kesimpulan kuat:

> **Durasi tidur dan konsumsi kopi kedua kelompok ternyata nyaris identik (~6,5 jam tidur dan ~2 cangkir kopi per hari). Pembeda sesungguhnya antara Gen Z yang terjebak *burnout* dan yang tetap bugar adalah total beban layar harian (>7 jam) serta durasi *doomscrolling* sebelum tidur (>65 menit).**

Menambah jam tidur atau mengurangi kopi tidak akan banyak menolong jika otak terus dibanjiri paparan layar sepanjang hari hingga detik-detik terakhir sebelum terlelap. Menerapkan *"digital sunset"* (berhenti menatap layar 30–60 menit sebelum tidur) dan memangkas *screen time* harian adalah langkah paling efektif untuk memulihkan kualitas tidur dan menekan risiko *burnout*.

---
