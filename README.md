# Final Project Kelompok 4: Health Risk Prediction (Anonymized Real Data)
Project ini menggunakan Machine Learning untuk mengklasifikasikan tingkat risiko kesehatan pasien berdasarkan data tanda vital. Kami membandingkan beberapa model klasifikasi dan melakukan eksperimen untuk melihat pengaruh preprocessing serta hyperparameter terhadap hasil prediksi. 

Klasifikasi dilakukan ke dalam empat tingkat risiko, yaitu Normal, Low, Medium, dan High.

## Overview
Project ini tidak hanya membandingkan skor antar-model, tetapi juga menguji beberapa konfigurasi preprocessing, melakukan hyperparameter tuning, dan menganalisis hasil prediksi menggunakan 5-Fold Out-of-Fold Cross-Validation pada data training. Informasi tentang NEWS2 digunakan sebagai konteks untuk memahami label tingkat risiko pada dataset.

## Dataset
[Dataset](https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data) yang digunakan adalah **Health Risk Prediction (Anonymized Real Data)** dari Kaggle.
| Informasi | Keterangan |
|---|---|
| Total Samples | 1,000 |
| Total Columns | 10 |
| Predictor Features | 8 |
| Target Variable | `Risk_Level` |
| Learning Type | Supervised Learning |
| Task | Multiclass Classification |
| Classes | 4 |

### Fitur Dataset
| Fitur | Deskripsi |
|---|---|
| `Respiratory_Rate` | Laju pernapasan (kali per menit) |
| `Oxygen_Saturation` | Saturasi oksigen (%) |
| `O2_Scale` | Skala penilaian saturasi oksigen |
| `Systolic_BP` | Tekanan darah sistolik (mmHg) |
| `Heart_Rate` | Denyut jantung (kali per menit) |
| `Temperature` | Suhu tubuh (°C) |
| `Consciousness` | Tingkat kesadaran |
| `On_Oxygen` | Status penggunaan oksigen tambahan |

Fitur `Patient_ID` merupakan identifier sehingga tidak digunakan sebagai predictor feature.

## Models and Experiments
Model atau konfigurasi yang dibandingkan yaitu:
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Logistic Regression + CatBoost
6. Logistic Regression + Bagging Tree + CatBoost
7. Logistic Regression + ExtraTrees + CatBoost

Eksperimen dilakukan melalui beberapa tahap, yaitu:
1. Baseline Comparison
2. Preprocessing Experiments
3. Learning Curve
4. Best Setup Selection
5. Hyperparameter Tuning
6. Final Evaluation
7. NEWS2 Comparison
8. Feature Importance
   
## Results
Pada baseline dengan Stratified 5-Fold Cross-Validation pada data training, Logistic Regression + CatBoost dan Logistic Regression + ExtraTrees + CatBoost memperoleh F1-macro tertinggi sebesar 0.9742, sementara SVM berada cukup dekat dengan nilai 0.9732.

Setelah preprocessing selection dan hyperparameter tuning, seluruh model dievaluasi menggunakan 5-Fold Out-of-Fold (OOF) Cross-Validation pada 800 sampel data training. Logistic Regression + ExtraTrees + CatBoost dan SVM memperoleh F1-macro tertinggi yang sama, yaitu 0.9775. Namun, Logistic Regression + ExtraTrees + CatBoost dipilih sebagai model terbaik karena memiliki Under-Triage Rate (UTR) yang lebih rendah.

| Metrik | LogReg + ExtraTrees + CatBoost |
| --- | --- |
|F1-macro|0.9775|
|Accuracy|0.9762
|QWK|0.9890|
|Under-Triage Rate|0.0112|

Dari 800 sampel data training, terdapat 19 kesalahan prediksi, terdiri dari 9 under-triage dan 10 over-triage. Seluruh kesalahan prediksi terjadi pada kelas yang berdekatan, tanpa ditemukan kesalahan ekstrem dengan jarak dua tingkat risiko atau lebih.

Eksperimen juga menunjukkan bahwa scaling berpengaruh besar terhadap beberapa model, terutama SVM dan KNN. Sementara itu, penanganan imbalance tidak memberikan peningkatan yang konsisten karena distribusi kelas dataset relatif seimbang.

Pembahasan hasil eksperimen secara lebih rinci tersedia di [Experiments](https://github.com/levinahuda/health-risk-prediction/blob/main/docs/Experiments.md).

## Team Members
|Anggota|NRP|
|---|---|
|Muhammad Zaki Nanda Wahyudi|5054251007|
|Evina Fitriyani|5054251013|
|Muhammad Rafie Safaraz Barus|5054251014|
|Levina Zahrathul Huda|5054251033|
|Rayhan Lutfi Hakim|5054251043|

## References
Health Risk Prediction (Anonymized Real Data). Kaggle.  
https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data
