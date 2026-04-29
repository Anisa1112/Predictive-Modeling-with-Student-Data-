# Predictive Modeling with Student Data

## Overview

Proyek ini bertujuan untuk melakukan predictive modeling terhadap performa akademik siswa berdasarkan berbagai faktor non-kognitif menggunakan teknik Machine Learning. Dataset yang digunakan berisi berbagai variabel seperti jam belajar, kehadiran, kualitas guru, motivasi belajar, jam tidur, skor sebelumnya, sesi tutoring, dan faktor lainnya yang memengaruhi nilai ujian siswa.

Model utama yang digunakan dalam proyek ini adalah Linear Regression untuk memprediksi nilai ujian siswa (Exam Score) berdasarkan fitur-fitur yang tersedia.

Selain itu, proyek ini juga dilengkapi dengan dashboard interaktif menggunakan Streamlit untuk melakukan simulasi prediksi nilai ujian dan memberikan rekomendasi belajar.

---

## Tujuan Proyek

* Menganalisis faktor-faktor yang memengaruhi performa akademik siswa
* Melakukan pembersihan dan preprocessing data
* Mendeteksi dan menangani missing values serta outlier
* Membangun model prediksi nilai ujian menggunakan Linear Regression
* Mengevaluasi performa model
* Menampilkan faktor paling berpengaruh terhadap nilai ujian
* Membuat dashboard interaktif untuk simulasi prediksi

---

## Dataset

Dataset yang digunakan:

StudentPerformanceFactors.csv

Dataset berisi informasi seperti:

* Hours_Studied
* Attendance
* Sleep_Hours
* Previous_Scores
* Tutoring_Sessions
* Motivation_Level
* Teacher_Quality
* Parental_Education_Level
* Distance_from_Home
* Exam_Score (target)

---

## Tahapan Project

### 1. Data Overview

Melakukan eksplorasi awal dataset:

* Melihat shape data
* Menampilkan head dataset
* Mengetahui tipe data
* Statistik deskriptif

Contoh:

```python
df.shape
df.head()
df.info()
df.describe()
```

---

### 2. Data Cleaning

Menangani missing values pada beberapa kolom:

* Teacher_Quality → diisi dengan "Unknown"
* Parental_Education_Level → diisi dengan nilai modus
* Distance_from_Home → diisi dengan "Unknown"

Contoh:

```python
df['Teacher_Quality'].fillna('Unknown', inplace=True)
df['Parental_Education_Level'].fillna(df['Parental_Education_Level'].mode()[0], inplace=True)
df['Distance_from_Home'].fillna('Unknown', inplace=True)
```

---

### 3. Deteksi dan Penanganan Outlier

Menggunakan visualisasi:

* Boxplot
* Scatterplot
* Heatmap Korelasi

Untuk mengevaluasi:

* Hours_Studied
* Attendance
* Sleep_Hours
* Previous_Scores
* Tutoring_Sessions
* Exam_Score

---

### 4. Exploratory Data Analysis (EDA)

Visualisasi yang dilakukan:

* Distribusi nilai ujian (Exam Score)
* Distribusi Motivation Level
* Hubungan faktor numerik terhadap nilai ujian
* Korelasi antar variabel

Tools:

* Seaborn
* Matplotlib

---

### 5. Preprocessing

Tahapan preprocessing:

#### a. Memisahkan fitur dan target

```python
X = df.drop('Exam_Score', axis=1)
y = df['Exam_Score']
```

#### b. One Hot Encoding

Untuk kolom kategorikal menggunakan:

```python
pd.get_dummies()
```

#### c. Standard Scaling

Untuk fitur numerik menggunakan:

```python
StandardScaler()
```

#### d. Train Test Split

Data dibagi:

* Training: 80%
* Testing: 20%

---

### 6. Model Building

Model yang digunakan:

### Linear Regression

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

---

### 7. Evaluasi Model

Metode evaluasi:

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score

```python
mae = mean_absolute_error(y_test, y_pred)
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
r2 = r2_score(y_test, y_pred)
```

---

### 8. Interpretasi Model

Menampilkan:

### Top 10 Faktor Non-Kognitif Paling Berpengaruh

Menggunakan nilai koefisien dari Linear Regression:

```python
feature_importance = pd.Series(model.coef_, index=X_train.columns)
```

Kemudian divisualisasikan menggunakan bar chart.

---

### 9. Dashboard Streamlit

Proyek ini juga memiliki dashboard interaktif menggunakan Streamlit.

Fitur dashboard:

* Input profil siswa
* Prediksi nilai ujian
* Visualisasi hasil prediksi
* Rekomendasi belajar untuk guru dan orang tua

Input yang digunakan:

* Motivasi
* Kehadiran
* Jam belajar
* Jam tidur

Dashboard membantu simulasi prediksi secara real-time.

---

## Teknologi yang Digunakan

### Data Processing

* Python
* Pandas
* NumPy

### Visualization

* Seaborn
* Matplotlib

### Machine Learning

* Scikit-Learn

### Dashboard

* Streamlit
* Pyngrok

### Development Platform

* Google Colab

---

## Struktur Project

```bash
project/
│
├── Predictive Modeling with Student Data.ipynb
├── StudentPerformanceFactors.csv
├── app.py
└── README.md
```

---

## Cara Menjalankan Project

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn streamlit pyngrok
```

---

### Jalankan Notebook

Buka menggunakan:

* Google Colab
* Jupyter Notebook

---

### Jalankan Dashboard Streamlit

```bash
streamlit run app.py
```

Jika menggunakan Google Colab:

```python
from pyngrok import ngrok
public_url = ngrok.connect(8501)
print(public_url)
```

---

## Manfaat Project

* Membantu memahami faktor yang memengaruhi performa siswa
* Memberikan insight untuk guru dan orang tua
* Mendukung pengambilan keputusan berbasis data
* Menjadi sistem prediksi awal untuk performa akademik siswa
* Membantu strategi peningkatan hasil belajar

---

## Pengembangan Selanjutnya

Saran pengembangan:

* Menggunakan model machine learning lain seperti Random Forest atau XGBoost
* Hyperparameter tuning
* Feature selection yang lebih optimal
* Integrasi database
* Dashboard yang lebih kompleks
* Sistem rekomendasi otomatis berbasis AI

---

## Author

Project ini dibuat untuk analisis prediktif performa siswa menggunakan Machine Learning dan dashboard interaktif berbasis Streamlit.
