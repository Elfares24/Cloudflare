# 03 — RAG dengan Vectorize + AI Search

> Lapisan: **Patterns (8)** — pola Retrieval-Augmented Generation di stack Cloudflare.

## Ringkasan pola

RAG (Retrieval-Augmented Generation) = ambil konteks relevan dari data Anda → masukkan ke prompt
LLM → respons yang sadar konteks & berdasar data Anda (bukan hanya pengetahuan model).

Cloudflare menyediakan dua jalur RAG:

1. **AI Search (managed)** — pipeline RAG terkelola penuh: indexing otomatis → Vectorize →
   retrieval + generasi. Cepat berdiri.
2. **Bangun sendiri** — Vectorize + Workers AI + custom indexing → kontrol penuh.

## Alur kanonik (bangun sendiri)

### Indexing
```
Data sumber (D1/R2/KV/eksternal)
   ↓ chunking (pecah per potong)
   ↓ embedding (Workers AI @cf/baai/bge-... atau provider lain)
Vectorize (simpan vektor + metadata)
```

### Query
```
Pertanyaan user
   ↓ embedding query (model embedding sama)
   ↓ Vectorize query (top-k similar)
   ↓ ambil konteks konkret (D1/R2/KV via metadata reference)
   ↓ prompt LLM (Workers AI / AI Gateway → provider) dengan konteks
Respons context-aware
```

## Contoh kode kanonik (indexing)

```ts
// 1. Buat index Vectorize (sekali)
// wrangler vectorize create <name> --dimensions <dim>

// 2. Embed & upsert dari Worker
const text = '...chunk...';
const { data } = await env.AI.run('@cf/baai/bge-base-en-v1.5', { text: [text] });
await env.VECTORIZE.upsert([{ id: 'doc-1-chunk-0', values: data[0], metadata: { docId: 1, source: 'r2://docs/1' } }]);
```

## Contoh kode kanonik (query)

```ts
const q = 'apa kebijakan retur?';
const { data } = await env.AI.run('@cf/baai/bge-base-en-v1.5', { text: [q] });
const results = await env.VECTORIZE.query(data[0], { topK: 5, returnMetadata: 'all' });

// ambil konteks konkret
const contexts = await Promise.all(results.matches.map(m => env.R2.get(m.metadata.source).then(r => r.text())));

// prompt LLM
const answer = await env.AI.run('@cf/meta/llama-3-8b-instruct', {
  messages: [
    { role: 'system', content: 'Jawab berdasar konteks berikut:\n' + contexts.join('\n---\n') },
    { role: 'user', content: q },
  ],
});
```

## Pertimbangan kanonik

- **Model embedding konsisten** — query & index harus pakai model embedding yang sama (dimensi
  vektor sama).
- **Chunking strategy** — ukuran & overlap chunk memengaruhi kualitas retrieval.
- **Metadata penting** — simpan reference ke sumber asli (R2 key, D1 id) agar bisa fetch konteks
  konkret setelah similarity match.
- **AI Gateway** — bungkus pemakaian LLM untuk caching, rate limit, observability cost.
- **Re-ranking (opsional)** — untuk presisi tinggi, re-rank top-k dengan model cross-encoder.

## Kapan AI Search vs bangun sendiri?

- **AI Search** → cepat, tanpa pegang pipeline indexing. Cocok MVP / produksi standar.
- **Bangun sendiri** → kontrol chunking, model embedding, strategi hybrid (keyword + vector),
  re-ranking, multi-index. Cocok RAG presisi tinggi / domain spesifik.

## Sumber

- Vectorize: https://developers.cloudflare.com/vectorize/
- Workers AI (embedding models): https://developers.cloudflare.com/workers-ai/models/
- AI Search (RAG managed): https://developers.cloudflare.com/ai-search/
- AI use cases: https://developers.cloudflare.com/use-cases/ai/
- AI Gateway: https://developers.cloudflare.com/ai-gateway/
