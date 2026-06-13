# Klasifikasi Retak vs Tidak Retak Menggunakan CNN

Proyek ini merupakan implementasi **Convolutional Neural Network (CNN)** untuk melakukan klasifikasi citra beton menjadi dua kelas, yaitu **retak** dan **tidak retak**. Proyek ini dibuat sebagai latihan/penerapan Computer Vision menggunakan Python, OpenCV, TensorFlow/Keras, dan Scikit-Learn.

Model CNN dilatih untuk mengenali pola visual pada permukaan beton, khususnya perbedaan tekstur antara citra beton yang mengalami retakan dan citra beton yang tidak mengalami retakan.

---

## Identitas Proyek

**Nama:** Aidil Farhan Rares  
**NIM:** 2515090002  
**Program Studi:** Teknik Informatika  
**Topik:** Klasifikasi citra retak dan tidak retak menggunakan CNN  
**Jenis Proyek:** Computer Vision / Deep Learning / Image Classification  

---

## Tujuan Proyek

Tujuan utama dari proyek ini adalah:

1. Membuat model klasifikasi citra berbasis CNN.
2. Membedakan gambar beton retak dan tidak retak.
3. Melakukan preprocessing citra agar kualitas gambar lebih baik.
4. Menggunakan metode **CLAHE** untuk meningkatkan kontras citra.
5. Melatih model CNN dengan data gambar.
6. Mengevaluasi performa model menggunakan grafik akurasi, loss, confusion matrix, dan classification report.
7. Menunjukkan bahwa CNN dapat digunakan untuk mendukung proses deteksi visual pada kerusakan beton.

---

## Dataset

Dataset yang digunakan adalah dataset citra beton yang terdiri dari dua kelas:

- **Crack / Retak**
- **Non-Crack / Tidak Retak**

Sumber dataset:

```text
https://data.mendeley.com/datasets/5y9wdsg2zt/2
```

Pada notebook ini, jumlah data yang digunakan mengikuti aturan 2 digit terakhir NIM. Karena 2 digit terakhir NIM adalah **02**, maka program mengambil **2 citra dari masing-masing kelas**.

Total data yang digunakan:

```text
2 citra retak + 2 citra tidak retak = 4 citra
```

Catatan: jumlah data yang sangat kecil dapat menyebabkan model mudah mengalami overfitting. Untuk penggunaan yang lebih serius, jumlah data perlu diperbanyak agar model dapat belajar pola retakan dengan lebih stabil.

---

## Teknologi yang Digunakan

Proyek ini dibuat menggunakan beberapa library Python berikut:

- Python
- OpenCV
- NumPy
- Matplotlib
- TensorFlow
- Keras
- Scikit-Learn

---

## Alur Pengerjaan

### 1. Import Library

Library utama yang digunakan:

- `OpenCV` untuk membaca dan memproses gambar.
- `NumPy` untuk pengolahan array.
- `Matplotlib` untuk visualisasi.
- `TensorFlow/Keras` untuk membangun model CNN.
- `Scikit-Learn` untuk membagi data dan evaluasi model.

---

### 2. Data Loading

Dataset dimuat dari Google Drive dengan dua folder utama:

```text
retak
tidak_retak
```

Setiap gambar dibaca menggunakan OpenCV, kemudian diubah ukurannya menjadi:

```text
128 x 128 piksel
```

Ukuran ini digunakan agar semua gambar memiliki dimensi yang sama sebelum masuk ke model CNN.

---

### 3. Preprocessing dan Image Enhancement

Tahap preprocessing dilakukan untuk meningkatkan kualitas citra sebelum proses training.

Metode yang digunakan:

```text
CLAHE - Contrast Limited Adaptive Histogram Equalization
```

CLAHE diterapkan pada ruang warna **LAB**, khususnya pada channel luminance. Tujuannya adalah meningkatkan kontras gambar agar fitur retakan lebih terlihat jelas.

Tahapan preprocessing:

1. Konversi gambar dari BGR ke LAB.
2. Pisahkan channel L, A, dan B.
3. Terapkan CLAHE pada channel L.
4. Gabungkan kembali channel gambar.
5. Konversi ke RGB.
6. Normalisasi nilai piksel ke rentang 0 sampai 1.

---

### 4. Visualisasi Sebelum dan Sesudah Enhancement

Notebook menampilkan perbandingan gambar sebelum dan sesudah enhancement.

Hasil yang terlihat:

- Citra asli memiliki tekstur retakan yang lebih samar.
- Citra setelah CLAHE memiliki kontras yang lebih jelas.
- Histogram setelah enhancement lebih menyebar, sehingga detail tekstur menjadi lebih kuat.

---

### 5. Arsitektur Model CNN

Model CNN yang digunakan terdiri dari:

- Convolution Layer pertama dengan 32 filter.
- Max Pooling Layer pertama.
- Convolution Layer kedua dengan 64 filter.
- Max Pooling Layer kedua.
- Flatten Layer.
- Dense Layer dengan 64 neuron.
- Output Layer dengan 1 neuron menggunakan aktivasi sigmoid.

Arsitektur model:

```python
model = Sequential([
    Conv2D(32, (3, 3), activation='relu', input_shape=(128, 128, 3)),
    MaxPooling2D(2, 2),

    Conv2D(64, (3, 3), activation='relu'),
    MaxPooling2D(2, 2),

    Flatten(),
    Dense(64, activation='relu'),
    Dense(1, activation='sigmoid')
])
```

Model menggunakan:

```text
Optimizer : Adam
Loss      : Binary Crossentropy
Metric    : Accuracy
```

Binary crossentropy digunakan karena proyek ini merupakan klasifikasi biner, yaitu retak dan tidak retak.

---

## Split Data

Data dibagi menjadi tiga bagian:

```text
70% Training
15% Validation
15% Testing
```

Pembagian data dilakukan menggunakan `train_test_split` dari Scikit-Learn.

---

## Training Model

Model dilatih selama:

```text
20 Epoch
```

Selama proses training, notebook menampilkan perkembangan:

- Training accuracy
- Validation accuracy
- Training loss
- Validation loss

Berdasarkan hasil pada notebook, akurasi training meningkat hingga mencapai nilai sangat tinggi. Namun, karena jumlah data yang digunakan sangat sedikit, terdapat indikasi **overfitting**.

---

## Evaluasi Model

Evaluasi dilakukan menggunakan:

1. Grafik akurasi terhadap epoch.
2. Grafik loss terhadap epoch.
3. Confusion matrix.
4. Classification report.

Evaluasi ini digunakan untuk melihat kemampuan model dalam membedakan kelas retak dan tidak retak.

---

## Kesimpulan

Berdasarkan hasil proyek:

1. Metode **CLAHE** membantu memperjelas fitur retakan pada citra beton.
2. CNN dapat digunakan untuk klasifikasi citra retak dan tidak retak.
3. Model dapat belajar dari data training, tetapi jumlah dataset yang sangat sedikit menyebabkan potensi overfitting.
4. Untuk pengembangan lebih lanjut, dataset perlu diperbanyak agar model lebih akurat dan lebih stabil saat digunakan pada data baru.
5. Proyek ini menunjukkan penerapan dasar Deep Learning untuk kasus klasifikasi kerusakan beton berbasis gambar.

---

## Cara Menjalankan Proyek

### 1. Clone Repository

```bash
git clone https://github.com/username/nama-repository.git
cd nama-repository
```

### 2. Install Library

Install library yang dibutuhkan:

```bash
pip install numpy opencv-python matplotlib scikit-learn tensorflow
```

### 3. Buka Notebook

Jalankan file notebook:

```text
Klasifikasi Retak vs Tidak Retak Menggunakan CNN.ipynb
```

Notebook dapat dijalankan melalui:

- Google Colab
- Jupyter Notebook
- VS Code dengan ekstensi Jupyter

### 4. Atur Path Dataset

Sesuaikan path dataset pada bagian berikut:

```python
crack_imgs, crack_lbls = load_images('/content/drive/MyDrive/dataset_retakdantidakretak/retak', 1)
non_imgs, non_lbls = load_images('/content/drive/MyDrive/dataset_retakdantidakretak/tidak_retak', 0)
```

Pastikan folder dataset sudah sesuai dengan lokasi penyimpanan di Google Drive atau komputer lokal.

---

## Struktur Repository yang Disarankan

```text
Klasifikasi-Retak-CNN/
│
├── Klasifikasi Retak vs Tidak Retak Menggunakan CNN.ipynb
├── README.md
└── dataset/
    ├── retak/
    └── tidak_retak/
```

Catatan: jika ukuran dataset terlalu besar, dataset tidak harus diupload langsung ke GitHub. Dataset dapat disimpan di Google Drive atau cukup dicantumkan sumber datasetnya pada README.

---

## Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:

1. Menambah jumlah dataset agar model lebih stabil.
2. Menggunakan data augmentation untuk memperbanyak variasi gambar.
3. Menambahkan dropout untuk mengurangi overfitting.
4. Menggunakan model transfer learning seperti MobileNetV2, VGG16, atau ResNet.
5. Membuat aplikasi web sederhana untuk upload gambar dan prediksi otomatis.
6. Menyimpan model hasil training dalam format `.h5` atau `.keras`.

---

## Author

**Aidil Farhan Rares**

Proyek ini dibuat sebagai implementasi pembelajaran Computer Vision dan Deep Learning untuk klasifikasi citra retak dan tidak retak pada beton menggunakan CNN.
