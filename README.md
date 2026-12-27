# Klasifikasi Peran Pekerjaan TI dari Deskripsi Lowongan Menggunakan Conv1D-BiLSTM

UAS Deep Learning, Jalu Muhammad Abror (231730009). Draft tugas kuliah, belum melalui peer review.

- DOI Zenodo: [10.5281/zenodo.25672886](https://doi.org/10.5281/zenodo.25672886)

## Pertanyaan penelitian
Seberapa besar pengaruh layer Conv1D dan BiLSTM terhadap macro-F1 pada klasifikasi 15 role TI, dibanding baseline TF-IDF + Logistic Regression?

## Dataset
[Job Title and Job Description Dataset](https://www.kaggle.com/datasets/kshitizregmi/jobs-and-job-description) (Kshitiz Regmi, Kaggle, versi 2, tercantum CC0). CSV tidak disertakan di repositori ini.
Setelah duplikat dibuang: 1.572 data latih, 337 validasi, 338 uji (stratified), 15 kelas.

## Cara menjalankan ulang
**Google Colab:** buka notebook, pilih runtime T4 GPU, upload `job_title_des.csv` ke panel Files, lalu Run all.

**Lokal:**
```bash
pip install -r requirements.txt jupyter
# letakkan job_title_des.csv di folder ini
jupyter notebook UAS_DL_231730009_Jalu_Muhammad_Abror_TI.ipynb
```

## Lingkungan run
`python 3.13.18 torch 2.14.1+cu130 sklearn 1.6.1 pandas 2.2.3 cuda seed 42 numpy 2.4.6 matplotlib 3.10.0` (Google Colab, GPU T4). Hasil di perangkat atau versi library lain bisa sedikit berbeda.

## Metode
- Teks diubah ke huruf kecil, nama role disamarkan menjadi `jobrole`, panjang maksimal 400 token, kosakata hanya dari data latih.
- Baseline TF-IDF memakai 400 token pertama yang sama dengan model deep learning.
- Model usulan: Embedding(128) → Conv1D(128, k=5) → MaxPool → BiLSTM(64) → global max pool → Dense(64) → 15 kelas.
- Adam (lr 1e-3, weight decay 1e-5), batch 32, maksimal 30 epoch, early stopping pada loss validasi (patience 5).

## Hasil pada data uji
| Model | Macro-F1 |
|---|---|
| Baseline TF-IDF + LogReg | 0,819 |
| Tanpa BiLSTM | 0,748 |
| Tanpa Conv1D | 0,747 |
| Conv1D + BiGRU | 0,677 |
| Usulan Conv1D + BiLSTM | 0,674 |

Precision, recall, jumlah parameter, waktu latih, kurva loss, dan confusion matrix ada di folder `hasil/` dan output notebook. Model usulan tidak mengungguli baseline.

## Penggunaan alat AI
Claude (Anthropic) digunakan untuk membantu memilih topik, merancang eksperimen, menulis kode notebook, menganalisis hasil dan contoh kesalahan, serta menyusun draf dokumentasi. Eksperimen dijalankan sendiri oleh penulis di Google Colab.
