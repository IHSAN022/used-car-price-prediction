# Mengapa Dataset Cirrhosis Termasuk Multiclass Classification

**Dataset:** `cirrhosis.csv`
**Kolom target:** `Status`
**Notebook terkait:** `klasifikasi_multiclass_cirrhosis.ipynb`

---

## 1. Ringkasan Singkat

Dataset ini digolongkan sebagai **Multiclass Classification** karena variabel targetnya (`Status`) berupa **kategori diskrit dengan 3 kelas**, dan setiap pasien hanya memiliki **tepat satu** nilai `Status`.

## 2. Bukti dari Data

Dataset berisi 418 pasien dan 20 kolom. Target memiliki 3 nilai unik:

| Kode | Arti | Jumlah sampel | Persentase |
|---|---|---|---|
| C | Censored (masih hidup di akhir pengamatan) | 232 | 55,50% |
| CL | Censored karena transplantasi hati | 25 | 5,98% |
| D | Death (meninggal) | 161 | 38,52% |

## 3. Alasan Penggolongan

1. **Targetnya kategorikal, bukan angka kontinu.** Model memprediksi *status akhir pasien* (C, CL, atau D), bukan sebuah nilai angka. Maka ini bukan regresi.
2. **Jumlah kelasnya lebih dari dua.** Ada 3 kelas. Jika hanya dibedakan "meninggal" vs "tidak meninggal", masalahnya menjadi klasifikasi biner. Dataset ini mempertahankan kelas CL (transplantasi) sebagai kelas tersendiri, sehingga menjadi multiclass.
3. **Kelasnya saling eksklusif (single-label).** Setiap pasien dicatat dengan satu `Status` saja (satu baris, satu nilai). Maka ini bukan masalah multilabel.
4. **Fitur yang dipakai adalah data klinis.** Prediktornya meliputi hasil lab (Bilirubin, Albumin, Copper, Prothrombin, dan lainnya), gejala (Ascites, Hepatomegaly, Spiders, Edema), serta data demografi (Age, Sex).

## 4. Perbandingan dengan Jenis Masalah Lain

| Jenis masalah | Ciri | Cocok untuk dataset ini? |
|---|---|---|
| Regresi | Target berupa angka kontinu | Tidak |
| Klasifikasi biner | Target 2 kelas | Tidak (ada 3 kelas) |
| **Klasifikasi multiclass** | **Target > 2 kelas, satu label per data** | **Ya** |
| Klasifikasi multilabel | Satu data bisa punya banyak label | Tidak |

## 5. Catatan Tambahan

- **Kelas tidak seimbang.** Kelas CL hanya 25 sampel (±6%), sedangkan kelas C sebesar 55,5%. Model yang selalu menebak "C" sudah mendapat akurasi ±55%, sehingga akurasi saja menyesatkan. Metrik yang lebih tepat adalah Macro-F1, balanced accuracy, dan AUC One-vs-Rest.
- **Kelas diperlakukan sebagai kategori terpisah (nominal).** C, CL, dan D tidak berada pada satu skala urutan yang jelas, sehingga dipakai klasifikasi multiclass biasa tanpa asumsi urutan.
- **Kolom `Stage` bukan target.** Dataset ini juga memiliki kolom `Stage` (stadium penyakit 1–4) yang dapat dijadikan target multiclass lain, tetapi analisis di notebook memakai `Status` sebagai target.
- **Banyak missing value.** Sebagian kolom memiliki data kosong, misalnya 106 pasien kosong pada `Drug`, `Ascites`, `Hepatomegaly`, `Spiders`, `Alk_Phos`, dan `SGOT`, serta 134 dan 136 kosong pada `Cholesterol` dan `Tryglicerides`. Data ini perlu ditangani sebelum pemodelan.
- **Hati-hati dengan `N_Days`.** Lama pengamatan baru diketahui setelah hasil akhir terjadi, sehingga memakainya sebagai fitur berisiko membuat prediksi tampak lebih baik dari kenyataan.
- **Data kecil.** Dengan 418 pasien dan hanya 25 sampel CL, hasil evaluasi pada satu pembagian data mudah berubah dan sebaiknya dianggap indikatif.

## referensi
https://archive.ics.uci.edu/dataset/878