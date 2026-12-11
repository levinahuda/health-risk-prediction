# Experiments
Dokumentasi ini berisi tahapan eksperimen yang dilakukan pada project Health Risk Prediction. Eksperimen dilakukan berdasarkan 1.000 sampel data tanda vital, dengan 800 sampel data training dan 200 sampel data testing yang dipisahkan sejak awal.

## 1. Baseline Model Comparison
Pengujian awal dilakukan menggunakan tujuh model dengan konfigurasi preprocessing berupa StandardScaler serta One-Hot Encoding. Evaluasi menggunakan Stratified 5-Fold Cross Validation pada data training, dengan F1-macro sebagai metrik utama. 

Nilai berikut merupakan hasil pada skenario StandardScaler dalam eksperimen scaling.
| Model | F1-macro |
|---|---:|
| LogReg + CatBoost | 0.9742 |
| LogReg + ExtraTrees + CatBoost | 0.9742 |
| SVM | 0.9732 |
| LogReg + Bagging + CatBoost | 0.9682 |
| Logistic Regression | 0.9667 |
| KNN | 0.9554 |
| Decision Tree | 0.8940 |

Enam model teratas menunjukkan hasil yang cukup berdekatan. Sedangkan, Decision Tree memiliki skor paling rendah, sehingga pada eksperimen selanjutnya juga digunakan untuk melihat apakah kelemahan Decision Tree dipengaruhi oleh pilihan preprocessing atau karakteristik model.

## 2. Preprocessing Experiments
Pada tahap ini, beberapa skenario preprocessing diuji untuk melihat pengaruhnya terhadap performa masing-masing model.

### Scaling
Pengujian dilakukan menggunakan StandardScaler, MinMaxScaler, RobustScaler, dan tanpa scaling.

| Model | StandardScaler | Tanpa Scaling |
|---|---:|---:|
| SVM | 0.9732 | 0.8368 |
| KNN | 0.9554 | 0.8869 |

Tanpa scaling, SVM dan KNN mengalami penurunan performa yang cukup besar. Pada kedua model tersebut, StandardScaler memberikan hasil lebih baik dibandingkan tanpa scaling. Logistic Regression juga menunjukkan konvergensi lebih cepat dengan StandardScaler, yaitu 51 iterasi dibandingkan 1.000 iterasi tanpa scaling.

### Encoding

Fitur `Consciousness` diuji menggunakan One-Hot Encoding, Ordinal Encoding ACVPU, Encoding Biner (A/bukan A), dan skenario tanpa fitur `Consciousness`. Hasil antar-encoding relatif berdekatan pada sebagian besar model. Penghapusan fitur `Consciousness` pun hanya memberikan perubahan kecil pada performa beberapa model. Namun, pada LogReg + Bagging + CatBoost, penghapusan fitur ini menyebabkan penurunan F1-macro sebesar 0.0072 dibandingkan One-Hot Encoding.

### Imbalance Handling

Strategi yang diuji pada imbalance handling yaitu:
- Tanpa penanganan
- `class_weight='balanced'`
- Random oversampling

Distribusi kelas pada dataset relatif seimbang, dengan rasio kelas terbanyak terhadap tersedikit sebesar 1.91 : 1. Karena itu, penanganan imbalance tidak memberikan peningkatan skor yang konsisten. Performa Logistic Regression dan KNN justru turun di beberapa skenario, sementara Decision Tree sedikit terbantu dengan penggunaan class weight, dengan peningkatan F1-macro dari 0.8940 menjadi 0.9041.

### Learning Curve

Jumlah data training diuji secara bertahap, mulai dari 64 hingga 640 sampel per fold, untuk melihat pengaruh jumlah data terhadap performa dan kestabilan model.

Temuan utama yang didapatkan:
- Decision Tree terindikasi mengalami overfitting, terlihat dari F1-macro training yang mencapai 1.000 namun skor validasi hanya 0.894 pada ukuran training terbesar.
- Logistic Regression dan SVM memiliki gap training-validation yang lebih kecil.
- Beberapa model teratas menunjukkan kestabilan performa pada ukuran training yang lebih besar.

Hasil learning curve mengindikasikan Decision Tree mengalami overfitting. Regularisasi lebih lanjut berpotensi membantu mengurangi gap antara performa training dan validasi. Sementara itu, beberapa model teratas menunjukkan performa validasi yang mulai stabil saat jumlah data training bertambah.

## 3. Best Setup Selection

Hasil scaling, encoding, dan imbalance handling kemudian dikombinasikan untuk mendapatkan konfigurasi awal terbaik bagi masing-masing model sebelum ke tahap tuning.

| Model | Setup Terpilih | F1-macro |
|---|---|---:|
| Logistic Regression | StandardScaler + Ordinal ACVPU + No Handling | 0.9678 |
| SVM | StandardScaler + One-Hot + Oversampling | 0.9743 |
| KNN | StandardScaler + No Consciousness + No Handling | 0.9575 |
| Decision Tree | StandardScaler + One-Hot + Class Weight Balanced | 0.9041 |
| LogReg + Bagging + CatBoost | StandardScaler + Ordinal ACVPU + No Handling | 0.9687 |
| LogReg + CatBoost | StandardScaler + One-Hot + Oversampling | 0.9747 |
| LogReg + ExtraTrees + CatBoost | MinMaxScaler + One-Hot + No Handling | 0.9764 |

Hasilnya menunjukkan bahwa konfigurasi terbaik berbeda pada setiap model. Tidak ada satu setup yang unggul untuk seluruh model sekaligus. Konfigurasi terbaik dari masing-masing eksperimen scaling, encoding, dan imbalance handling selanjutnya digabungkan dan dievaluasi menggunakan Stratified 5-Fold CV. Hasil kombinasi tersebut dibandingkan dengan baseline dan kandidat terbaik dari eksperimen tunggal untuk menentukan setup yang digunakan pada tahap tuning.

## 4. Hyperparameter Tuning

GridSearchCV dengan Stratified 5-Fold Cross Validation digunakan untuk mencari parameter yang lebih optimal berdasarkan setup terpilih.

| Model | Before Tuning | After Tuning |
|---|---:|---:|
| LogReg + ExtraTrees + CatBoost | 0.9764 | 0.9775 |
| SVM | 0.9743 | 0.9775 |
| LogReg + CatBoost | 0.9747 | 0.9754 |
| LogReg + Bagging + CatBoost | 0.9687 | 0.9727 |
| Logistic Regression | 0.9678 | 0.9709 |
| KNN | 0.9575 | 0.9657 |
| Decision Tree | 0.9041 | 0.9104 |

Seluruh model mengalami peningkatan F1-macro setelah proses tuning, dengan peningkatan terbesar diperoleh KNN sebesar 0.0082.

## 5. Final Evaluation
Model hasil tuning dievaluasi menggunakan 5-Fold Out-of-Fold Cross Validation (OOF CV) pada 800 sampel data training. Evaluasi ini digunakan untuk membandingkan performa akhir seluruh model setelah tuning. LogReg + ExtraTrees + CatBoost memperoleh F1-macro tertinggi bersama SVM, yaitu 0.9775. Namun, ensemble LogReg + ExtraTrees + CatBoost memiliki UTR lebih rendah, sehingga dipilih sebagai model terbaik untuk analisis kesalahan lebih lanjut.

Under-Triage Rate (UTR) menunjukkan proporsi sampel yang diprediksi memiliki tingkat risiko lebih rendah dibandingkan label aktual.

| Model | F1-macro | Accuracy | QWK | UTR |
|---|---:|---:|---:|---:|
| LogReg + ExtraTrees + CatBoost | 0.9775 | 0.9762 | 0.9890 | 0.0112 |
| SVM | 0.9775 | 0.9762 | 0.9890 | 0.0150 |
| LogReg + CatBoost | 0.9753 | 0.9738 | 0.9879 | 0.0162 |
| LogReg + Bagging + CatBoost | 0.9726 | 0.9712 | 0.9867 | 0.0175 |
| Logistic Regression | 0.9709 | 0.9700 | 0.9862 | 0.0188 |
| KNN | 0.9657 | 0.9638 | 0.9832 | 0.0250 |
| Decision Tree | 0.9103 | 0.9062 | 0.9532 | 0.0525 |

**Model terbaik yang dianalisis lebih lanjut adalah LogReg + ExtraTrees + CatBoost, dengan hasil:**
- F1-macro: 0.9775
- Accuracy: 0.9762
- Total kesalahan: 19 dari 800 sampel
- Under-triage: 9 kasus
- Over-triage: 10 kasus
- Kesalahan ekstrem: 0

LogReg + ExtraTrees + CatBoost memperoleh F1-macro tertinggi bersama SVM. Seluruh kesalahan prediksi pada model terbaik hanya terjadi pada kelas yang berdekatan. Tidak ditemukan kesalahan ekstrem seperti kesalahan dengan jarak dua tingkat risiko atau lebih.

## 6. NEWS2 Comparison
Dataset yang digunakan memiliki label tingkat risiko yang berbasis NEWS2, sebagaimana dijelaskan pada bagian interpretasi label di notebook. Namun, notebook tidak melakukan perhitungan dan perbandingan langsung antara hasil klasifikasi NEWS2 dengan label dataset. Oleh karena itu, belum terdapat hasil kuantitatif yang dapat digunakan untuk menyimpulkan tingkat kesesuaian aturan NEWS2 dengan label dataset maupun pengaruh O2 Scale 2 terhadap pembentukan label.

## 7. Feature Importance

Permutation Feature Importance digunakan untuk mengukur perubahan performa LogReg + ExtraTrees + CatBoost ketika nilai suatu fitur diacak pada data validasi dalam proses 5-Fold Out-of-Fold Cross Validation. Importance dihitung berdasarkan penurunan F1-macro setelah pengacakan fitur.

| Feature | Importance |
|---|---:|
| Oxygen Saturation | 0.2783 |
| Heart Rate | 0.2132 |
| Systolic BP | 0.1940 |
| Respiratory Rate | 0.1871 |
| Temperature | 0.1501 |
| On Oxygen | 0.0265 |
| O2 Scale | 0.0086 |
| Consciousness | 0.0049 |

Oxygen Saturation memiliki nilai importance tertinggi, diikuti Heart Rate, Systolic BP, Respiratory Rate, dan Temperature.

Hasil ini menunjukkan tingkat ketergantungan model terhadap informasi pada suatu fitur dalam dataset yang digunakan, bukan hubungan sebab-akibat atau pengaruh klinis secara langsung. Analisis feature importance dilakukan setelah evaluasi model dan tidak digunakan untuk memilih atau mengubah konfigurasi model.

## Limitations

Dataset hanya memuat tanda vital dan label tingkat risiko, bukan diagnosis klinis terkonfirmasi. Karena dataset disebut berbasis NEWS2, model berpotensi mempelajari pola pembentukan label yang berkaitan dengan aturan penilaian tersebut. Performa tinggi model belum dapat dianggap sebagai kemampuan diagnosis medis maupun prediksi kondisi pasien secara menyeluruh di dunia nyata.

Selain itu, evaluasi akhir pada notebook menggunakan 5-Fold Out-of-Fold Cross Validation pada data training. Data testing sebanyak 200 sampel telah dipisahkan sejak awal, tetapi belum digunakan dalam evaluasi akhir yang terdokumentasi. Oleh karena itu, hasil eksperimen ini belum menunjukkan performa generalisasi model pada testing set yang terpisah.
