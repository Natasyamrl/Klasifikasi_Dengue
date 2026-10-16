# KLASIFIKASI PENYAKIT DENGUE BERBASIS CATBOOST DENGAN OPTIMASI BAYESIAN DAN EXPLAINABLE AI DI KOTA SURABAYA

**Deskripsi Penelitian**
Penelitian ini bertujuan mengembangkan model klasifikasi multiclass tingkat keparahan penyakit dengue berdasarkan data klinis pasien di Kota Surabaya. Tiga kelas target adalah Dengue Fever (DF), Dengue Hemorrhagic Fever (DHF), dan Dengue Shock Syndrome (DSS). CatBoost digunakan sebagai algoritma utama; Bayesian Optimization melalui Tree-structured Parzen Estimator (TPE) dan Gaussian Process (GP) direncanakan untuk optimasi hyperparameter; SHAP digunakan untuk menjelaskan kontribusi fitur terhadap prediksi. Model terpilih direncanakan diimplementasikan dalam aplikasi web berbasis Streamlit.

**Rumusan masalah**
1. Bagaimana menerapkan CatBoost dengan optimasi Bayesian untuk klasifikasi penyakit dengue berdasarkan data klinis pasien?
2. Bagaimana perbandingan performa CatBoost sebelum dan sesudah optimasi?
3. Bagaimana mengimplementasikan model hasil optimasi dan interpretasi SHAP ke dalam aplikasi web?
**Tujuan**: membangun model klasifikasi, mengevaluasi dampak optimasi, dan menghadirkan hasil prediksi yang dapat diinterpretasikan.
**Batasan:** rencana sumber data berasal dari satu institusi, RSUD Haji Provinsi Jawa Timur; hasilnya tidak serta-merta mewakili seluruh penduduk Surabaya.

**Studi Literatur**
Berdasarkan kajian terhadap lima penelitian terdahulu, penerapan machine learning dalam klasifikasi penyakit dengue telah menunjukkan hasil yang menjanjikan. Namun, masih terdapat peluang pengembangan pada aspek metode klasifikasi, optimasi hyperparameter, interpretabilitas model, serta penerapannya pada data klinis pasien di Indonesia. Penelitian Dewi et al. (2026) berfokus pada prediksi kasus dengue dan kluster risiko wilayah di Indonesia, sedangkan Tuhin et al. (2025) mengembangkan model deteksi dengue berbasis data hematologi dengan klasifikasi biner. Sementara itu, Saleh et al. (2025) telah memanfaatkan data rekam medis rumah sakit di Indonesia, tetapi belum mengintegrasikan CatBoost dengan Bayesian Optimization dan Explainable AI. Dari aspek metodologis, Mandala et al. (2025) membuktikan potensi kombinasi CatBoost dan Bayesian Optimization pada klasifikasi penyakit kanker payudara. Madewell et al. (2025) juga menunjukkan kemampuan CatBoost dan SHAP dalam memprediksi dengue berat dengan AUC-ROC sebesar 97,1%. Namun, penelitian tersebut menggunakan target klasifikasi dan karakteristik populasi yang berbeda dari penelitian yang diusulkan. Berdasarkan kesenjangan tersebut, penelitian ini mengusulkan pengembangan model klasifikasi multiclass penyakit dengue menggunakan CatBoost dengan optimasi Bayesian dan Explainable AI berbasis SHAP pada data klinis pasien di Kota Surabaya.

**Kontribusi Penelitian yang Diusulkan**
- Mengembangkan klasifikasi multiclass dengue dengan tiga kategori, yaitu Dengue Fever (DF), Dengue Hemorrhagic Fever (DHF), dan Dengue Shock Syndrome (DSS).
- Membandingkan performa CatBoost default dengan CatBoost hasil optimasi Bayesian menggunakan pendekatan Tree-Structured Parzen Estimator (TPE) dan Gaussian Process (GP).
- Mengintegrasikan SHAP untuk mengidentifikasi kontribusi fitur secara global dan lokal terhadap hasil klasifikasi.
- Menggunakan data klinis pasien rumah sakit di Kota Surabaya sebagai konteks penerapan dan evaluasi model.
- Mengimplementasikan model hasil optimasi beserta interpretasinya ke dalam aplikasi berbasis web.

| Komponen | Metrik / keluaran | Fungsi |
|:--|:--|:--|
| Kesalahan klasifikasi | Confusion Matrix 3×3 | Melihat salah prediksi antar DF, DHF, DSS. |
| Performa keseluruhan | Accuracy | Proporsi prediksi benar. |
| Performa per kelas | Precision, Recall, F1-score | Menilai tiap kelas, termasuk DSS. |
| Ringkasan multiclass | Macro dan weighted average | Menilai keseimbangan kinerja antarkelas. |
| Diskriminasi kelas | Multiclass ROC-AUC | Analisis tambahan jika label dan probabilitas memenuhi syarat. |

**LINK PROPOSAL**
https://1drv.ms/w/c/9150d90884d504fd/IQC185nvWrSgQpRJfa1YXOr-AWgsYmwLjUEpxOn28rbdBDo
