# KLASIFIKASI DENGUE FEVER DAN DENGUE HEMORRHAGIC FEVER MENGGUNAKAN LIGHTGBM DENGAN PERBANDINGAN CLASS WEIGHT DAN SMOTE-NC

**Deskripsi Penelitian**
Penelitian ini bertujuan mengembangkan model klasifikasi penyakit dengue untuk membedakan Dengue Fever (DF) dan Dengue Hemorrhagic Fever (DHF) berdasarkan data klinis pasien. Penelitian menggunakan data rekam medis dari RSUD Dr. Soetomo, Surabaya, dengan periode Januari 2023 hingga November 2024. Algoritma LightGBM digunakan sebagai metode utama klasifikasi, sedangkan Class Weight dan Synthetic Minority Over-sampling Technique for Nominal and Continuous (SMOTE-NC) diterapkan sebagai dua pendekatan untuk menangani ketidakseimbangan kelas. Pengujian dilakukan menggunakan tiga skenario pembagian data, yaitu 70:30, 80:20, dan 90:10, dengan pembagian berdasarkan nomor rekam medis pasien dan pengulangan sebanyak 20 kali. Evaluasi model dilakukan menggunakan Accuracy, F1-Macro, ROC-AUC, Sensitivity, dan Specificity. Selain itu, analisis Feature Importance dan Ablation digunakan untuk mengetahui kontribusi fitur terhadap hasil klasifikasi.

**Rumusan masalah**
1. Bagaimana menerapkan algoritma LightGBM dengan strategi Class Weight dan SMOTE-NC untuk mengklasifikasikan Dengue Fever (DF) dan Dengue Hemorrhagic Fever (DHF) berdasarkan data rekam medis pasien?
2. Bagaimana perbandingan performa model LightGBM menggunakan Class Weight dan SMOTE-NC pada rasio pembagian data 70:30, 80:20, dan 90:10?
**Tujuan**: membangun dan membandingkan model klasifikasi DF dan DHF menggunakan LightGBM dengan strategi Class Weight dan SMOTE-NC, mengevaluasi pengaruh rasio pembagian data, serta mengidentifikasi kontribusi fitur melalui Feature Importance dan analisis Ablation.
**Batasan:** penelitian menggunakan data rekam medis dari satu rumah sakit, yaitu RSUD Dr. Soetomo, Surabaya, pada periode 2 Januari 2023 hingga 28 November 2024. Klasifikasi hanya mencakup dua kelas, yaitu DF dan DHF. Hasil penelitian belum tentu dapat digeneralisasikan pada populasi rumah sakit lain atau kategori dengue lainnya.

**Studi Literatur**
Berdasarkan kajian terhadap lima penelitian terdahulu, penerapan machine learning dalam klasifikasi penyakit dengue telah menunjukkan hasil yang menjanjikan. Namun, masih terdapat peluang pengembangan pada aspek metode klasifikasi, optimasi hyperparameter, interpretabilitas model, serta penerapannya pada data klinis pasien di Indonesia. Penelitian Dewi et al. (2026) berfokus pada prediksi kasus dengue dan kluster risiko wilayah di Indonesia, sedangkan Tuhin et al. (2025) mengembangkan model deteksi dengue berbasis data hematologi dengan klasifikasi biner. Sementara itu, Saleh et al. (2025) telah memanfaatkan data rekam medis rumah sakit di Indonesia, tetapi belum mengintegrasikan CatBoost dengan Bayesian Optimization dan Explainable AI. Dari aspek metodologis, Mandala et al. (2025) membuktikan potensi kombinasi CatBoost dan Bayesian Optimization pada klasifikasi penyakit kanker payudara. Madewell et al. (2025) juga menunjukkan kemampuan CatBoost dan SHAP dalam memprediksi dengue berat dengan AUC-ROC sebesar 97,1%. Namun, penelitian tersebut menggunakan target klasifikasi dan karakteristik populasi yang berbeda dari penelitian yang diusulkan. Berdasarkan kesenjangan tersebut, penelitian ini mengusulkan pengembangan model klasifikasi multiclass penyakit dengue menggunakan CatBoost dengan optimasi Bayesian dan Explainable AI berbasis SHAP pada data klinis pasien di Kota Surabaya.

**Kontribusi Penelitian yang Diusulkan**
- Mengembangkan model klasifikasi penyakit dengue untuk membedakan Dengue Fever (DF) dan Dengue Hemorrhagic Fever (DHF) menggunakan algoritma LightGBM.
- Membandingkan dua strategi penanganan ketidakseimbangan kelas, yaitu Class Weight dan SMOTE-NC.
- Mengevaluasi performa model menggunakan tiga skenario pembagian data, yaitu 70:30, 80:20, dan 90:10 dengan 20 kali pengulangan.
- Menerapkan pembagian data berdasarkan nomor rekam medis pasien untuk menghindari kebocoran data antar kelompok pelatihan dan pengujian.
- Mengidentifikasi kontribusi fitur melalui Feature Importance dan analisis Ablation.
- Memberikan gambaran mengenai keterbatasan informasi klinis dan pengaruh pola pencatatan pada data rekam medis dalam proses klasifikasi dengue.

| Komponen | Metrik / keluaran | Fungsi |
|:--|:--|:--|
| Kesalahan klasifikasi | Confusion Matrix  | Melihat salah prediksi antar DF dan DHF|
| Performa keseluruhan | Accuracy | Proporsi prediksi benar. |
| Performa per kelas | Precision, Recall, F1-score | Menilai tiap kelas|
| Ringkasan multiclass | Macro dan weighted average | Menilai keseimbangan kinerja antarkelas. |
| Diskriminasi kelas | ROC-AUC | Analisis tambahan jika label dan probabilitas memenuhi syarat. |

**PPT RISET INFORMATIKA**
https://canva.link/vx3tsm80ru5caq6
