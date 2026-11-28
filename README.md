# Semantic Search & LLM Application — Asisten FAQ E-commerce

## 1. Problem Statement

### Objective
Tim customer service e-commerce menerima ratusan pertanyaan repetitif setiap hari seputar pemesanan, pengiriman, pembayaran, hingga pengembalian barang. Prototype ini menjawab pertanyaan pelanggan secara otomatis dengan dua langkah: (1) mencari FAQ yang paling relevan berdasarkan **makna** (semantic search), walaupun pelanggan memakai kata-kata yang berbeda dari FAQ, lalu (2) menyusun jawaban yang natural menggunakan LLM berdasarkan FAQ yang ditemukan. Prototype ini adalah tahap awal sebelum dikembangkan menjadi RAG system yang lebih lengkap.

### Knowledge Base
- Sumber: `data/ecommerce_faq_knowledge_base.csv` (disediakan kelas, tidak diubah)
- 59 entri FAQ dengan 4 kolom: `faq_id`, `category`, `question`, `answer`
- Tidak ada nilai kosong (hasil `df.info()`: 59 non-null di semua kolom)
- 8 kategori:

| Kategori | Jumlah FAQ |
|---|---|
| Pemesanan | 9 |
| Pengiriman | 9 |
| Pembayaran | 8 |
| Pengembalian | 8 |
| Akun | 7 |
| Produk | 7 |
| Promo | 6 |
| Customer Service | 5 |

Catatan: studi kasus hanya menyebut 4 topik, tetapi data ternyata mencakup 8 kategori.

**Unit retrievable:** setiap FAQ diubah menjadi satu teks gabungan `Q: <question> A: <answer>`. Question dan answer digabung karena sebagian kata kunci hanya muncul di kolom answer. Contohnya, kata "chatbot" dan "agen manusia" hanya ada di jawaban FAQ index 50, tidak di pertanyaannya.

### Batasan & Asumsi
- Sistem hanya menjawab berdasarkan 59 FAQ. Jika informasinya tidak ada, sistem menyatakan belum memiliki informasi tersebut dan mengarahkan pelanggan ke customer service.
- Sistem tidak terhubung ke data transaksi, sehingga tidak bisa mengecek status pesanan atau nomor resi tertentu.
- Satu kali tanya-jawab; sistem tidak mengingat percakapan sebelumnya.
- Knowledge base statis. Jika FAQ berubah, embedding dan index FAISS harus dibangun ulang.
- Sistem bergantung pada Gemini API untuk embedding dan generation. Saat server Gemini sibuk (error 503), jawaban tidak dapat dihasilkan.
- Chunking tidak diterapkan karena setiap FAQ sudah pendek (sesuai catatan di brief).

## 2. Alur Sistem

```mermaid
flowchart LR
    A[CSV 59 FAQ] -->|Ingest: gabung Q + A| B[59 teks]
    B -->|Embed: gemini-embedding-001| C[Vektor 59 x 3072]
    C -->|Store: FAISS IndexFlatL2| D[(vector_store/faq_index.faiss)]
    Q[Pertanyaan pelanggan] -->|Embed: model yang sama| E[Vektor query]
    E -->|Retrieve: top-3 terdekat| D
    D --> F[3 FAQ + distance]
    F -->|Prompt Persona/Task/Context/Format| G[gemini-3.1-flash-lite, temperature 0.2]
    G -->|Generate| H[Jawaban]
```

| Tahap | Proses | Kode |
|---|---|---|
| Ingest | Load CSV dengan pandas, cek struktur, gabungkan `Q: question A: answer` | section 1–2 |
| Embed | Ubah 59 teks menjadi vektor 3072 dimensi | `get_embedding()` |
| Store | Simpan ke FAISS `IndexFlatL2`, verifikasi 59 vektor, simpan ke file | section 4 |
| Retrieve | Embed pertanyaan dengan model yang sama, cari 3 FAQ dengan distance L2 terkecil | `semantic_search()` |
| Generate | Sisipkan 3 FAQ sebagai Context dalam prompt, minta jawaban ke Gemini | `build_prompt()`, `generate_answer()` |

### Keputusan teknis
- **`gemini-embedding-001`** menggantikan `text-embedding-004` di starter notebook, yang sudah dihentikan Google (14 Jan 2026).
- **`gemini-3.1-flash-lite`** menggantikan `gemini-2.0-flash` yang sudah tidak tersedia. Model ini dipilih karena cepat dan cukup untuk merangkum 3 FAQ pendek.
- **Temperature 0.2** agar jawaban konsisten dan patuh pada isi FAQ. Prompt tetap menjadi pengaman utama terhadap halusinasi.
- **IndexFlatL2:** membandingkan query dengan semua vektor (akurat, cukup cepat untuk 59 FAQ). L2 = jarak garis lurus; makin kecil makin mirip.
- **top_k = 3** supaya LLM punya cukup context walaupun FAQ terdekat kurang tepat.

## 3. Hasil Pengujian (8 query)

| # | Query | Jenis | FAQ harapan | Rank 1 (distance) | Selisih ke rank 2 | Jawaban LLM |
|---|---|---|---|---|---|---|
| 1 | bisa jelaskan langkah-langkah membeli barang? | parafrase | idx 0 | idx 0 ✅ (0.343) | 0.228 | akurat, memakai poin-poin |
| 2 | apa saya masih bisa cancel setelah melakukan pemesanan? | parafrase (lintas bahasa) | idx 2 | idx 2 ✅ (0.337) | 0.164 | akurat |
| 3 | berapa lama barang sampai? | parafrase | idx 8 | idx 8 ✅ (0.337) | 0.142 | akurat; idx 3 (pesanan diproses penjual) di rank 2 tidak ikut dicampur |
| 4 | apa tersedia opsi pembayaran dengan cicilan? | ada di FAQ | idx 19 | idx 19 ✅ (0.224) | 0.331 | akurat |
| 5 | dimana saya dapat mendownload invoice? | ada di FAQ | idx 22 | idx 22 ✅ (0.215) | 0.426 | akurat |
| 6 | apakah saya dapat menjadi reseller? | borderline | idx 57 | idx 57 ✅ (0.331) | 0.329 | menjawab topik pembelian grosir, bukan program reseller |
| 7 | apakah bisa kirim ke luar negeri? | tidak ada di FAQ | — | idx 8 (0.602) | 0.013 | jujur: "belum memiliki informasi", diarahkan ke CS ✅ |
| 8 | apakah chat ini dijawab AI atau manusia? | borderline | idx 50 | idx 50 ✅ (0.585) | 0.051 | run 1 sesuai FAQ; run 2 menambah klaim di luar FAQ |

Retrieval: 7 dari 7 query yang memiliki FAQ harapan menempatkan FAQ yang benar di rank 1, termasuk 3 query parafrase.

## 4. Analisis Relevansi

**A. Pola distance mencerminkan kedekatan makna.** Query yang memakai kata-kata FAQ mendapat distance terkecil (sekitar 0.22), query parafrase sedikit lebih besar (sekitar 0.34), dan query di luar FAQ jauh lebih besar (sekitar 0.60). Ini menunjukkan semantic search menangkap makna: "cancel" berhasil menemukan FAQ "membatalkan" walaupun berbeda bahasa. Distance rank 1 berpotensi dipakai sebagai threshold untuk mendeteksi pertanyaan di luar FAQ sebelum memanggil LLM. Namun threshold sederhana tidak cukup: query 8 (0.585) jawabannya ada di FAQ, tetapi distance-nya hampir sama dengan query 7 (0.602) yang tidak ada di FAQ. Threshold perlu dikalibrasi dengan lebih banyak data uji, bukan hanya 8 query.

**B. Selisih rank 1 dan rank 2 menunjukkan seberapa yakin hasil retrieval.** Pada query 1–5, selisihnya besar (0.14–0.43), sehingga ada satu FAQ yang jelas paling cocok. Pada query 7, ketiga hasil hampir sama jauhnya (selisih 0.013), artinya tidak ada FAQ yang benar-benar cocok, dan FAISS hanya mengembalikan 3 hasil karena selalu diminta top_k = 3. Selisih ini bisa menjadi sinyal tambahan selain distance.

**C. Kasus borderline: retrieval benar, tetapi jawaban menggeser pertanyaan.** Pada query 6, FAQ yang paling relevan (pembelian grosir untuk reseller) memang terambil. Namun FAQ itu tidak menjawab "bisakah saya menjadi reseller". LLM tidak mengarang fakta baru, tetapi menjawab topik terdekat tanpa menyebutkan bahwa informasi program reseller tidak tersedia. Pelanggan bisa salah mengira bahwa itulah cara menjadi reseller.

**D. Konsistensi dan halusinasi ringan.** Query 8 dijalankan dua kali dengan jawaban berbeda. Run 1 sesuai FAQ ("chatbot aktif 24 jam, agen manusia pada jam operasional"). Run 2 menyatakan "saat ini Anda sedang berinteraksi dengan chatbot", sebuah kesimpulan yang tidak tertulis di FAQ. Ini halusinasi ringan berupa inferensi di luar context. Perbedaan dua run terjadi karena temperature 0.2 masih memberi ruang variasi dalam pemilihan kata; temperature rendah membuat jawaban lebih konsisten, tetapi tidak menjamin jawaban selalu identik.

## 5. Keterbatasan yang Ditemukan
- FAISS selalu mengembalikan top_k hasil walaupun tidak relevan (query 7). Penanganannya saat ini hanya lewat instruksi prompt.
- Belum ada threshold distance untuk menolak pertanyaan di luar FAQ sebelum memanggil LLM.
- Pertanyaan yang hanya terjawab sebagian (query 6) belum ditangani secara eksplisit.
- Jawaban untuk pertanyaan yang sama bisa berbeda antar-run (query 8).
- Ketersediaan Gemini API: generation `gemini-3.1-flash-lite` mengalami 503 UNAVAILABLE berulang pada 25–28 Nov, sementara embedding tetap normal.

### Rekomendasi
- Tambahkan threshold distance, dikalibrasi dengan lebih banyak query uji.
- Tambahkan instruksi prompt: jika Context hanya menjawab sebagian, sebutkan bagian yang tidak tersedia, dan jangan menarik kesimpulan yang tidak tertulis di Context.
- Turunkan temperature mendekati 0 untuk konsistensi yang lebih tinggi.
- Tambahkan retry dengan jeda atau model cadangan saat terjadi 503.

## 6. Cara Menjalankan

1. Clone repository dan masuk ke foldernya.
2. Buat dan aktifkan virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Salin `.env.example` menjadi `.env`, lalu isi `GEMINI_API_KEY` dengan API key Anda.
4. Buka `notebook/starter_notebook_semantic_search.ipynb` di VS Code atau Jupyter, pilih kernel dari `venv`.
5. Jalankan semua cell dari atas ke bawah.