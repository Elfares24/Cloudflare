# 01 — Workers AI

> Lapisan: **AI (3)** — inferensi model AI serverless di jaringan global Cloudflare.

## Ringkasan kanonik

Workers AI memungkinkan **menjalankan model AI secara serverless** — tanpa khawatir scaling,
maintenance, atau membayar infrastruktur yang tidak terpakai. Model berjalan di **GPU serverless**
yang tersebar di jaringan global Cloudflare, dekat dengan pengguna.

## Pemakaian

Diakses dari Workers/Pages via binding `env.AI`, atau via REST API:

```ts
const result = await env.AI.run('@cf/llava-hf/llava-1.5-7b-hf', {
  image: imageArray,
  prompt: 'Describe this image in one sentence',
  max_tokens: 50,
});
```

Atau panggil model pihak ketiga (OpenAI, Anthropic, Google, Replicate, dll.) yang juga tersedia
melalui platform AI Cloudflare (14+ provider).

## Kategori model

- Text generation (LLM)
- Image generation
- Speech / audio
- Image classification & description (multimodal)
- Embedding (untuk Vectorize)

Model terus bertambah via changelog. Beberapa model lama di-deprecate (mis. migrasi ke Llama 4 &
gpt-oss).

## Hubungan dengan ekosistem AI

- **Vectorize** — Workers AI menghasilkan embedding → disimpan di Vectorize → semantic search.
- **AI Search** — RAG managed yang memadukan indexing + Workers AI + Vectorize.
- **AI Gateway** — observability/kontrol untuk pemakaian model (termasuk Workers AI).
- **Agents SDK** — agen memakai Workers AI (atau model provider lain) sebagai inference backend.

## Kapan pakai Workers AI vs provider lain?

- **Workers AI** → serverless GPU di edge Cloudflare, latensi rendah, pricing per-request, tanpa
  mengelola kunci provider (via binding).
- **Provider eksternal via AI Gateway** → saat butuh model spesifik (mis. GPT, Claude) dengan
  observability terpusat & kontrol (caching, rate limit, fallback).

## Sumber

- Workers AI overview: https://developers.cloudflare.com/workers-ai/
- AI overview (gateway umum): https://developers.cloudflare.com/ai/
- Models: https://developers.cloudflare.com/workers-ai/models/
- Changelog: https://developers.cloudflare.com/workers-ai/changelog/
- AI platform (14+ providers): https://blog.cloudflare.com/ai-platform/
- gpt-oss di Workers AI: https://blog.cloudflare.com/openai-gpt-oss-on-workers-ai/
