# Tugas_per13_kecerdasan-buatan_loan-data
# SVM Loan Eligibility Prediction
## Nama : Anindha Latiefa Zahra
## NIM : 312210323
## Kelas : TI.22.A.SE.1

Repositori ini berisi tugas mata kuliah Kecerdasan Buatan yang membahas penerapan metode Support Vector Machine (SVM) untuk melakukan prediksi kelayakan pemberian pinjaman (Loan Eligibility Prediction) menggunakan dataset loan_data.csv.

Model ini dibangun melalui tahapan data preprocessing, exploratory data analysis (EDA), penyeimbangan data, normalisasi, hingga pelatihan model SVM.

Tujuan dari proyek ini adalah:
- Melakukan analisis kelayakan pinjaman berdasarkan data pemohon.
- Menerapkan teknik machine learning menggunakan algoritma Support Vector Classifier (SVC).
- Melakukan evaluasi performa model melalui ROC-AUC, confusion matrix, dan classification report.

Proses pengembangan model meliputi:
1. Import Library & Load Dataset
Menggunakan Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib, dan Imbalanced-learn.

2. Exploratory Data Analysis (EDA)
- Distribusi Loan_Status
- Countplot variabel kategori
- Distplot & boxplot variabel numerik
- Heatmap korelasi
- Penghapusan outlier

3. Data Preprocessing
- Label Encoding
- Train-test split
- Oversampling menggunakan RandomOverSampler
- Normalisasi dengan StandardScaler

4. Modeling
- Model dibangun menggunakan:
**SVC(kernel='rbf')**
5. Evaluasi
Menggunakan:
- ROC-AUC Score
- Confusion Matrix
- Classification Report

Model SVM mampu melakukan prediksi kelayakan pinjaman dengan performa yang diukur melalui metrik ROC-AUC dan confusion matrix. Detail hasil dapat dilihat langsung pada notebook proyek.
