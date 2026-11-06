# Mengapa Dataset data.csv (Kebangkrutan Perusahaan) Termasuk Binary Classification

## Ringkasan dataset
| Item | Keterangan |
|---|---|
| File | `data.csv` |
| Jumlah data | 6.819 perusahaan, 95 fitur + 1 target |
| Kolom target | `Bankrupt?` |
| Isi target | `0` tidak bangkrut (6.599 perusahaan, 96,77%) dan `1` bangkrut (220 perusahaan, 3,23%) |

## Alasan dataset ini digolongkan Binary Classification

### 1. Target hanya memiliki dua kelas
Kolom `Bankrupt?` hanya berisi **0** (tidak bangkrut) dan **1** (bangkrut). Hanya ada dua kemungkinan, sehingga ini *binary classification*.

### 2. Kedua kelas saling meniadakan
Sebuah perusahaan hanya bisa berstatus bangkrut atau tidak bangkrut. Tidak ada status ketiga, jadi bukan multi-class.

### 3. Target berupa label, walaupun ditulis dengan angka
Nilai 0 dan 1 di sini adalah **kode untuk kategori**, bukan besaran angka. Angka 1 tidak berarti "lebih besar" dalam arti ukuran; ia hanya penanda kelas "bangkrut". Inilah mengapa tugas ini bukan regresi, padahal kolom targetnya bertipe `int64`. Hal yang diprediksi adalah status, bukan nilai kontinu seperti "berapa rugi perusahaan".

### 4. Ada label yang diketahui (supervised learning)
Setiap perusahaan sudah memiliki status bangkrut atau tidak. Model belajar dari 95 rasio keuangan (rasio profitabilitas, utang, likuiditas, arus kas, dan lain-lain) untuk menebak status perusahaan lain.

### 5. Satu prediksi per perusahaan
Setiap baris menghasilkan satu keputusan: bangkrut (1) atau tidak (0), dengan **bangkrut sebagai kelas positif** yang ingin dideteksi. Model juga bisa mengeluarkan probabilitas bangkrut, lalu diubah menjadi keputusan lewat *threshold*.

## Hal yang perlu diperhatikan: ini binary classification yang sangat tidak seimbang
Hanya 3,23% perusahaan yang bangkrut (rasio sekitar 30 : 1). Hal ini tidak mengubah jenis tugasnya, tetapi mengubah cara mengerjakannya:
- **Accuracy menyesatkan.** Model yang selalu menebak "tidak bangkrut" sudah mendapat akurasi 96,8% tanpa mendeteksi satu pun kebangkrutan.
- Metrik yang lebih tepat: **Recall, Precision, F1, Balanced Accuracy, dan PR-AUC**.
- Dipakai pembagian data `stratify`, bobot kelas (`class_weight`), dan penyetelan *threshold* keputusan.

Kolom `Liability-Assets Flag` bernilai 0/1 dan `Net Income Flag` konstan; keduanya **fitur**, bukan target. Jenis tugas ditentukan oleh `Bankrupt?`.

## Kesimpulan
Dataset ini adalah **binary classification** karena targetnya `Bankrupt?` adalah label kategorikal dengan **tepat dua kelas yang saling meniadakan** (0 = tidak bangkrut, 1 = bangkrut), diprediksi dari fitur yang labelnya sudah diketahui. Karakter khususnya adalah ketidakseimbangan kelas yang ekstrem.

## referensi
https://archive.ics.uci.edu/dataset/572