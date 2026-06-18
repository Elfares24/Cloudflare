# 04 — AI Search

> Lapisan: **AI (3)** — RAG pipeline terkelola penuh untuk aplikasi AI.

## Ringkasan kanonik

AI Search memungkinkan membuat **RAG (Retrieval-Augmented Generation) pipeline terkelola penuh**
untuk aplikasi AI. AI Search secara otomatis meng-indeks data Anda dan menyimpannya di **Vectorize**,
lalu query untuk menghasilkan **respons context-aware**.

Dengan demikian AI Search menyatukan tiga hal:

1. **Indexing otomatis** data sumber.
2. **Penyimpanan embedding** di Vectorize.
3. **Query + generasi** respons yang sadar konteks.

## Alur kanonik

```
Data sumber → AI Search (index otomatis) → Vectorize (simpan embedding)
                                                    ↓
Query pengguna → AI Search (retrieval) → Workers AI (generasi) → respons context-aware
```

## Hubungan dengan Vectorize & Workers AI

- **Vectorize** — backend penyimpanan vektor AI Search.
- **Workers AI** — backend inferensi untuk generasi respons.
- **AI Gateway** — opsional, untuk observability/kontrol pemakaian.

## Kapan pakai AI Search vs bangun RAG sendiri?

- **AI Search** → RAG managed, cepat berdiri, tanpa mengelola indexing pipeline manual.
- **Bangun sendiri** (Vectorize + Workers AI + custom indexing) → kontrol penuh atas strategi
  chunking, embedding model, retrieval, dan prompt.

## Sumber

- AI Search overview: https://developers.cloudflare.com/ai-search/
- (Lihat get-started & konfigurasi di sidebar docs AI Search resmi)
- Vectorize: https://developers.cloudflare.com/vectorize/
- Workers AI: https://developers.cloudflare.com/workers-ai/
