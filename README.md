# KLASIFIKASI PENYAKIT DENGUE BERBASIS CATBOOST DENGAN OPTIMASI BAYESIAN DAN EXPLAINABLE AI DI KOTA SURABAYA
Deskripsi Penelitian
Penelitian ini bertujuan mengembangkan model klasifikasi multiclass tingkat keparahan penyakit dengue berdasarkan data klinis pasien di Kota Surabaya. Tiga kelas target adalah Dengue Fever (DF), Dengue Hemorrhagic Fever (DHF), dan Dengue Shock Syndrome (DSS). CatBoost digunakan sebagai algoritma utama; Bayesian Optimization melalui Tree-structured Parzen Estimator (TPE) dan Gaussian Process (GP) direncanakan untuk optimasi hyperparameter; SHAP digunakan untuk menjelaskan kontribusi fitur terhadap prediksi. Model terpilih direncanakan diimplementasikan dalam aplikasi web berbasis Streamlit.

**Rumusan masalah**
1. Bagaimana menerapkan CatBoost dengan optimasi Bayesian untuk klasifikasi penyakit dengue berdasarkan data klinis pasien?
2. Bagaimana perbandingan performa CatBoost sebelum dan sesudah optimasi?
3. Bagaimana mengimplementasikan model hasil optimasi dan interpretasi SHAP ke dalam aplikasi web?
**Tujuan**: membangun model klasifikasi, mengevaluasi dampak optimasi, dan menghadirkan hasil prediksi yang dapat diinterpretasikan.
**Batasan:** rencana sumber data berasal dari satu institusi, RSUD Haji Provinsi Jawa Timur; hasilnya tidak serta-merta mewakili seluruh penduduk Surabaya.

2. Research Gap dari Penelitian Terdahulu
Kesimpulan gap: belum ada penelitian yang menggabungkan CatBoost + perbandingan strategi Bayesian Optimization (Default/TPE/GP) + SHAP, pada data rekam medis rumah sakit rujukan Indonesia dengan penanganan missing value dan ketidakseimbangan kelas yang sesuai karakteristik data nyata (bukan data publik yang sudah bersih).

| Komponen | Metrik / keluaran | Fungsi |
|:--|:--|:--|
| Kesalahan klasifikasi | Confusion Matrix 3×3 | Melihat salah prediksi antar DF, DHF, DSS. |
| Performa keseluruhan | Accuracy | Proporsi prediksi benar. |
| Performa per kelas | Precision, Recall, F1-score | Menilai tiap kelas, termasuk DSS. |
| Ringkasan multiclass | Macro dan weighted average | Menilai keseimbangan kinerja antarkelas. |
| Diskriminasi kelas | Multiclass ROC-AUC | Analisis tambahan jika label dan probabilitas memenuhi syarat. |

