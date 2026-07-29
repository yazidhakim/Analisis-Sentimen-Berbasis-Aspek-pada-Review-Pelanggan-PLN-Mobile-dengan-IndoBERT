<!-- =========================================================
     README — ABSA PLN Mobile dengan IndoBERT
     Ganti bagian <USERNAME_GITHUB>, <NAMA_REPOSITORY>, dan URL
     sesuai dengan repository yang digunakan.
========================================================== -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0F172A,45:1D4ED8,100:06B6D4&text=ABSA%20PLN%20Mobile&fontColor=FFFFFF&fontSize=46&fontAlignY=38&desc=Aspect-Based%20Sentiment%20Analysis%20menggunakan%20IndoBERT&descAlignY=59&descSize=18&animation=fadeIn" alt="ABSA PLN Mobile Header"/>

Analisis Sentimen Berbasis Aspek pada Review PLN Mobile

Deteksi aspek dan klasifikasi sentimen ulasan berbahasa Indonesia menggunakan IndoBERT.

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=111827" alt="Hugging Face"/>
  <img src="https://img.shields.io/badge/Model-IndoBERT-16A34A?style=for-the-badge" alt="IndoBERT"/>
</p>

<p>
  <img src="https://img.shields.io/badge/Task-ABSA-7C3AED?style=flat-square" alt="ABSA"/>
  <img src="https://img.shields.io/badge/Aspects-3-0891B2?style=flat-square" alt="3 Aspects"/>
  <img src="https://img.shields.io/badge/Scenarios-4-F97316?style=flat-square" alt="4 Scenarios"/>
  <img src="https://img.shields.io/badge/Status-Academic%20Project-475569?style=flat-square" alt="Academic Project"/>
</p>

Ringkasan ·Dataset ·Metodologi ·Hasil ·Quick Start ·Inference

</div>

✨ Ringkasan Proyek

Proyek ini menerapkan Aspect-Based Sentiment Analysis (ABSA) pada ulasan pengguna aplikasi PLN Mobile menggunakan model IndoBERT. Berbeda dengan analisis sentimen umum yang hanya menghasilkan satu polaritas untuk seluruh ulasan, sistem ini dirancang untuk:

mendeteksi kategori aspek melalui Aspect Category Detection (ACD); dan

menentukan sentimen pada setiap aspek melalui Aspect Sentiment Classification (ASC).

<div align="center">
<table>
  <tr>
    <td align="center"><b>2.798</b><br/><sub>Data setelah filtering</sub></td>
    <td align="center"><b>3</b><br/><sub>Kategori aspek</sub></td>
    <td align="center"><b>4</b><br/><sub>Skenario eksperimen</sub></td>
    <td align="center"><b>98,94%</b><br/><sub>Accuracy terbaik</sub></td>
  </tr>
</table>
</div>

[!NOTE]Repository ini merupakan proyek akademik dan tidak berafiliasi secara resmi dengan PT PLN (Persero).

Aspek yang Dianalisis

Aspek

Cakupan Informasi

Contoh Ekspresi

📱 Aplikasi

fitur, login, antarmuka, performa, error

aplikasinya mudah digunakan

🧑‍🔧 Layanan

petugas, pengaduan, respons, gangguan

petugas cepat menanggapi laporan

💳 Pembayaran

tagihan, token, transaksi, metode bayar

pembayaran token sering gagal

🎯 Tujuan Penelitian

Mengimplementasikan IndoBERT untuk mendeteksi aspek pada ulasan pelanggan PLN Mobile.

Mengklasifikasikan sentimen positif atau negatif pada setiap aspek yang terdeteksi.

Membandingkan representasi input fulltext dan span.

Membandingkan strategi fine-tuning freeze dan unfreeze.

Membandingkan classifier head 1 layer dan 2 layer.

Mengevaluasi performa menggunakan accuracy, precision, recall, Micro F1, dan Macro F1.

🗃️ Dataset

Dataset diperoleh dari ulasan aplikasi PLN Mobile di Google Play Store melalui proses scraping, dilanjutkan dengan cleaning, anotasi manual oleh dua anotator, serta filtering label.

Ringkasan Dataset

Informasi

Nilai

Data hasil anotasi

2.800 ulasan

Data setelah filtering

2.798 ulasan

Data latih

2.238 ulasan — 80%

Data validasi

280 ulasan — 10%

Data uji

280 ulasan — 10%

Representasi teks

Fulltext dan Span

Kelas sentimen

Positif dan Negatif

Label sentimen netral diubah menjadi null agar tidak dilibatkan pada pelatihan ASC. Ulasan yang tidak lagi mempunyai aspek setelah filtering dikeluarkan dari dataset.

Distribusi Kemunculan Aspek

Aspek

Jumlah

Proporsi

Visual

Aplikasi

1.918

50,4%

████████████████████

Layanan

1.294

34,0%

██████████████

Pembayaran

592

15,6%

██████

Contoh Struktur Data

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

[!IMPORTANT]Dataset berisi ulasan pengguna. Publikasi dan distribusi data perlu memperhatikan ketentuan sumber data, privasi, serta etika penelitian.

🔎 Fulltext vs Span

<table>
<tr>
<td width="50%" valign="top">

Fulltext

Model menerima keseluruhan isi ulasan sehingga dapat memahami hubungan antarkata dan konteks kalimat secara menyeluruh.

Aplikasi PLN Mobile sangat membantu,
tetapi pembayaran token sering gagal.

Kelebihan: konteks lebih lengkap.Tantangan: informasi dari beberapa aspek dapat saling memengaruhi.

</td>
<td width="50%" valign="top">

Span

Model hanya menerima potongan teks yang secara langsung berkaitan dengan aspek atau opini tertentu.

aplikasi sangat membantu
pembayaran token sering gagal

Kelebihan: informasi lebih fokus.Tantangan: konteks di luar potongan teks dapat hilang.

</td>
</tr>
</table>

🧪 Skenario Pemodelan

Skenario

Input

Formulasi

Output

ACD Fulltext

Ulasan lengkap

Multi-label

Keberadaan tiga aspek

ACD Span

Potongan teks

Single-label

Satu kategori aspek

ASC Fulltext

Ulasan lengkap

Multi-label + mask

Sentimen tiap aspek tersedia

ASC Span

Potongan teks

Binary classification

Positif atau negatif

<details>
<summary><b>Detail loss function dan fungsi aktivasi</b></summary>
<br/>

Skenario

Loss

Konversi Logits

ACD Fulltext

BCEWithLogitsLoss(pos_weight=...)

Sigmoid + threshold 0.5

ACD Span

CrossEntropyLoss(weight=...)

Softmax / Argmax

ASC Fulltext

BCEWithLogitsLoss(pos_weight=...) + label_mask

Sigmoid + threshold 0.5

ASC Span

CrossEntropyLoss(weight=...)

Softmax / Argmax

</details>

🧭 Metodologi

flowchart LR
    A([Mulai]) --> B[Scraping Ulasan]
    B --> C[Cleaning Teks]
    C --> D[Anotasi Manual]
    D --> E[Filtering Label]
    E --> F[Exploratory Data Analysis]
    F --> G[Split 80 : 10 : 10]

    G --> H1[ACD Fulltext]
    G --> H2[ACD Span]
    G --> H3[ASC Fulltext]
    G --> H4[ASC Span]

    H1 --> I[Fine-tuning IndoBERT]
    H2 --> I
    H3 --> I
    H4 --> I

    I --> J[Evaluasi Model]
    J --> K[Stratified 5-Fold]
    K --> L[Error Analysis]
    L --> M[Inference]
    M --> N([Selesai])

    classDef data fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E;
    classDef model fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95;
    classDef eval fill:#DCFCE7,stroke:#16A34A,color:#14532D;
    class B,C,D,E,F,G data;
    class H1,H2,H3,H4,I model;
    class J,K,L,M eval;

Konfigurasi Dasar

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

Fine-tuning

Freeze dan Unfreeze

Classifier head

1 layer dan 2 layer

Freeze dan Unfreeze

FREEZE
Input → Tokenizer → IndoBERT Encoder 🔒 → Classifier Head 🔓 → Prediction

UNFREEZE
Input → Tokenizer → IndoBERT Encoder 🔓 → Classifier Head 🔓 → Prediction

Pada strategi freeze, bobot encoder IndoBERT tidak diperbarui. Pada strategi unfreeze, seluruh parameter encoder dan classifier head diperbarui agar model dapat beradaptasi dengan karakteristik ulasan PLN Mobile.

🏆 Hasil Eksperimen

Performa Terbaik per Skenario

Skenario

Fine-tuning

Head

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

<div align="center">

🥇 Konfigurasi Terbaik Keseluruhan

ASC Fulltext · Unfreeze · Classifier Head 1 Layer

<img src="https://img.shields.io/badge/Accuracy-98.94%25-16A34A?style=for-the-badge" alt="Accuracy 98.94%"/>
<img src="https://img.shields.io/badge/Macro%20F1-98.85%25-0284C7?style=for-the-badge" alt="Macro F1 98.85%"/>

</div>

Temuan Utama

ACD Span unggul untuk deteksi aspek. Potongan teks membuat model lebih fokus pada informasi yang berkaitan langsung dengan kategori aspek.

ASC Fulltext unggul untuk klasifikasi sentimen. Konteks ulasan yang lengkap membantu model memahami polaritas pada setiap aspek.

Unfreeze lebih konsisten daripada freeze. Pembaruan seluruh parameter IndoBERT membantu model beradaptasi dengan domain PLN Mobile.

Head lebih kompleks tidak selalu lebih baik. Representasi IndoBERT sudah cukup informatif sehingga 1 layer dapat menghasilkan performa terbaik pada beberapa skenario.

Stratified 5-Fold Cross Validation

Validasi silang diterapkan pada konfigurasi terbaik: ASC Fulltext + Unfreeze + 1 Layer.

Metrik

Rata-rata

Standar Deviasi

Accuracy

0,9824

0,0043

Macro F1

0,9802

0,0047

Nilai standar deviasi yang rendah menunjukkan bahwa performa model relatif stabil pada beberapa variasi pembagian data.

🛠️ Tech Stack

<div align="center">

Data & Analysis

Modeling

Evaluation

Environment

pandas

PyTorch

scikit-learn

Kaggle Notebook

NumPy

Transformers

Confusion Matrix

Google Colab

Matplotlib

IndoBERT

Classification Report

Jupyter Notebook

Google Play Scraper

AdamW

Stratified K-Fold

GPU / CUDA

</div>

📁 Struktur Repositori

Sesuaikan bagian ini dengan nama file dan folder aktual pada repository.

.
├── data/
│   ├── raw/                         # Data hasil scraping
│   ├── processed/                   # Data setelah cleaning dan filtering
│   └── absa_dataset.json            # Dataset hasil anotasi
│
├── notebooks/
│   ├── 01_scraping.ipynb
│   ├── 02_preprocessing_eda.ipynb
│   ├── 03_training_experiment.ipynb
│   ├── 04_kfold_validation.ipynb
│   └── 05_inference.ipynb
│
├── src/
│   ├── dataset.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── inference.py
│
├── models/                          # Checkpoint model
├── results/                         # Metrik dan visualisasi
├── requirements.txt
├── LICENSE
└── README.md

🚀 Quick Start

1. Clone Repository

git clone https://github.com/<USERNAME_GITHUB>/<NAMA_REPOSITORY>.git
cd <NAMA_REPOSITORY>

2. Buat Virtual Environment

python -m venv .venv

<details>
<summary><b>Aktivasi virtual environment</b></summary>
<br/>

Windows

.venv\Scripts\activate

Linux / macOS

source .venv/bin/activate

</details>

3. Instal Dependensi

pip install -r requirements.txt

Apabila requirements.txt belum tersedia:

pip install torch transformers scikit-learn pandas numpy matplotlib tqdm google-play-scraper

4. Sesuaikan Path

DATA_PATH = "data/absa_dataset.json"
MODEL_OUTPUT_PATH = "models/best_model.pt"
RESULT_OUTPUT_PATH = "results/"

5. Jalankan Pipeline

Scraping → Cleaning → Labelling → Filtering → EDA
→ Training → Evaluation → K-Fold → Inference

[!TIP]Gunakan GPU untuk mempercepat proses fine-tuning IndoBERT.

🔮 Contoh Inference

Input

review = "Aplikasinya mudah digunakan, tetapi pembayaran token sering gagal."

hasil = predict_absa(review)
print(hasil)

Output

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

Nama fungsi dan format keluaran perlu disesuaikan dengan implementasi inference pada repository.

📏 Evaluasi Model

Metrik

Fungsi

Accuracy

Mengukur proporsi seluruh prediksi yang benar

Precision

Mengukur ketepatan prediksi pada suatu kelas

Recall

Mengukur kemampuan menemukan seluruh data pada kelas terkait

Micro F1

Menggabungkan seluruh prediksi sebagai satu kesatuan

Macro F1

Memberikan bobot yang setara pada setiap kelas atau aspek

Macro F1 digunakan sebagai pertimbangan utama dalam pemilihan konfigurasi karena distribusi aspek dan sentimen pada dataset tidak seimbang.

⚠️ Keterbatasan

Aspek dibatasi pada aplikasi, layanan, dan pembayaran.

Sentimen hanya terdiri dari positif dan negatif.

Model utama terbatas pada IndoBERT.

Span diperoleh dari anotasi manual, bukan ekstraksi otomatis.

Kesalahan masih dapat terjadi pada ulasan ambigu, aspek implisit, bahasa tidak baku, atau ulasan multi-aspek dengan polaritas berbeda.

🗺️ Roadmap Pengembangan

Menambah kategori aspek lain.

Mempertahankan kelas sentimen netral.

Membandingkan IndoBERT dengan transformer Indonesia lainnya.

Menerapkan partial freezing pada encoder.

Mengembangkan ekstraksi span otomatis.

Membuat demo dengan Streamlit, FastAPI, atau Gradio.

Menambahkan unit testing dan workflow CI/CD
