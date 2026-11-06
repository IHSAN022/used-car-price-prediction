# Mengapa Dataset Thyroid_Diff.csv Termasuk Binary Classification

## Ringkasan dataset
| Item | Keterangan |
|---|---|
| File | `Thyroid_Diff.csv` (dari `differentiated_thyroid_cancer_recurrence.zip`) |
| Jumlah data | 383 pasien, 16 fitur + 1 target |
| Kolom target | `Recurred` |
| Isi target | `No` (275 pasien, 71,8%) dan `Yes` (108 pasien, 28,2%) |

## Alasan dataset ini digolongkan Binary Classification

### 1. Target hanya memiliki dua kelas
Kolom `Recurred` hanya berisi dua nilai, yaitu **Yes** (kanker kambuh) dan **No** (kanker tidak kambuh). Tidak ada nilai ketiga. Klasifikasi dengan tepat dua kelas disebut *binary classification*.

### 2. Kedua kelas saling meniadakan
Seorang pasien hanya bisa berada di salah satu kategori: kambuh atau tidak kambuh. Tidak ada pasien yang berada di dua kelas sekaligus (bukan *multi-label*) dan tidak ada kategori lain di antaranya (bukan *multi-class*).

### 3. Targetnya kategori, bukan angka kontinu
Yang diprediksi adalah **label** (kambuh atau tidak), bukan besaran seperti "berapa bulan sampai kambuh". Jika yang diprediksi berupa angka kontinu, tugasnya adalah regresi. Karena di sini berupa label, tugasnya klasifikasi.

### 4. Ada label yang diketahui (supervised learning)
Setiap pasien sudah memiliki jawaban `Yes` atau `No`. Model belajar dari pasangan fitur dan label tersebut, lalu dipakai untuk menebak label pasien baru. Ini ciri *supervised learning*.

### 5. Satu prediksi per baris
Setiap pasien (satu baris) menghasilkan satu keputusan: kambuh atau tidak. Dalam praktik, label diubah menjadi angka, yaitu **Yes = 1** (kelas positif) dan **No = 0**, dan model biasanya juga mengeluarkan probabilitas kambuh.

## Hal yang sering membingungkan
Kolom `Response` memiliki 4 nilai (Excellent, Indeterminate, Biochemical Incomplete, Structural Incomplete), tetapi kolom itu adalah **fitur**, bukan target. Jenis tugas ditentukan oleh **kolom target**, bukan oleh fitur. Kolom `Risk` (Low/Intermediate/High) dan `Stage` juga fitur. Karena targetnya `Recurred` dengan dua kelas, tugasnya tetap binary classification.

## Dampak pada cara pengolahan
- Pembagian data memakai `stratify` agar proporsi kambuh (28%) terjaga.
- Metrik yang dipakai khas klasifikasi: Accuracy, Precision, Recall, F1, ROC-AUC, dan confusion matrix.
- Kelas tidak seimbang secara moderat, sehingga dipakai `class_weight="balanced"` dan Accuracy tidak dijadikan satu-satunya patokan.

## Kesimpulan
Dataset ini adalah **binary classification** karena targetnya `Recurred` adalah label kategorikal dengan **tepat dua kelas yang saling meniadakan** (Yes/No), diprediksi dari fitur yang labelnya sudah diketahui.

## referensi
https://archive.ics.uci.edu/dataset/915