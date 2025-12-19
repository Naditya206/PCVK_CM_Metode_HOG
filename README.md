# Deteksi Struk Palsu Menggunakan HOG dan Machine Learning

## 1. Deskripsi Proyek

Proyek ini bertujuan untuk melakukan **deteksi keaslian struk (receipt)** menggunakan pendekatan *traditional computer vision* dan *machine learning*. Sistem dirancang untuk membedakan antara **struk asli** dan **struk palsu** berdasarkan pola visual dari citra struk.

Notebook ini merupakan bagian dari eksperimen awal dan **hasil yang diperoleh masih jauh dari harapan**, sehingga diperlukan evaluasi dan pengembangan lanjutan.

---

## 2. Metode yang Digunakan

Pendekatan yang digunakan dalam notebook ini adalah:

### 2.1 Histogram of Oriented Gradients (HOG)

HOG digunakan sebagai metode **ekstraksi fitur** dari citra struk.

Fungsi HOG:

* Menangkap **pola tepi (edges)**
* Mendeteksi **arah gradien intensitas**
* Umum digunakan pada deteksi objek klasik (misalnya pedestrian detection)

Tahapan HOG:

1. Preprocessing gambar (resize, grayscale)
2. Perhitungan gradien
3. Pembentukan histogram orientasi gradien
4. Normalisasi fitur

### 2.2 Normalisasi Data

Fitur hasil HOG dinormalisasi menggunakan **Scaler** (misalnya `StandardScaler`) agar:

* Distribusi fitur lebih stabil
* Proses training model lebih optimal

Scaler disimpan dalam file `.pkl`.

### 2.3 Model Machine Learning

Model klasifikasi digunakan untuk memprediksi:

* **Struk Asli**
* **Struk Palsu**

Model yang digunakan merupakan **model machine learning berbasis fitur**, bukan CNN end-to-end.

Ciri pendekatan ini:

* Fitur diekstraksi secara manual (HOG)
* Model hanya menerima vektor numerik
* Tidak mempelajari pola spasial kompleks secara langsung

---

## 3. Alur Sistem

Alur kerja sistem secara umum:

1. Input citra struk
2. Preprocessing citra
3. Ekstraksi fitur menggunakan HOG
4. Normalisasi fitur
5. Klasifikasi menggunakan model ML
6. Output: Asli / Palsu

---

## 4. Hasil Eksperimen

### 4.1 Performa Model

Berdasarkan hasil evaluasi pada notebook:

* Akurasi model **masih rendah**
* Terjadi banyak **false positive** dan **false negative**
* Model kesulitan membedakan pola visual struk asli dan palsu

### 4.2 Analisis Masalah

Beberapa faktor penyebab hasil belum optimal:

1. **HOG kurang cocok untuk kasus ini**

   * Struk memiliki tekstur halus dan detail kecil (font, watermark, noise cetak)
   * HOG hanya fokus pada tepi, bukan detail semantik

2. **Variasi data tinggi**

   * Perbedaan kualitas kamera
   * Pencahayaan
   * Sudut pengambilan gambar
   * Lipatan dan noise

3. **Jumlah dan kualitas data terbatas**

   * Dataset belum cukup merepresentasikan variasi struk asli dan palsu

4. **Pendekatan feature-based terlalu sederhana**

   * Tidak mampu menangkap pola kompleks seperti:

     * Konsistensi font
     * Layout struk
     * Pola cetakan khusus

---

## 5. Kesimpulan

Pendekatan **HOG + Machine Learning**:

* Cocok untuk eksperimen awal
* Mudah diimplementasikan
* Ringan secara komputasi

Namun, untuk **deteksi struk palsu**, metode ini:

❌ Kurang akurat
❌ Tidak robust terhadap variasi data
❌ Sulit menangkap detail visual kompleks

Sehingga dapat disimpulkan bahwa:

> **Pendekatan ini belum memadai untuk sistem deteksi struk palsu yang andal.**

---

## 6. Rekomendasi Pengembangan

Untuk peningkatan performa, disarankan:

### 6.1 Menggunakan Deep Learning

* CNN (Convolutional Neural Network)
* Transfer Learning:

  * ResNet
  * EfficientNet
  * MobileNet

### 6.2 Pendekatan Tambahan

* OCR (Optical Character Recognition)
* Analisis teks (nominal, tanggal, format)
* Kombinasi visual + tekstual

### 6.3 Peningkatan Dataset

* Menambah jumlah data
* Data augmentation
* Labeling yang lebih konsisten

---

## 7. Catatan Akhir

Notebook ini tetap memiliki nilai sebagai:

* Pembelajaran computer vision klasik
* Baseline awal sebelum deep learning
* Referensi perbandingan metode

Pengembangan lanjutan sangat disarankan untuk mencapai sistem deteksi struk palsu yang lebih akurat dan siap digunakan di dunia nyata.
