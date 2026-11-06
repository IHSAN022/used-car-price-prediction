# Mengapa Dataset diabetes_data_upload.csv Termasuk Binary Classification

## Ringkasan dataset
| Item | Keterangan |
|---|---|
| File | `diabetes_data_upload.csv` |
| Jumlah data | 520 baris (251 baris unik setelah duplikat dibuang), 16 fitur + 1 target |
| Kolom target | `class` |
| Isi target | `Positive` (320 baris, 61,5%) dan `Negative` (200 baris, 38,5%) pada data asli |

## Alasan dataset ini digolongkan Binary Classification

### 1. Target hanya memiliki dua kelas
Kolom `class` hanya berisi **Positive** (positif diabetes/berisiko) dan **Negative** (negatif). Tidak ada kategori lain, sehingga ini *binary classification*.

### 2. Kedua kelas saling meniadakan
Setiap pasien hanya bisa berstatus Positive atau Negative, tidak keduanya dan tidak ada status ketiga. Karena itu tugasnya bukan multi-class dan bukan multi-label.

### 3. Targetnya label, bukan angka kontinu
Yang diprediksi adalah **status** (positif atau negatif), bukan nilai angka seperti kadar gula darah. Hasil berupa label tergolong klasifikasi, sedangkan hasil berupa angka kontinu tergolong regresi.

### 4. Ada label yang diketahui (supervised learning)
Setiap baris sudah memiliki jawaban Positive atau Negative. Model mempelajari hubungan antara fitur dan label itu, lalu menebak label untuk pasien baru.

### 5. Seluruh fitur juga bernilai biner
Selain `Age`, fitur berupa jawaban Yes/No (mis. `Polyuria`, `Polydipsia`, `Obesity`) dan `Gender` (Male/Female). Ini tidak menentukan jenis tugas, tetapi memudahkan pengolahan: semuanya cukup diubah menjadi 0/1. Targetnya sendiri dikodekan **Positive = 1** (kelas positif) dan **Negative = 0**.

## Hal yang perlu diperhatikan
- Jenis tugas ditentukan oleh **target**, bukan fitur. Fitur Yes/No tidak otomatis membuat tugasnya klasifikasi; yang menentukan adalah `class` memiliki dua kelas.
- Dataset ini berisi **gejala yang dilaporkan**, bukan hasil laboratorium. Karena itu hasilnya lebih cocok untuk skrining risiko, bukan diagnosis.
- Terdapat 269 baris duplikat (51,7%) yang perlu dibuang agar evaluasi tidak menggelembung.

## Dampak pada cara pengolahan
- Pembagian data memakai `stratify` agar proporsi Positive terjaga.
- Metrik klasifikasi dipakai: Accuracy, Precision, Recall, F1, ROC-AUC, dan confusion matrix.
- Pada konteks skrining, **Recall** penting karena kasus Positive yang terlewat (false negative) lebih berbahaya daripada alarm palsu.

## Kesimpulan
Dataset ini adalah **binary classification** karena targetnya `class` adalah label kategorikal dengan **tepat dua kelas yang saling meniadakan** (Positive/Negative), diprediksi dari fitur yang labelnya sudah diketahui.

## referensi
https://archive.ics.uci.edu/dataset/529