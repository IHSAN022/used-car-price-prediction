# Mengapa Dataset Obesitas Termasuk Multiclass Classification

**Dataset:** `ObesityDataSet_raw_and_data_sinthetic.csv`
**Kolom target:** `NObeyesdad`
**Notebook terkait:** `klasifikasi_multiclass_obesitas.ipynb`

---

## 1. Ringkasan Singkat

Dataset ini digolongkan sebagai **Multiclass Classification** karena variabel targetnya (`NObeyesdad`) berupa **kategori diskrit dengan 7 kelas**, dan setiap data (satu orang) hanya memiliki **tepat satu** kelas.

## 2. Bukti dari Data

Target memiliki 7 nilai unik:

| No | Kelas | Jumlah sampel (data asli, 2.111 baris) |
|---|---|---|
| 1 | Insufficient_Weight | 272 |
| 2 | Normal_Weight | 287 |
| 3 | Overweight_Level_I | 290 |
| 4 | Overweight_Level_II | 290 |
| 5 | Obesity_Type_I | 351 |
| 6 | Obesity_Type_II | 297 |
| 7 | Obesity_Type_III | 324 |

Setelah 24 baris duplikat dihapus, data tersisa 2.087 baris dengan 7 kelas yang sama.

## 3. Alasan Penggolongan

1. **Targetnya kategorikal, bukan angka kontinu.** Model memprediksi *label tingkat berat badan*, bukan nilai berat badan atau BMI-nya. Jika yang diprediksi adalah angka kontinu, masalahnya adalah regresi.
2. **Jumlah kelasnya lebih dari dua.** Ada 7 kelas. Jika hanya 2 kelas (misalnya "obesitas" vs "tidak obesitas"), masalahnya adalah klasifikasi biner.
3. **Kelasnya saling eksklusif (single-label).** Seseorang hanya bisa berada di satu kategori pada satu waktu, misalnya tidak mungkin sekaligus `Normal_Weight` dan `Obesity_Type_III`. Jika satu data boleh punya beberapa label sekaligus, masalahnya adalah *multilabel*, dan itu bukan kasus ini.
4. **Setiap kelas punya contoh yang cukup.** Tiap kelas memiliki ratusan sampel (272–351), sehingga model dapat mempelajari pola setiap kelas.

## 4. Perbandingan dengan Jenis Masalah Lain

| Jenis masalah | Ciri | Cocok untuk dataset ini? |
|---|---|---|
| Regresi | Target berupa angka kontinu | Tidak |
| Klasifikasi biner | Target 2 kelas | Tidak (ada 7 kelas) |
| **Klasifikasi multiclass** | **Target > 2 kelas, satu label per data** | **Ya** |
| Klasifikasi multilabel | Satu data bisa punya banyak label | Tidak |

## 5. Catatan Tambahan

- **Kelasnya berurutan (ordinal).** Ketujuh kelas memiliki urutan tingkat dari berat badan kurang sampai obesitas tipe III. Dalam notebook, label diberi angka 0–6 sesuai urutan itu, tetapi model tetap dilatih sebagai klasifikasi multiclass biasa yang memperlakukan setiap kelas sebagai kategori terpisah.
- **Label berasal dari BMI.** Kelas ditentukan dari BMI (Weight / Height²). Karena itu notebook membandingkan dua skenario: dengan `Height` dan `Weight`, dan tanpa keduanya.
- **Metrik evaluasi** yang cocok untuk multiclass: accuracy, F1-macro, classification report per kelas, dan confusion matrix 7×7.
- **Data tidak sepenuhnya asli.** Sekitar 77% data adalah hasil sintetis (SMOTE), sehingga skor model bisa terlihat lebih tinggi dibanding performa pada data nyata.

## referensi
https://archive.ics.uci.edu/dataset/544