# 🛒 Tokopedia Product Reviews Sentiment Analysis

Proyek analisis sentimen berbasis **Natural Language Processing (NLP)** dan **Machine Learning** untuk mengklasifikasikan sentimen ulasan produk Tokopedia (dataset mentah 20.000 ulasan) ke dalam kategori sentimen secara otomatis.

---

## 📌 Ringkasan Proyek (Project Overview)
Dalam platform e-commerce, ulasan pengguna sangat penting untuk memahami kepuasan pelanggan terhadap produk maupun layanan penjual. Proyek ini berfokus pada pembangunan pipeline *end-to-end* pengolahan data teks tidak terstruktur (*dirty/raw reviews*) hingga tahap evaluasi performa model klasifikasi machine learning.

### 🎯 Tujuan Utama:
1. Melakukan pembersihan data teks (*text preprocessing*) pada ulasan kotor/tidak terstruktur.
2. Mengekstrak fitur teks menggunakan metode pembobotan kata (TF-IDF / Vectorization).
3. Melatih dan menguji model klasifikasi (Machine Learning).
4. Mengevaluasi performa model menggunakan metrik klasifikasi standar (*Accuracy, Precision, Recall, F1-Score*).

---

## 🛠️ Alur Pemrosesan (Data & ML Pipeline)

1. **Exploratory Data Analysis (EDA)**
   - Pengecekan distribusi nilai ulasan (*ratings/labels*).
   - Penanganan nilai kosong (*missing values*) dan duplikasi data.
2. **Text Preprocessing & Cleaning**
   - **Case Folding**: Mengubah seluruh teks menjadi huruf kecil (*lowercase*).
   - **Data Cleaning**: Menghapus URL, mention, karakter khusus, tanda baca, angka, dan emoji.
   - **Tokenization**: Memecah kalimat menjadi token/kata.
   - **Stopword Removal**: Menghilangkan kata-kata umum yang tidak bermakna sentimen (misal: *yang, di, dan, ke*).
   - **Stemming / Normalisasi**: Mengubah kata berimbuhan ke bentuk kata dasar.
3. **Feature Extraction**
   - Menggunakan **TF-IDF Vectorizer** (*Term Frequency - Inverse Document Frequency*) untuk merepresentasikan teks ke dalam matriks numerik berbobot.
4. **Model Training & Evaluation**
   - Pembagian dataset menjadi data latih (*train*) dan data uji (*test*).
   - Pelatihan algoritma klasifikasi (seperti Naive Bayes / Logistic Regression / SVM).
   - Evaluasi menggunakan *Confusion Matrix* dan *Classification Report*.

---

## 📂 Struktur Repositori

```text
├── Coding_UASML.py                       # Script utama preprocessing, training & evaluasi
├── tokopedia_reviews_dirty_20.000.csv    # Dataset ulasan Tokopedia (20.000 baris)
├── Laporan UAS.pdf                       # Dokumentasi laporan analisis & hasil eksperimen
├── requirements.txt                      # Daftar dependensi library Python
└── README.md                             # Dokumentasi proyek
