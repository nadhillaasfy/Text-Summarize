# IndoSum Fold 01 — Ekspor CSV (data sumber, tanpa modifikasi)

Dibuat: 27 July 2026, 15:34

## Isi

| Berkas | Jumlah artikel | Ukuran |
|---|---|---|
| `indosum_fold01_train.csv` | 14,262 | 62.93 MB |
| `indosum_fold01_dev.csv` | 750 | 3.36 MB |
| `indosum_fold01_test.csv` | 3,762 | 16.48 MB |

## Format teks — HARAP DIBACA

Kolom `article_tokenized` dan `summary_tokenized` berisi **token terpisah spasi**,
persis seperti pada berkas JSONL asli IndoSum. Contoh:

> `Jakarta , CNN Indonesia - - Presiden menyatakan ...`

Spasi sebelum tanda baca **bukan kesalahan konversi**. Tokenisasi adalah bagian dari
data sumber. Detokenisasi sengaja tidak dilakukan agar berkas ini dapat dikembalikan
ke bentuk sumber secara utuh (`text.split()`). Detokenisasi baru diterapkan pada tahap
pra-pemrosesan model, bukan pada berkas ini.

Pembatas `|||` menandai batas antar-kalimat.

## Kolom

| Kolom | Keterangan |
|---|---|
| `split` | train / dev / test |
| `id`, `category`, `source`, `source_url` | metadata asli |
| `n_paragraphs`, `n_sentences`, `n_tokens` | statistik artikel |
| `summary_n_sentences`, `summary_n_tokens` | statistik ringkasan |
| `article_tokenized` | token artikel, kalimat dipisah pembatas |
| `summary_tokenized` | token ringkasan, kalimat dipisah pembatas |
| `article_tokens_json`, `summary_tokens_json` | kolom pemulihan, umumnya kosong |
| `gold_labels_json` | label ekstraktif asli sebagai JSON string |

## Verifikasi sumber

Arsip diunduh dari tautan Google Drive yang tercantum pada README resmi repositori
`kata-ai/indosum` (file ID `1OgYbPfXFAv3TbwP1Qcwt_CC9cVWSJaco`).

- Arsip `indosum.tar.gz` — SHA-256: `34e5c504f711dd8ec0e87dbf10eb1dbaefca86717194f95a14476afeb8810108`

| Split | Record | Ukuran | SHA-256 JSONL |
|---|---|---|---|
| train | 14,262 | 61.48 MB | `efbd5550f4675e53bca0f8a48f7bb5755abfde0ce350a2c08a0ea5c53dba6243` |
| dev | 750 | 3.24 MB | `f57fd914e820f5ba929c96934a831117c1ba09fafdd0576178b0da905b57195b` |
| test | 3,762 | 16.10 MB | `6d070b1b9165ac10d0aeedb39485af4a61c1250d3f364eb8df554f5a970bc789` |

Setiap CSV diverifikasi terhadap **seluruh baris** pada dua tingkat: teks identik
karakter-per-karakter, dan daftar token pulih persis. Keduanya lolos.

### Kolom pemulihan

Sebagian kecil token pada teks sumber mengandung NBSP (U+00A0), sisa entitas HTML
`&nbsp;` dari portal berita. Python memperlakukannya sebagai whitespace, sehingga
memecah `article_tokenized` dengan spasi tidak memulihkan tokenisasi aslinya.
Karakternya tidak hilang — hanya batas tokennya. Untuk baris terdampak, token asli
disimpan sebagai JSON pada `article_tokens_json` / `summary_tokens_json`; baris lain
dibiarkan kosong.

Cara memulihkan token secara benar:

```python
import json, pandas as pd
df = pd.read_csv(f, encoding='utf-8-sig', dtype=str, keep_default_na=False)
def tokens(row, kol='article'):
    j = row[f'{kol}_tokens_json']
    return json.loads(j) if j else row[f'{kol}_tokenized'].replace(' ||| ', ' ').split()
```

Jumlah token bermasalah:

| Split | Baris artikel terdampak | Token whitespace | Token kosong |
|---|---|---|---|
| train | 4,315 dari 14,262 | 16,618 | 0 |
| dev | 233 dari 750 | 970 | 0 |
| test | 1,143 dari 3,762 | 4,611 | 0 |

## Catatan keterbatasan

- Struktur paragraf diratakan pada kolom teks; jumlahnya tetap ada di `n_paragraphs`.
- Tidak ada sel yang melebihi batas 32.767 karakter Excel.
- Buka di Excel lewat **Data > Get Data > From Text/CSV** (jangan klik ganda), pemisah koma.
  Berkas memakai UTF-8 dengan BOM.
- Berkas ini adalah **fold 01** dari 5 fold yang tersedia pada arsip resmi.

## Sitasi

> Kurniawan, K., & Louvan, S. (2018). IndoSum: A New Benchmark Dataset for Indonesian
> Text Summarization. *2018 International Conference on Asian Language Processing (IALP)*,
> 215–220. Bandung, Indonesia: IEEE. DOI: 10.1109/IALP.2018.8629109

Repositori: https://github.com/kata-ai/indosum
Redistribusi mengikuti ketentuan lisensi pada `README.txt` arsip asli.