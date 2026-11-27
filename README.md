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