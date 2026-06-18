# 04 — Vectorize (Vector Database)

> Lapisan: **Storage (2)** — vector database global untuk aplikasi AI.

## Ringkasan kanonik

Vectorize adalah **vector database terdistribusi secara global** yang memungkinkan membangun
aplikasi full-stack bertenaga AI dengan Cloudflare Workers. Vectorize membuat querying **embeddings**
— representasi nilai/objek (teks, gambar, audio) yang dirancang untuk dikonsumsi model ML & algoritma
semantic search — **lebih cepat, lebih mudah, dan lebih terjangkau**.

## Use case kanonik

Dengan menyimpan embedding (vektor) hasil model ML — termasuk yang bawaan **Workers AI** atau
membawa sendiri (bring-your-own) dari platform seperti OpenAI — Anda bisa membangun aplikasi:

- **Semantic search**
- **Similarity search**
- **Recommendation**
- **Classification**
- **Anomaly detection**

berbasis data Anda sendiri.

## Integrasi dengan storage lain

Vektor yang dikembalikan Vectorize bisa **mereferensi**:

- **Images di Cloudflare R2**,
- **Documents di KV**,
- **User profiles di D1**,

→ sehingga Anda bisa dari hasil vector search langsung ke objek konkret **semua dalam platform
Workers**, tanpa infrastruktur tambahan.

## RAG dengan AI Search

Vectorize bekerja sama dengan **AI Search**: AI Search otomatis mengindeks data Anda dan menyimpannya
di Vectorize, lalu query untuk menghasilkan respons context-aware (RAG managed).

## Sumber

- Vectorize overview: https://developers.cloudflare.com/vectorize/
- Platform limits: https://developers.cloudflare.com/vectorize/platform/limits/
- AI use cases: https://developers.cloudflare.com/use-cases/ai/
- AI Search (RAG dengan Vectorize): https://developers.cloudflare.com/ai-search/
- Storage options: https://developers.cloudflare.com/workers/platform/storage-options/
