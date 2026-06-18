# 01 — Pola Arsitektur Produksi di Cloudflare

> Lapisan: **Patterns (8)** — pola arsitektur kanonik untuk aplikasi produksi di stack Cloudflare.

## Prinsip edge-first

Arsitektur Cloudflare mendorong **edge-first**: logika & data sedekat mungkin ke pengguna. Bukan
model "semua di satu region", melainkan tersebar di 330+ kota.

## Pola kanonik berdasarkan kebutuhan

### 1. Static + edge logic
- **Pages** untuk front-end + **Workers** untuk logika dinamis + **Cache/CDN** untuk asset.
- Cocok: situs publik, dashboard, marketing site.

### 2. Relational app (CRUD)
- **Workers** + **D1** (SQL) + **KV** (cache/session).
- Cocok: app internal, SaaS multi-tenant ringan.

### 3. Real-time / collaborative
- **Durable Objects** per room/session untuk state & koordinasi + **WebSocket Hibernation** untuk
  koneksi murah saat idle + **Realtime SFU/TURN** untuk audio/video.
- Cocok: chat, editor kolaboratif, multiplayer game.

### 4. Heavy / OS-penuh
- **Workers** sebagai pengendali + **Containers** untuk beban berat (CPU paralel, memori besar,
  runtime spesifik).
- Cocok: ML inference berat, video processing, tooling legacy.

### 5. Multi-step durable
- **Workflows** untuk pipeline multi-step (retry, sleep, wait event).
- Cocok: onboarding user, approval workflow, data pipeline.

### 6. Async queue
- **Queues** untuk offload pekerjaan dari request + **Workers** consumer.
- Cocok: email batch, processing upload, buffering burst.

### 7. AI inference + retrieval
- **Workers AI** untuk inferensi + **Vectorize** untuk similarity + **D1/R2/KV** untuk data konkret.
- Cocok: semantic search, rekomendasi, RAG.

### 8. Agent production
- **Agents SDK** (Durable Objects + Fibers + Code Mode + Shell + Dynamic Workflows) + bindings
  kapabilitas (AI Gateway, Browser Run, Agent Memory, Containers).
- Cocok: coding agent, research agent, automation agent.

## Pola storage decision tree (kanonik)

```
Butuh data relasional & SQL?
  ya → D1  (atau Durable Object SQLite bila per-entitas & strongly-consistent)
  tidak → lanjut

Key-value sederhana, read-heavy?
  ya → KV
  tidak → lanjut

Objek besar / blob / file?
  ya → R2  (tanpa egress fee)
  tidak → lanjut

Vektor embedding / similarity search?
  ya → Vectorize
  tidak → lanjut

Filesystem artifact yang di-version & dibagikan (git-compatible)?
  ya → Artifacts
  tidak → lanjut

Stream data real-time ke R2?
  ya → Pipelines
```

## Pola compute decision tree (kanonik)

```
Logika ringan, edge, sering dipanggil?
  ya → Workers
  tidak → lanjut

Stateful, koordinasi multi-klien, per-entitas strongly-consistent?
  ya → Durable Objects
  tidak → lanjut

Multi-step durable (retry/sleep/wait)?
  ya → Workflows
  tidak → lanjut

Eksekusi kode tidak terpercaya, ringan, sering?
  ya → Dynamic Workers / Code Mode / Sandbox SDK
  tidak → lanjut

Beban berat, OS penuh, runtime spesifik?
  ya → Containers
```

## Pola keamanan zero-trust (lintas lapisan)

- **API token least-privilege** (Fundamentals).
- **Bindings, bukan kredensial di kode** (Workers).
- **WAF + Rate limiting + Bot + DDoS** untuk app publik.
- **Cloudflare One (ZTNA)** untuk akses internal.
- **Sandbox/Code Mode** untuk kode hasil-generate-agen (capability-scoped).

## Sumber

- Workers overview (storage options): https://developers.cloudflare.com/workers/platform/storage-options/
- Reference Architecture: https://developers.cloudflare.com/reference-architecture/
- Durable Objects: https://developers.cloudflare.com/durable-objects/
- Workflows: https://developers.cloudflare.com/workflows/
- Containers: https://developers.cloudflare.com/containers/
- Agents: https://developers.cloudflare.com/agents/
- Cloudflare One: https://developers.cloudflare.com/cloudflare-one/
