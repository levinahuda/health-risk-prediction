# Final Project Kelompok 4: Health Risk Prediction (Anonymized Real Data)

# 1. Overview
Project ini menggunakan Machine Learning untuk mengklasifikasikan tingkat risiko kesehatan pasien berdasarkan data tanda vital. Model akan memprediksi empat kategori risiko, yaitu Normal, Low, Medium, dan High.

Project berfokus pada perbandingan performa beberapa model klasifikasi serta pengaruh metode evaluasi terhadap hasil dan konsistensi peringkat model. Selain itu, project ini menganalisis apakah model dengan performa terbaik tetap sama ketika skema validasi dan metrik evaluasi yang digunakan berbeda.

## 2. Anggota Kelompok
|Anggota|NRP|
|---|---|
|Muhammad Zaki Nanda Wahyudi|5054251007|
|Evina Fitriyani|5054251013|
|Muhammad Rafie Safaraz Barus|5054251014|
|Levina Zahrathul Huda|5054251033|
|Rayhan Lutfi Hakim|5054251043|

## 2. Dataset
[Dataset](https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data) yang digunakan dalam project ini adalah **Health Risk Prediction (Anonymized Real Data)** yang tersedia di Kaggle.
| Informasi | Keterangan |
|---|---|
| Source | Kaggle |
| Number of Samples | 1,000 |
| Number of Columns | 10 |
| Predictor Features | 8 |
| Target Variable | `Risk_Level` |
| Classification Type | Multiclass Classification |
| Number of Classes | 4 |

### Fitur Dataset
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

### Target classes
Target variable yang digunakan adalah `Risk_Level`, yang terdiri dari empat kelas risiko kesehatan.
| Class | Risk Level |
|---|---|
| `Normal` | Normal |
| `Low` | Low |
| `Medium` | Medium |
| `High` | High |

Distribusi kelas pada dataset relatif seimbang, dengan rasio kelas terbanyak dan tersedikit sekitar 1.91 : 1.

## 3. Model Machine Learning
Model dan konfigurasi yang direncanakan untuk dibandingkan yaitu:
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Logistic Regression + CatBoost
6. Logistic Regression + Bagging Tree + CatBoost
7. Logistic Regression + ExtraTrees + CatBoost

## 4. Metodologi
Project dilakukan melalui beberapa tahapan berikut.
1. Dataset Loading
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Stratified Train-Test Split
5. Model Implementation
6. Experimental Evaluation
7. Hyperparameter Tuning
8. Error Analysis
9. Feature Importance Analysis
10. Final Model Evaluation

Pembagian data menggunakan rasio 80:20 secara stratified. Eksperimen pengembangan model menggunakan data latih dengan Stratified 5-Fold Cross Validation.
   
## 5. Skenario Eksperimen
Project ini mencakup beberapa skenario eksperimen.

### 5.1 Baseline
- Menguji model menggunakan parameter default.
- Menggunakan seluruh predictor features yang tersedia.
- Menggunakan F1-macro sebagai metrik utama.

### 5.2 Perbandingan Skema Validasi
Membandingkan performa dan kestabilan model menggunakan beberapa skema validasi:
- Holdout
- K-Fold Cross Validation
- Stratified K-Fold Cross Validation
- Repeated Stratified K-Fold Cross Validation

### 5.3 Perbandingan Metrik Evaluasi
Membandingkan hasil evaluasi model menggunakan beberapa metrik untuk menganalisis apakah model dengan peringkat terbaik tetap sama ketika metrik evaluasi diubah. Metrik yang digunakan pada skenario ini yaitu:
- F1-macro
- Accuracy
- Precision
- Recall
- QWK
- Under-triage rate 
- ROC-AUC
- PR-AUC

### 5.4 Hyperparameter Tuning

- Melakukan hyperparameter tuning menggunakan GridSearchCV.
- Menentukan parameter terbaik berdasarkan hasil validasi pada training data.
- Membandingkan performa model setelah tuning dengan hasil baseline.
- Menggunakan testing data secara terpisah untuk final evaluation.

## 6. Perbandingan dengan NEWS2

NEWS2 (National Early Warning Score 2) digunakan sebagai non-Machine Learning reference untuk dibandingkan dengan hasil model klasifikasi. Project ini akan menganalisis hubungan antara label `Risk_Level` pada dataset dan kategori risiko yang dihasilkan berdasarkan aturan NEWS2.

Pemeriksaan awal menunjukkan kecocokan label dataset dengan aturan NEWS2 sebesar 98,7% pada aturan yang diuji. Temuan ini menjadi pertimbangan penting dalam menginterpretasikan hasil model.

Performa model yang tinggi tidak secara langsung menunjukkan kemampuan memprediksi kondisi klinis pasien, karena model mungkin hanya mempelajari kembali aturan yang digunakan untuk membentuk label dataset.

## 7. Tools dan Library
- Python
- Google Colab
- pandas
- NumPy
- scikit-learn
- CatBoost
- Matplotlib
- Seaborn

## 8. Referensi
Health Risk Prediction (Anonymized Real Data). Kaggle.  
https://www.kaggle.com/datasets/ludocielbeckett/health-risk-prediction-anonymized-real-data
