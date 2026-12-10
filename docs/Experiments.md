# Experiments
Dokumentasi ini berisi tahapan eksperimen yang dilakukan pada project Health Risk Prediction. Eksperimen dilakukan berdasarkan 1.000 sampel data tanda vital, mulai dari baseline hingga evaluasi akhir.

## 1. Baseline Model Comparison
Pengujian awal dilakukan menggunakan tujuh model dengan konfigurasi baseline dan preprocessing awal berupa StandardScaler serta One-Hot Encoding. Evaluasi menggunakan Stratified 5-Fold Cross Validation pada data training, dengan F1-macro sebagai metrik utama.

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

Fitur `Consciousness` diuji menggunakan One-Hot Encoding, Ordinal Encoding ACVPU, Encoding Biner (A/bukan A), dan skenario tanpa fitur `Consciousness`. Hasil antar-encoding relatif berdekatan. Penghapusan fitur `Consciousness` pun hanya memberikan perubahan kecil pada performa beberapa model, menandakan bahwa kontribusi tambahan fitur ini tergolong kecil pada dataset ini.

### Imbalance Handling

Strategi yang diuji pada imbalance handling yaitu:
- Tanpa penanganan
- `class_weight='balanced'`
- Random oversampling

Distribusi kelas pada dataset relatif seimbang, dengan rasio kelas terbanyak terhadap tersedikit sebesar 1.91 : 1. Karena itu, penanganan imbalance tidak memberikan peningkatan skor yang konsisten. Performa Logistic Regression dan KNN justru turun di beberapa skenario, sementara Decision Tree sedikit terbantu dengan penggunaan class weight.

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
| SVM | StandardScaler + Ordinal ACVPU + Oversampling | 0.9754 |
| KNN | StandardScaler + No Consciousness + No Handling | 0.9575 |
| Decision Tree | StandardScaler + One-Hot + Class Weight Balanced | 0.9041 |
| LogReg + Bagging + CatBoost | RobustScaler + Ordinal ACVPU + Class Weight | 0.9716 |
| LogReg + CatBoost | StandardScaler + One-Hot + Oversampling | 0.9747 |
| LogReg + ExtraTrees + CatBoost | MinMaxScaler + One-Hot + Class Weight | 0.9770 |

Hasilnya menunjukkan bahwa konfigurasi terbaik berbeda pada setiap model. Tidak ada satu setup yang unggul untuk seluruh model sekaligus. Konfigurasi terbaik dari masing-masing eksperimen scaling, encoding, dan imbalance handling selanjutnya digabungkan dan dievaluasi menggunakan Stratified 5-Fold CV. Hasil kombinasi tersebut dibandingkan dengan baseline dan kandidat terbaik dari eksperimen tunggal untuk menentukan setup yang digunakan pada tahap tuning.

## 4. Hyperparameter Tuning

GridSearchCV dengan Stratified 5-Fold Cross Validation digunakan untuk mencari parameter yang lebih optimal berdasarkan setup terpilih.

| Model | Before Tuning | After Tuning |
|---|---:|---:|
| Logistic Regression | 0.9678 | 0.9709 |
| SVM | 0.9754 | 0.9787 |
| KNN | 0.9575 | 0.9657 |
| Decision Tree | 0.9041 | 0.9104 |
| LogReg + Bagging + CatBoost | 0.9716 | 0.9739 |
| LogReg + CatBoost | 0.9747 | 0.9754 |
| LogReg + ExtraTrees + CatBoost | 0.9770 | 0.9791 |

Seluruh model mengalami peningkatan F1-macro setelah proses tuning, dengan peningkatan terbesar diperoleh KNN sebesar 0.0082.

## 5. Final Evaluation

Model hasil tuning dievaluasi pada testing set sebanyak 200 sampel yang dipisahkan sejak awal dan tidak digunakan selama pemilihan preprocessing maupun hyperparameter tuning. Hasil testing digunakan untuk membandingkan performa akhir seluruh model. SVM memperoleh skor tertinggi pada evaluasi ini, meskipun pemilihan model terbaik berdasarkan hasil testing dapat menimbulkan bias seleksi.

Under-Triage Rate (UTR) menunjukkan proporsi sampel yang diprediksi memiliki tingkat risiko lebih rendah dibandingkan label aktual.

| Model | F1-macro | Accuracy | QWK | UTR |
|---|---:|---:|---:|---:|
| SVM | 0.9865 | 0.9850 | 0.9931 | 0.010 |
| NEWS2 | 0.9821 | 0.9800 | 0.9908 | 0.020 |
| LogReg + CatBoost | 0.9696 | 0.9700 | 0.9863 | 0.025 |
| LogReg + Bagging + CatBoost | 0.9608 | 0.9600 | 0.9815 | 0.025 |
| LogReg + ExtraTrees + CatBoost | 0.9519 | 0.9500 | 0.9772 | 0.040 |
| Logistic Regression | 0.9501 | 0.9500 | 0.9770 | 0.035 |
| KNN | 0.9369 | 0.9350 | 0.9704 | 0.055 |
| Decision Tree | 0.9237 | 0.9150 | 0.9608 | 0.035 |

**Model terbaik adalah SVM, dengan hasil:**
- F1-macro: 0.9865
- Accuracy: 0.9850
- Total kesalahan: 3 dari 200 sampel
- Under-triage: 2 kasus
- Over-triage: 1 kasus
- Kesalahan ekstrem: 0

SVM memperoleh hasil terbaik berdasarkan F1-macro, Accuracy, QWK, dan UTR pada testing set. Seluruh kesalahan prediksi hanya terjadi pada kelas yang berdekatan.

Pada testing set, empat kesalahan NEWS2 terjadi pada kasus dengan O2 Scale 2 tanpa penggunaan oksigen tambahan. NEWS2 mengklasifikasikan kasus tersebut sebagai Low, sedangkan label dataset adalah Medium. SVM berhasil memprediksi keempat kasus tersebut sesuai label dataset. Sementara itu, SVM memiliki 3 kesalahan prediksi pada testing set, dan seluruhnya terjadi pada kelas risiko yang berdekatan.

## 6. NEWS2 Comparison

NEWS2 digunakan sebagai pembanding berbasis aturan untuk melihat hubungan antara label dataset dan penilaian risiko berdasarkan tanda vital. Pada pemeriksaan awal, aturan NEWS2 cocok dengan 987 dari 1.000 label dataset. Ketika perhitungan skor O2 Scale 2 dimodifikasi dengan tidak lagi mempertimbangkan penggunaan oksigen tambahan sebagai syarat pemberian poin, kesesuaian meningkat menjadi 1.000 dari 1.000 label. Temuan ini mengindikasikan bahwa label dataset kemungkinan dibentuk menggunakan aturan yang sangat dekat dengan NEWS2, tetapi memiliki perbedaan pada penanganan O2 Scale 2.

## 7. Feature Importance

Permutation Feature Importance digunakan untuk mengukur perubahan performa SVM ketika nilai suatu fitur diacak pada testing set.

| Feature | Importance |
|---|---:|
| Oxygen Saturation | 0.2972 |
| Heart Rate | 0.2511 |
| Systolic BP | 0.2261 |
| Respiratory Rate | 0.1960 |
| Temperature | 0.1882 |
| Consciousness | 0.0349 |
| On Oxygen | 0.0119 |
| O2 Scale | 0.0044 |

Oxygen Saturation memiliki nilai importance tertinggi, diikuti Heart Rate, Systolic BP, Respiratory Rate, dan Temperature.

Hasil ini menunjukkan tingkat ketergantungan model terhadap informasi pada suatu fitur dalam dataset yang digunakan, bukan hubungan sebab-akibat atau pengaruh klinis secara langsung. Sebagai catatan, analisis feature importance dilakukan setelah evaluasi akhir dan tidak digunakan untuk memilih atau mengubah konfigurasi model.

## Limitations

Dataset hanya memuat tanda vital dan label tingkat risiko, bukan diagnosis klinis terkonfirmasi. Karena label memiliki keterkaitan kuat dengan aturan NEWS2, performa tinggi model belum dapat dianggap sebagai kemampuan diagnosis medis maupun prediksi kondisi pasien secara menyeluruh di dunia nyata.

Selain itu, tingginya kesesuaian label dengan aturan NEWS2 mengindikasikan bahwa model berpotensi mempelajari pola pembentukan label yang berbasis skor tersebut, sehingga hasil evaluasi belum menunjukkan kemampuan prediksi terhadap kondisi klinis independen.
