# Cloudflare Canonical Docs (Bahasa Indonesia)

> Dokumentasi kanonik (canonical) ekosistem Cloudflare — disusun dari sumber resmi Cloudflare
> (Developer Docs + Blog resmi) dalam bahasa Indonesia, dengan **referensi sumber asli** di setiap halaman.
> Bertujuan sebagai acuan terpercaya untuk membangun di atas seluruh stack Cloudflare (Developer Platform,
> AI, Network, Security, Media, dan pola arsitektur produksi).

## Tentang repo ini

Repo `cloudflare-canonic` adalah kumpulan dokumen referensi kanonik tentang **seluruh ekosistem Cloudflare**,
bukan aplikasi yang di-deploy. Setiap dokumen:

- Menyaring & menerjemahkan materi dari **sumber resmi Cloudflare** (developers.cloudflare.com & blog.cloudflare.com).
- Mencantumkan **tautan sumber asli** di bagian "Sumber" agar dapat diverifikasi.
- Disusun **berlapis (content layering)**: Overview → domain produk → pola → referensi.
- Diperbarui per **batch** sesuai kategori produk yang tersedia di taxonomy resmi.

## Peta konten (content layering / hierarki)

```
00-overview/         Lapisan 0 — gambaran besar & taxonomy seluruh ekosistem
01-compute/          Lapisan 1 — Workers, Pages, Durable Objects, Containers, Dynamic Workers, Workflows
02-storage/          Lapisan 2 — D1, KV, R2, Vectorize, Queues, Hyperdrive, Artifacts, Pipelines
03-ai/               Lapisan 3 — Workers AI, Agents SDK, AI Gateway, AI Search, Agent Memory, Browser Run
04-network/          Lapisan 4 — DNS, CDN/Cache, Tunnel, Smart Routing, Workers VPC, Magic, Spectrum
05-security/         Lapisan 5 — WAF, Zero Trust/Cloudflare One, Bot, Turnstile, DDoS, API Shield, Sandbox
06-media/            Lapisan 6 — Images, Stream, Realtime (SFU/TURN/RealtimeKit)
07-developer-tools/  Lapisan 7 — Wrangler, Bindings, CLI, Terraform, Pulumi, Observability, Fundamentals
08-patterns/         Lapisan 8 — pola arsitektur produksi: RAG, agent harness, durable execution, multi-cloud
09-referensi/        Lapisan 9 — glosarium, prinsip, sumber lengkap, changelog penting
```

## Prinsip penyusunan (canonical)

1. **Sumber asli diutamakan** — setiap klaim teknis merujuk URL resmi Cloudflare; tidak ada opini tanpa rujukan.
2. **Content layering** — dari gambaran besar (overview) turun ke produk, lalu ke pola & referensi.
3. **Bahasa Indonesia** — istilah teknis dipertahankan dalam bahasa aslinya (mis. "Durable Objects") dengan
   penjelasan dalam Bahasa Indonesia.
4. **Credit-aware** — riset difokuskan ke halaman overview resmi agar hemat; kedalaman ditambah per kebutuhan.
5. **Verifikasi** — sumber dicantumkan agar pembaca dapat cross-check ke docs/blog Cloudflare terbaru.

## Daftar dokumen

### 00 — Overview
- [01 — Ekosistem Cloudflare](00-overview/01-ekosistem-cloudflare.md)
- [02 — Taxonomy Produk (100+ produk resmi)](00-overview/02-taxonomy-produk.md)
- [03 — Jaringan Global Cloudflare](00-overview/03-jaringan-global.md)

### 01 — Compute
- [01 — Cloudflare Workers](01-compute/01-workers.md)
- [02 — Cloudflare Pages](01-compute/02-pages.md)
- [03 — Durable Objects](01-compute/03-durable-objects.md)
- [04 — Containers](01-compute/04-containers.md)
- [05 — Dynamic Workers](01-compute/05-dynamic-workers.md)
- [06 — Workflows](01-compute/06-workflows.md)

### 02 — Storage
- [01 — D1 (SQL Database)](02-storage/01-d1.md)
- [02 — KV (Key-Value)](02-storage/02-kv.md)
- [03 — R2 (Object Storage)](02-storage/03-r2.md)
- [04 — Vectorize (Vector Database)](02-storage/04-vectorize.md)
- [05 — Queues (Message Queue)](02-storage/05-queues.md)
- [06 — Hyperdrive](02-storage/06-hyperdrive.md)
- [07 — Artifacts](02-storage/07-artifacts.md)
- [08 — Pipelines](02-storage/08-pipelines.md)

### 03 — AI
- [01 — Workers AI](03-ai/01-workers-ai.md)
- [02 — Agents SDK](03-ai/02-agents-sdk.md)
- [03 — AI Gateway](03-ai/03-ai-gateway.md)
- [04 — AI Search](03-ai/04-ai-search.md)
- [05 — Agent Memory](03-ai/05-agent-memory.md)
- [06 — Browser Run](03-ai/06-browser-run.md)

### 04 — Network
- [01 — DNS](04-network/01-dns.md)
- [02 — CDN & Cache](04-network/02-cdn-cache.md)
- [03 — Cloudflare Tunnel](04-network/03-tunnel.md)
- [04 — Smart Routing & Speed](04-network/04-smart-routing-speed.md)
- [05 — Workers VPC](04-network/05-workers-vpc.md)
- [06 — Magic Transit / Spectrum / WAN](04-network/06-magic-spectrum-wan.md)

### 05 — Security
- [01 — WAF & Rate Limiting](05-security/01-waf.md)
- [02 — Cloudflare One / Zero Trust](05-security/02-cloudflare-one.md)
- [03 — Bot Management & Turnstile](05-security/03-bot-turnstile.md)
- [04 — DDoS Protection](05-security/04-ddos.md)
- [05 — API Shield](05-security/05-api-shield.md)
- [06 — Sandbox SDK](05-security/06-sandbox.md)

### 06 — Media
- [01 — Images](06-media/01-images.md)
- [02 — Stream](06-media/02-stream.md)
- [03 — Realtime (SFU/TURN/RealtimeKit)](06-media/03-realtime.md)

### 07 — Developer Tools
- [01 — Wrangler CLI](07-developer-tools/01-wrangler.md)
- [02 — Bindings](07-developer-tools/02-bindings.md)
- [03 — Terraform & Pulumi](07-developer-tools/03-terraform-pulumi.md)
- [04 — Observability & Logs](07-developer-tools/04-observability.md)
- [05 — Fundamentals](07-developer-tools/05-fundamentals.md)

### 08 — Patterns
- [01 — Pola Arsitektur Produksi](08-patterns/01-pola-arsitektur.md)
- [02 — Stack Agentic (Framework/Harness/Runtime)](08-patterns/02-stack-agentic.md)
- [03 — RAG dengan Vectorize + AI Search](08-patterns/03-rag-vectorize.md)
- [04 — Durable Execution untuk Agent](08-patterns/04-durable-execution.md)

### 09 — Referensi
- [01 — Glosarium](09-referensi/01-glosarium.md)
- [02 — Prinsip Canonical](09-referensi/02-prinsip-canonical.md)
- [03 — Sumber Resmi Cloudflare](09-referensi/03-sumber-resmi.md)
- [04 — Changelog Penting](09-referensi/04-changelog.md)

## Status

| Batch | Status |
|-------|--------|
| 00 Overview | selesai |
| 01 Compute | selesai |
| 02 Storage | selesai |
| 03 AI | selesai |
| 04 Network | selesai |
| 05 Security | selesai |
| 06 Media | selesai |
| 07 Developer Tools | selesai |
| 08 Patterns | selesai |
| 09 Referensi | selesai |

## URLs

- **GitHub repo**: https://github.com/Elfares24/Cloudflare

## Sumber utama

- Cloudflare Developer Docs: https://developers.cloudflare.com/
- Cloudflare Blog: https://blog.cloudflare.com/
- Directory produk resmi: https://developers.cloudflare.com/directory/

## Lisensi konten

Materi dirangkum/ diterjemahkan dari dokumentasi & blog resmi Cloudflare untuk tujuan referensi.
Hak cipta asli tetap pada Cloudflare, Inc. Tautan sumber asli dicantumkan di setiap dokumen.
