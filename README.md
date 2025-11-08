# Dataset — Tugas 2 UTS: Temu Kembali Informasi

[![GitHub Repo](https://img.shields.io/badge/repo-Dataset--Narkotika_157-blue?logo=github)](https://github.com/RafiFirnanda/Dataset-Narkotika_157)
[![GitHub Stars](https://img.shields.io/github/stars/RafiFirnanda/Dataset-Narkotika_157?style=social)](https://github.com/RafiFirnanda/Dataset-Narkotika_157)
[![Last commit](https://img.shields.io/github/last-commit/RafiFirnanda/Dataset-Narkotika_157)](https://github.com/RafiFirnanda/Dataset-Narkotika_157)
[![License](https://img.shields.io/badge/license-CC--BY--4.0-blue)](https://creativecommons.org/licenses/by/4.0/)
[![Health score](https://img.shields.io/badge/health-unknown-lightgrey)](https://github.com/RafiFirnanda/Dataset-Narkotika_157)

Versi dokumen: 1.0.0 — dibuat untuk kebutuhan Tugas 2 UTS pada mata kuliah Temu Kembali Informasi.

## Ringkasan singkat

Repository ini berisi (atau akan berisi) dataset yang digunakan untuk tugas pengujian dan pengembangan metode temu kembali informasi (Information Retrieval — IR). Dokumentasi ini bertujuan memberikan gambaran menyeluruh tentang struktur data, cara pemakaian, contoh kode, metrik evaluasi yang umum, serta panduan kontribusi.

## Isi dataset saat ini

Informasi aktual yang Anda berikan tentang isi folder `Dataset/`:

- Nama file (arsip): `Dataset/Narkotika.zip`
- Isi arsip: 50 file PDF — putusan pengadilan (putusan Mahkamah Agung / putusan terkait yang berasal dari PN Yogyakarta) tentang perkara pidana narkotika.

Catatan penting dan rekomendasi pemrosesan:

- Jenis dokumen: file PDF putusan. Beberapa PDF mungkin berupa hasil scan (gambar) sehingga memerlukan OCR (mis. Tesseract) untuk mengekstrak teks.
- Ekstraksi teks: gunakan alat seperti Apache Tika, pdfminer.six, atau kombinasi PDF -> OCR (Tesseract) -> post-processing untuk memperoleh teks mentah.
- Pra-pemrosesan teks: normalisasi (lowercase), penghilangan tanda baca, tokenisasi bahasa Indonesia, stopword removal dan stemming (Sastrawi) bila perlu untuk eksperimen IR.
- Metadata: apabila tersedia, simpan metadata per dokumen (nomor putusan, tanggal, pengadilan, ringkasan) untuk mempermudah pencarian dan evaluasi.

Pertimbangan hukum & etika:

- Verifikasi hak akses dan hak cipta: meskipun putusan pengadilan sering bersifat publik, selalu verifikasi kebijakan distribusi sebelum menyebarluaskan teks lengkap.
- PII: periksa apakah putusan mengandung informasi pribadi sensitif yang perlu dianonimkan sebelum publikasi atau pemrosesan lebih lanjut.

Jika Anda ingin, saya dapat menambahkan contoh skrip ekstraksi teks dari PDF (tanpa melakukan ekstraksi otomatis dalam repo), atau membuat skrip analisis ringkas untuk menghitung jumlah dokumen, rata-rata panjang dokumen (kata), dan top-k kata/entitas setelah Anda mengunggah hasil ekstraksi atau mengizinkan ekstraksi lokal.

## Sumber & Overview

Beberapa bagian dari ringkasan, struktur, dan rekomendasi dalam README ini mengadaptasi materi dan praktik dari repositori berikut:

- Dataset Narkotika (arsip utama): https://github.com/RafiFirnanda/Dataset-Narkotika_157.git
- Referensi overview & dokumen hukum: https://github.com/RafiFirnanda/projectLegalDocuments.git

Penjelasan singkat: repositori `projectLegalDocuments` menyediakan contoh dokumen hukum, struktur metadata, dan panduan yang membantu menyusun overview tentang tipe dokumen hukum dan praktik pemrosesan. Karena itu, beberapa bagian deskriptif dan terminologi di README ini diambil dan disesuaikan dari referensi tersebut. Jika Anda ingin menyertakan kutipan/acknowledgement yang lebih spesifik, atau menautkan file/halaman tertentu dari repo referensi, beri tahu saya dan saya akan menambahkannya.

## Tentang dataset (Asumsi dan tujuan)

Asumsi umum yang saya gunakan ketika menulis dokumentasi ini:
- Dataset berisi koleksi dokumen teks (mis. artikel berita, abstrak ilmiah, atau halaman web).
- Terdapat metadata per dokumen (id unik, judul/summary, isi teks, tanggal, sumber/url).
- Untuk keperluan IR mungkin juga tersedia himpunan query dan relevance judgments (qrels) untuk evaluasi.

Tujuan dataset:
- Menyediakan koleksi dokumen untuk eksperimen retrieval (indexing, ranking, snippet generation).
- Menyediakan pasangan query–relevansi untuk mengukur performa model retrieval.

Jika struktur sebenarnya berbeda, beri tahu dan saya akan perbarui README ini.

## Contoh pemakaian (Python)

Contoh minimal untuk memuat data, menampilkan ringkasan, dan membangun vektor TF–IDF sederhana:

```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer

# Baca CSV (ganti path jika perlu)
df = pd.read_csv('Dataset/documents.csv')
print(f"Jumlah dokumen: {len(df)}")
print(df.head())

# Contoh pipeline sederhana: TF-IDF
vectorizer = TfidfVectorizer(max_df=0.9, min_df=2, stop_words='english')
X = vectorizer.fit_transform(df['text'].fillna(''))
print('TF-IDF matrix shape:', X.shape)

# Simpel: ambil top-terms untuk dokumen pertama
feature_names = vectorizer.get_feature_names_out()
doc0 = X[0].toarray()[0]
top_n = 10
top_indices = doc0.argsort()[-top_n:][::-1]
print([feature_names[i] for i in top_indices])
```

Untuk bahasa Indonesia, gunakan daftar stopword Bahasa Indonesia dan tokeniser yang sesuai (mis. Sastrawi untuk stemming).

## Contoh pemakaian (R)

Contoh singkat menggunakan `readr` dan `quanteda`:

```r
library(readr)
library(quanteda)

docs <- read_csv('Dataset/documents.csv')
corp <- corpus(docs, text_field = 'text')
dfm <- dfm(corp, remove = stopwords('indonesian'), remove_punct = TRUE)
topfeatures(dfm, 20)
```

## Evaluasi IR — metrik yang direkomendasikan

- Precision@k (P@k)
- Recall@k
- Mean Average Precision (MAP)
- Normalized Discounted Cumulative Gain (NDCG)

Contoh singkat perhitungan MAP (pseudo-code / Python):

```python
def average_precision(relevant_list):
    # relevant_list: list of 1/0 ordered by system ranking
    num_rel = 0
    cum_prec = 0.0
    for i, rel in enumerate(relevant_list, start=1):
        if rel:
            num_rel += 1
            cum_prec += num_rel / i
    return cum_prec / num_rel if num_rel else 0.0
```

Untuk eksperimen skala penuh, pertimbangkan menggunakan trec_eval atau library Python seperti `pytrec_eval`.

## Contoh pipeline eksperimen singkat

1. Pra-proses (tokenisasi, lowercase, stopword removal, optional stemming)
2. Indeks (Whoosh, Elasticsearch, lucene, atau vektor sparse dengan scikit-learn)
3. Ranking (BM25, TF–IDF cosine, neural re-ranking)
4. Evaluasi (Precision@k, MAP, NDCG)

## Rekomendasi lisensi dataset

Untuk dataset, lisensi yang umum dipakai:
- CC BY 4.0 — izinkan penggunaan dan adaptasi dengan atribusi.
- CC0 — pelepasan ke domain publik.

Pilih lisensi yang sesuai dengan sumber data asli. README ini menampilkan badge CC-BY sebagai rekomendasi default.

## Privasi & etika

- Pastikan data tidak memuat informasi pribadi sensitif (PII). Jika dataset menyertakan PII, lakukan anonymization atau mintalah izin pemilik data.
- Catat hak cipta sumber asli (mis. artikel berita berhak cipta). Jangan mendistribusikan ulang konten yang dilindungi tanpa izin.

## Cara berkontribusi

- Jika Anda punya dokumen asli atau file dataset, tambahkan di folder `Dataset/` dan laporkan struktur file pada issue.
- Untuk penambahan otomatis README atau skrip statistik, buat pull request (PR) dengan:
  1. Deskripsi perubahan
  2. Contoh output (mis. head dari CSV)
  3. Test singkat atau skrip validasi

## Skrip/Perintah berguna (Try it)

Berikut beberapa perintah yang sering dipakai (Windows PowerShell):

```powershell
# Hitung baris pada CSV
(Get-Content .\Dataset\documents.csv).Length

# Tampilkan 10 baris pertama
Get-Content .\Dataset\documents.csv -TotalCount 10
```

Untuk membuat environment Python (direkomendasikan):

```powershell
# Buat virtualenv
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install pandas scikit-learn pytrec_eval
```

## FAQ singkat

Q: Folder `Dataset/` kosong, apa yang harus saya lakukan?
A: Upload file `documents.csv` atau `documents.jsonl` ke folder `Dataset/` dengan skema yang direkomendasikan. Setelah itu beri tahu saya nama file-nya — saya bisa update README otomatis.

Q: Saya punya qrels, bagaimana format yang benar?
A: Format TREC-style `qid 0 docid relevance` (tsv/spasi) atau CSV dengan kolom `qid,docid,relevance` adalah yang paling umum.

## Citation

Jika dataset ini Anda publikasikan, sertakan metadata publikasi (judul, penulis, tahun, DOI). Contoh citasi (template):

> Nama Penulis. (2025). Dataset Temu Kembali Informasi — Tugas 2 UTS. Zenodo (atau repositori lain). DOI:xxxx

## Kontak

Jika butuh penyesuaian README ini atau penambahan skrip bantu, beri tahu saya di issue atau langsung kirimkan file dataset. Saya bisa:
- Men-generate skrip eksplorasi otomatis (summary stats)
- Menambahkan contoh pipeline BM25/Elasticsearch
- Menyusun evaluasi lengkap menggunakan `pytrec_eval`

---

Terima kasih — README ini bersifat “living document”; saya akan bantu perbarui ketika Anda menambahkan file nyata atau memberikan detail tambahan.
