# Mengapa Dataset HCV Termasuk Multiclass Classification

**Dataset:** `hcvdat0.csv`
**Kolom target:** `Category`
**Notebook terkait:** `klasifikasi_multiclass_hcv.ipynb`

---

## 1. Ringkasan Singkat

Dataset ini digolongkan sebagai **Multiclass Classification** karena variabel targetnya (`Category`) berupa **kategori diskrit dengan 5 kelas**, dan setiap pasien/donor hanya memiliki **tepat satu** kategori.

## 2. Bukti dari Data

Target memiliki 5 nilai unik (615 sampel):

| Kode | Kelas | Jumlah sampel | Persentase |
|---|---|---|---|
| 0 | Blood Donor | 533 | 86,67% |
| 0s | Suspect Blood Donor | 7 | 1,14% |
| 1 | Hepatitis | 24 | 3,90% |
| 2 | Fibrosis | 21 | 3,41% |
| 3 | Cirrhosis | 30 | 4,88% |

## 3. Alasan Penggolongan

1. **Targetnya kategorikal, bukan angka kontinu.** Model memprediksi *kategori kondisi hati* dari hasil tes laboratorium (ALB, ALP, ALT, AST, BIL, CHE, CHOL, CREA, GGT, PROT) dan data demografi (Age, Sex), bukan memprediksi sebuah nilai angka. Maka ini bukan regresi.
2. **Jumlah kelasnya lebih dari dua.** Ada 5 kelas. Jika dikelompokkan menjadi 2 saja (sehat vs sakit), masalahnya menjadi klasifikasi biner, tetapi dataset aslinya memisahkan tiap tahap penyakit.
3. **Kelasnya saling eksklusif (single-label).** Setiap orang dicatat dalam satu kategori saja pada satu waktu (satu baris, satu nilai `Category`). Karena itu ini bukan masalah multilabel.
4. **Setiap kelas mewakili kondisi yang berbeda.** Kelas-kelasnya adalah donor darah sehat, donor yang dicurigai, dan tiga tahap kondisi hati (Hepatitis, Fibrosis, Cirrhosis), sehingga model harus membedakan lebih dari dua kemungkinan.

## 4. Perbandingan dengan Jenis Masalah Lain

| Jenis masalah | Ciri | Cocok untuk dataset ini? |
|---|---|---|
| Regresi | Target berupa angka kontinu | Tidak |
| Klasifikasi biner | Target 2 kelas | Tidak (ada 5 kelas) |
| **Klasifikasi multiclass** | **Target > 2 kelas, satu label per data** | **Ya** |
| Klasifikasi multilabel | Satu data bisa punya banyak label | Tidak |

## 5. Catatan Tambahan

- **Kelas sangat tidak seimbang (imbalanced).** Blood Donor mencakup 86,67% data, sedangkan Suspect Blood Donor hanya 7 sampel. Akurasi saja menyesatkan: model yang selalu menebak "Blood Donor" sudah mencapai akurasi ±87%, tetapi balanced accuracy-nya hanya 0,20. Karena itu notebook memakai F1-macro dan balanced accuracy, serta `class_weight="balanced"`.
- **Kelas diperlakukan sebagai kategori terpisah (nominal).** Hepatitis, Fibrosis, dan Cirrhosis menggambarkan tingkat penyakit yang berkelanjutan, tetapi kelas Blood Donor dan Suspect Blood Donor tidak berada pada urutan yang sama. Maka notebook memakai klasifikasi multiclass biasa tanpa asumsi urutan.
- **Metrik evaluasi** yang cocok untuk multiclass: balanced accuracy, F1-macro, classification report per kelas, dan confusion matrix 5×5.
- **Ukuran data kecil.** Jumlah sampel per kelas minoritas sedikit (7–30), sehingga hasil evaluasi pada satu pembagian data mudah berubah. Cross-validation pada seluruh data lebih andal.

## referensi
https://archive.ics.uci.edu/dataset/571