# Methodology
## 1. Data Preparation
Penelitian ini menggunakan dataset Health Risk Prediction (Anonymized Real Data) dari Kaggle yang terdiri dari 1.000 data pasien dan 10 kolom. `Patient_ID` dihapus karena hanya berfungsi sebagai identitas, sehingga tersisa delapan fitur yang digunakan untuk memprediksi `Risk_Level` dengan empat kategori yaitu Normal, Low, Medium, dan High.

## 2. Data Splitting and Preprocessing
Dataset dibagi menjadi 80% data train dan 20% data test menggunakan stratified splitting, sehingga proporsi kelas tetap terjaga. Eksperimen dan pemilihan model dilakukan pada data training menggunakan Stratified 5-Fold Cross-Validation. Data testing sebanyak 200 sampel dipisahkan sejak awal dan digunakan untuk evaluasi akhir setelah proses eksperimen dan hyperparameter tuning selesai.

Preprocessing mencakup scaling pada fitur numerik dan encoding pada fitur kategorikal. Proses transformasi dilakukan menggunakan pipeline untuk menghindari data leakage selama cross-validation.

## 3. Model Development
Penelitian membandingkan tujuh model klasifikasi, mulai dari model dasar seperti Logistic Regression, SVM, KNN, Decision Tree, hingga model ensemble. Eksperimen dilakukan untuk melihat pengaruh preprocessing dan penanganan ketidakseimbangan kelas, kemudian dilanjutkan dengan hyperparameter tuning menggunakan GridSearchCV dengan Stratified 5-Fold Cross-Validation.

## 4. Evaluation
Performa model dievaluasi menggunakan F1-macro sebagai metrik utama, serta Accuracy, Quadratic Weighted Kappa (QWK), dan Under-Triage Rate (UTR). Evaluasi akhir dilakukan menggunakan data testing sebanyak 200 sampel yang tidak digunakan selama proses pemilihan model dan tuning. Analisis tambahan dilakukan melalui learning curve, analisis kesalahan prediksi, dan permutation feature importance. Perbandingan dengan aturan NEWS2 dilakukan sebagai analisis tambahan terhadap label tingkat risiko pada dataset.
