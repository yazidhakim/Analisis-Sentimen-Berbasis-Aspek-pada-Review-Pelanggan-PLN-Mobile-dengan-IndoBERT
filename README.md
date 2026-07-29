div align="center">

Analisis Sentimen Berbasis Aspek pada Review PLN Mobile dengan IndoBERT

Implementasi Aspect-Based Sentiment Analysis (ABSA) untuk mendeteksi kategori aspek dan mengklasifikasikan sentimen pada ulasan pengguna PLN Mobile.



</div>

Tentang Proyek

Proyek ini merupakan implementasi tugas akhir mengenai Aspect-Based Sentiment Analysis (ABSA) pada ulasan pelanggan aplikasi PLN Mobile menggunakan model IndoBERT.

Berbeda dengan analisis sentimen biasa yang hanya menghasilkan satu sentimen untuk keseluruhan ulasan, ABSA mampu memberikan informasi yang lebih rinci dengan:

mendeteksi aspek yang dibahas dalam ulasan melalui Aspect Category Detection (ACD); dan

menentukan polaritas sentimen pada setiap aspek melalui Aspect Sentiment Classification (ASC).

Tiga kategori aspek yang digunakan dalam penelitian ini adalah:

Aplikasi — performa, fitur, login, antarmuka, error, dan pengalaman penggunaan aplikasi;

Layanan — pelayanan petugas, pengaduan, respons, penanganan gangguan, dan komunikasi;

Pembayaran — pembayaran tagihan, pembelian token, transaksi, metode pembayaran, dan kegagalan transaksi.

Catatan: Proyek ini dibuat untuk keperluan akademik dan tidak berafiliasi secara resmi dengan PT PLN (Persero).

Tujuan

Proyek ini bertujuan untuk:

mengimplementasikan IndoBERT untuk mendeteksi kategori aspek pada ulasan PLN Mobile;

mengimplementasikan IndoBERT untuk menentukan sentimen positif atau negatif pada setiap aspek;

membandingkan representasi input fulltext dan span;

membandingkan strategi fine-tuning freeze dan unfreeze;

membandingkan classifier head 1 layer dan 2 layer; serta

mengevaluasi model menggunakan accuracy, precision, recall, Micro F1, dan Macro F1.

Dataset

Dataset dikumpulkan dari ulasan aplikasi PLN Mobile di Google Play Store melalui proses scraping. Data kemudian dibersihkan dan dianotasi secara manual oleh dua anotator.

Ringkasan Dataset

Informasi

Nilai

Data hasil anotasi

2.800 ulasan

Data setelah filtering

2.798 ulasan

Data latih

2.238 ulasan (80%)

Data validasi

280 ulasan (10%)

Data uji

280 ulasan (10%)

Kategori aspek

Aplikasi, Layanan, Pembayaran

Kelas sentimen

Positif dan Negatif

Label sentimen netral diubah menjadi null agar tidak dilibatkan pada pelatihan ASC. Ulasan yang tidak lagi mempunyai aspek setelah proses filtering dihapus dari dataset.

Distribusi Aspek

Aspek

Jumlah Kemunculan

Proporsi

Aplikasi

1.918

50,4%

Layanan

1.294

34,0%

Pembayaran

592

15,6%

Contoh Struktur JSON

{
  "clean_content": "aplikasinya mudah digunakan tetapi pembayaran token sering gagal",
  "aplikasi": {
    "text": "aplikasinya mudah digunakan",
    "polarity": "positif"
  },
  "layanan": null,
  "pembayaran": {
    "text": "pembayaran token sering gagal",
    "polarity": "negatif"
  }
}

Karena dataset berisi ulasan pengguna, pastikan proses publikasi dan distribusinya tetap memperhatikan ketentuan sumber data, privasi, dan etika penelitian.

Representasi Teks

Fulltext

Model menerima keseluruhan isi ulasan sebagai input sehingga dapat mempelajari konteks kalimat secara menyeluruh.

Aplikasi PLN Mobile sangat membantu, tetapi pembayaran token sering gagal.

Span

Model hanya menerima potongan teks yang secara langsung merepresentasikan aspek atau opini tertentu.

aplikasi sangat membantu
pembayaran token sering gagal

Skenario Pemodelan

Empat skenario eksperimen yang digunakan adalah:

Skenario

Input

Formulasi

Output

ACD Fulltext

Ulasan lengkap

Multi-label classification

Keberadaan aspek aplikasi, layanan, dan pembayaran

ACD Span

Potongan teks

Single-label classification

Satu kategori aspek

ASC Fulltext

Ulasan lengkap

Multi-label classification dengan mask

Sentimen setiap aspek yang tersedia

ASC Span

Potongan teks

Single-label/binary classification

Sentimen positif atau negatif

Fungsi Aktivasi dan Loss

ACD Fulltext: BCEWithLogitsLoss dengan pos_weight, kemudian sigmoid dan threshold 0.5.

ACD Span: CrossEntropyLoss dengan class_weight, kemudian softmax/argmax.

ASC Fulltext: BCEWithLogitsLoss dengan pos_weight dan label_mask, kemudian sigmoid dan threshold 0.5.

ASC Span: CrossEntropyLoss dengan class_weight, kemudian softmax/argmax.

Alur Penelitian

flowchart TD
    A[Scraping Ulasan PLN Mobile] --> B[Cleaning Teks]
    B --> C[Anotasi Aspek, Span, dan Sentimen]
    C --> D[Filtering Label]
    D --> E[Exploratory Data Analysis]
    E --> F[Pembagian Train, Validation, dan Test]
    F --> G1[ACD Fulltext]
    F --> G2[ACD Span]
    F --> G3[ASC Fulltext]
    F --> G4[ASC Span]
    G1 --> H[Fine-tuning IndoBERT]
    G2 --> H
    G3 --> H
    G4 --> H
    H --> I[Evaluasi Model]
    I --> J[Stratified 5-Fold Cross Validation]
    J --> K[Error Analysis dan Inference]

Konfigurasi Eksperimen

Parameter

Nilai

Pre-trained model

indobenchmark/indobert-base-p1

Maximum sequence length

128 token

Learning rate

2e-5

Batch size

32

Epoch

5

Optimizer

AdamW

Weight decay

0,01

Scheduler

Linear Warmup Scheduler

Warmup steps

10% dari total training steps

Fine-tuning strategy

Freeze dan Unfreeze

Classifier head

1 layer dan 2 layer

Pada strategi freeze, parameter encoder IndoBERT tidak diperbarui dan pelatihan difokuskan pada classifier head. Pada strategi unfreeze, seluruh parameter encoder dan classifier head diperbarui menggunakan dataset target.

Hasil Eksperimen

Konfigurasi Terbaik Setiap Skenario

Skenario

Strategi Terbaik

Classifier Head

Accuracy

Micro F1

Macro F1

ACD Fulltext

Unfreeze

2 layer

0,8810

0,8660

0,8596

ACD Span

Unfreeze

1 layer

0,9680

0,9520

0,9523

ASC Fulltext

Unfreeze

1 layer

0,9894

—

0,9885

ASC Span

Unfreeze

1 layer

0,9680

—

0,9674

Temuan Utama

ACD Span memberikan performa deteksi aspek terbaik karena model menerima potongan teks yang lebih terfokus pada aspek tertentu.

ASC Fulltext memberikan performa klasifikasi sentimen terbaik karena model dapat menggunakan konteks ulasan secara lebih menyeluruh.

Strategi unfreeze secara umum menghasilkan performa yang lebih baik daripada freeze.

Classifier head yang lebih kompleks tidak selalu meningkatkan performa karena representasi kontekstual IndoBERT sudah cukup informatif.

Stratified 5-Fold Cross Validation

Validasi silang dilakukan pada konfigurasi terbaik, yaitu ASC Fulltext + Unfreeze + 1 Layer.

Metrik

Rata-rata

Standar Deviasi

Accuracy

0,9824

0,0043

Macro F1

0,9802

0,0047

Standar deviasi yang rendah menunjukkan bahwa performa model relatif stabil pada beberapa variasi pembagian data.

Teknologi yang Digunakan

Python

PyTorch

Hugging Face Transformers

IndoBERT

scikit-learn

pandas dan NumPy

Matplotlib

Google Play Scraper

Kaggle Notebook atau Google Colab

Struktur Repositori yang Disarankan

Sesuaikan nama file pada bagian ini dengan struktur aktual repositori.

.
├── data/
│   ├── raw/                     # Data hasil scraping
│   ├── processed/               # Data setelah cleaning dan filtering
│   └── absa_dataset.json        # Dataset berlabel
├── notebooks/
│   ├── 01_scraping.ipynb
│   ├── 02_preprocessing_eda.ipynb
│   ├── 03_training_experiment.ipynb
│   ├── 04_kfold_validation.ipynb
│   └── 05_inference.ipynb
├── src/
│   ├── dataset.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── inference.py
├── models/                      # Checkpoint model
├── results/                     # Hasil evaluasi dan visualisasi
├── requirements.txt
└── README.md

Instalasi

1. Clone Repository

git clone <URL_REPOSITORY_ANDA>
cd <NAMA_REPOSITORY>

2. Buat Virtual Environment

python -m venv .venv

Aktivasi pada Windows:

.venv\Scripts\activate

Aktivasi pada Linux/macOS:

source .venv/bin/activate

3. Instal Dependensi

pip install -r requirements.txt

Apabila requirements.txt belum tersedia, dependensi utama dapat diinstal dengan:

pip install torch transformers scikit-learn pandas numpy matplotlib tqdm google-play-scraper

Menjalankan Eksperimen

Implementasi penelitian dikembangkan menggunakan notebook. Urutan eksekusi yang disarankan adalah:

jalankan notebook scraping untuk mengumpulkan ulasan;

lakukan cleaning, anotasi, dan filtering label;

jalankan EDA dan pembagian dataset;

jalankan eksperimen ACD dan ASC;

pilih konfigurasi berdasarkan Macro F1 terbaik;

jalankan Stratified K-Fold Cross Validation; dan

lakukan inference serta error analysis.

Sebelum menjalankan notebook, sesuaikan variabel lokasi data dan output model, misalnya:

DATA_PATH = "data/absa_dataset.json"
MODEL_OUTPUT_PATH = "models/best_model.pt"
RESULT_OUTPUT_PATH = "results/"

Penggunaan GPU sangat disarankan untuk mempercepat proses fine-tuning IndoBERT.

Contoh Inference

review = "Aplikasinya mudah digunakan, tetapi pembayaran token sering gagal."

hasil = predict_absa(review)
print(hasil)

Contoh keluaran:

{
  "ulasan": "Aplikasinya mudah digunakan, tetapi pembayaran token sering gagal.",
  "prediksi": [
    {
      "aspek": "aplikasi",
      "sentimen": "positif"
    },
    {
      "aspek": "pembayaran",
      "sentimen": "negatif"
    }
  ]
}

Nama fungsi dan format keluaran perlu disesuaikan dengan implementasi inference pada repositori.

Evaluasi

Metrik yang digunakan meliputi:

Accuracy untuk mengukur proporsi prediksi yang benar;

Precision untuk mengukur ketepatan prediksi kelas;

Recall untuk mengukur kemampuan menemukan seluruh data pada kelas terkait;

Micro F1 untuk mengevaluasi performa berdasarkan gabungan seluruh prediksi; dan

Macro F1 untuk memberikan bobot evaluasi yang sama pada setiap kelas atau aspek.

Macro F1 digunakan sebagai pertimbangan utama dalam pemilihan konfigurasi terbaik karena distribusi aspek dan sentimen pada dataset tidak seimbang.

Keterbatasan

Aspek yang dianalisis hanya mencakup aplikasi, layanan, dan pembayaran.

Klasifikasi sentimen dibatasi menjadi positif dan negatif.

Model yang dibandingkan hanya menggunakan IndoBERT dengan strategi freeze dan unfreeze.

Span yang digunakan berasal dari hasil anotasi manual, bukan hasil ekstraksi span otomatis.

Model masih dapat mengalami kesalahan pada ulasan ambigu, aspek implisit, bahasa tidak baku, dan ulasan yang membahas banyak aspek dengan sentimen berbeda.

Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:

menambahkan kategori aspek lain, seperti gangguan listrik, informasi tagihan, atau fitur pengaduan;

mempertahankan kelas sentimen netral atau menambahkan kelas campuran;

membandingkan IndoBERT dengan IndoBERT-large, RoBERTa berbahasa Indonesia, atau model transformer lainnya;

menerapkan partial freezing pada beberapa layer encoder;

membangun ekstraksi span otomatis;

memperluas jumlah dan variasi data; serta

mengembangkan aplikasi demo menggunakan Streamlit, FastAPI, atau Gradio.

Penulis

Muhammad Yazid HakimProgram Studi Sarjana Sains DataFakultas Informatika, Universitas TelkomBandung, Indonesia
