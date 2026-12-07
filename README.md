# Final Project Kelompok 4: Health Risk Prediction (Anonymized Real Data)

# 1. Overview
Project ini menggunakan Machine Learning untuk mengklasifikasikan tingkat risiko kesehatan pasien berdasarkan data tanda vital. Model akan memprediksi empat kategori risiko, yaitu Normal, Low, Medium, dan High.

Project berfokus pada perbandingan performa beberapa model klasifikasi serta pengaruh metode evaluasi terhadap hasil dan konsistensi peringkat model. Selain itu, project ini menganalisis apakah model dengan performa terbaik tetap sama ketika skema validasi dan metrik evaluasi yang digunakan berbeda.

## 2. Latar Belakang
Data tanda vital seperti *respiratory rate*, *oxygen saturation*, *systolic blood pressure*, *heart rate*, *temperature*, dan *consciousness level* dapat digunakan untuk menilai kondisi pasien serta mengidentifikasi potensi risiko kesehatan. Klasifikasi tingkat risiko kesehatan dapat dirumuskan sebagai permasalahan supervised learning. Dalam project ini, Machine Learning digunakan untuk mengklasifikasikan pasien ke dalam empat tingkat risiko, yaitu *Normal*, *Low*, *Medium*, dan *High*.

Namun, performa model tidak hanya bergantung pada algoritma yang digunakan, tetapi juga pada skema validasi dan metrik evaluasi. Oleh karena itu, project ini berfokus pada perbandingan model dan analisis konsistensi hasil evaluasi.

## 3. Dataset
[Dataset](https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data) yang digunakan dalam project ini adalah **Health Risk Prediction (Anonymized Real Data)** yang tersedia di Kaggle.

### Deskripsi Dataset
| Informasi | Keterangan |
|---|---|
| Source | Kaggle |
| Number of Samples | 1,000 |
| Number of Columns | 10 |
| Predictor Features | 8 |
| Target Variable | `Risk_Level` |
| Classification Type | Multiclass Classification |
| Number of Classes | 4 |

### Fitur
| Fitur | Deskripsi |
|---|---|
| `Respiratory_Rate` | Laju pernapasan (kali per menit) |
| `Oxygen_Saturation` | Saturasi oksigen (%) |
| `O2_Scale` | Skala penilaian oksigen |
| `Systolic_BP` | Tekanan darah sistolik (mmHg) |
| `Heart_Rate` | Denyut jantung (kali per menit) |
| `Temperature` | Suhu tubuh (°C) |
| `Consciousness` | Tingkat kesadaran |
| `On_Oxygen` | Status penggunaan oksigen tambahan |

Fitur `Patient_ID` merupakan identifier sehingga tidak digunakan sebagai predictor feature dalam proses training model.

### Target Variable
Target variable yang digunakan adalah `Risk_Level`, yang terdiri dari empat kelas risiko kesehatan:
| Class | Risk Level |
|---|---|
| `Normal` | Normal |
| `Low` | Low |
| `Medium` | Medium |
| `High` | High |

Distribusi kelas pada dataset relatif seimbang, dengan rasio kelas terbanyak dan tersedikit sekitar 1.91 : 1.

## 5. Model Machine Learning
Model dan konfigurasi yang direncanakan untuk dibandingkan dalam project ini yaitu:
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Logistic Regression + CatBoost
6. Logistic Regression + Bagging Tree + CatBoost
7. Logistic Regression + ExtraTrees + CatBoost

## 6. Metodologi
Project dilakukan melalui beberapa tahapan berikut.
1. **Exploratory Data Analysis (EDA)** untuk memahami karakteristik dataset, distribusi kelas, dan hubungan antarfitur.
2. **Data Preprocessing** untuk menyiapkan data sebelum training, termasuk encoding dan scaling jika diperlukan. Preprocessing yang membutuhkan proses fitting akan dilakukan menggunakan training data untuk menghindari data leakage.
3. **Data Splitting** menggunakan rasio 80:20 untuk training dan testing.
4. **Model Training** menggunakan beberapa algoritma klasifikasi.
5. **Model Evaluation** dengan berbagai validation scheme dan evaluation metrics.
6. **Hyperparameter Tuning** untuk mencari konfigurasi model yang lebih optimal.
7. **Result Analysis** untuk membandingkan performa, konsistensi ranking, dan pola kesalahan model.
   
## 7. Skenario Eksperimen
Project ini mencakup beberapa skenario eksperimen.

### 7.1 Baseline
- Menguji model menggunakan parameter default.
- Menggunakan seluruh predictor features yang tersedia.
- Menggunakan F1-macro sebagai metrik utama.

### 7.2 Perbandingan Skema Validasi
Membandingkan performa dan kestabilan model menggunakan beberapa skema validasi:
- Holdout
- K-Fold Cross Validation
- Stratified K-Fold Cross Validation
- Repeated Stratified K-Fold Cross Validation

### 7.3 Perbandingan Metrik Evaluasi
Membandingkan hasil evaluasi model menggunakan beberapa metrik untuk menganalisis apakah model dengan peringkat terbaik tetap sama ketika metrik evaluasi diubah. Metrik yang digunakan pada skenario ini yaitu:
- F1-macro
- Accuracy
- Precision
- Recall
- QWK
- Under-triage rate 
- ROC-AUC
- PR-AUC

### 7.4 Hyperparameter Tuning

- Melakukan hyperparameter tuning menggunakan GridSearchCV.
- Menentukan parameter terbaik berdasarkan hasil validasi pada training data.
- Membandingkan performa model setelah tuning dengan hasil baseline.
- Menggunakan testing data secara terpisah untuk final evaluation.

## 8. Perbandingan dengan NEWS2

NEWS2 (National Early Warning Score 2) digunakan sebagai non-Machine Learning reference untuk dibandingkan dengan hasil model klasifikasi. project ini akan menganalisis hubungan antara label `Risk_Level` pada dataset dan kategori risiko yang dihasilkan berdasarkan aturan NEWS2.

Pemeriksaan awal menunjukkan bahwa label pada dataset memiliki hubungan yang sangat kuat dengan aturan skor NEWS2. Oleh karena itu, NEWS2 digunakan sebagai pembanding untuk membantu interpretasi hasil eksperimen.

Performa model yang tinggi tidak secara langsung menunjukkan kemampuan memprediksi kondisi klinis pasien, karena model mungkin hanya mempelajari kembali aturan yang digunakan untuk membentuk label dataset.

## 9. Tools dan Library
- Python
- Google Colab
- pandas
- NumPy
- scikit-learn
- CatBoost
- Matplotlib
- Seaborn

## 10. How to Run
1. Download dataset dari Kaggle melalui link yang tersedia pada bagian Referensi.
2. Open project notebook menggunakan Google Colab atau Jupyter Notebook.
3. Install library yang diperlukan.
4. Sesuaikan dataset path pada notebook.
5. Run notebook cells secara berurutan.

## 12. Referensi
Health Risk Prediction (Anonymized Real Data). Kaggle.  
https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data
