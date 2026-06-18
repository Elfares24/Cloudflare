# 01 — Ekosistem Cloudflare

> Lapisan: **Overview (0)** — gambaran besar seluruh ekosistem Cloudflare sebagai acuan kanonik.

## Apa itu Cloudflare?

Cloudflare adalah jaringan global (global network) yang menyediakan **compute, storage, security,
performance, dan media** di tepi internet (edge). Posisinya bukan sekadar CDN, melainkan sebuah
**developer platform** yang memungkinkan membangun aplikasi full-stack tanpa mengelola infrastruktur.

Cloudflare menggambarkan dirinya sebagai: *"Powerful primitives, seamlessly integrated"* — primitives
yang kuat dan terintegrasi mulus, yang bisa dipanggil dari Workers/Pages via **bindings**.

## Lapisan ekosistem (secara kanonik)

Ekosistem Cloudflare dapat dipetakan menjadi **7 lapisan domain**:

1. **Compute** — tempat kode berjalan.
   - Workers (serverless, isolates V8), Pages (full-stack front-end), Durable Objects (stateful),
     Containers (beban berat / OS penuh), Dynamic Workers (isolasi on-demand), Workflows (multi-step durable).

2. **Storage** — tempat data disimpan.
   - D1 (SQL/SQLite), KV (key-value low-latency), R2 (object storage tanpa egress fee),
     Vectorize (vector database), Queues (message queue), Hyperdrive (akselerasi DB eksternal),
     Artifacts (filesystem versioned), Pipelines (stream ke R2).

3. **AI** — inferensi & agen.
   - Workers AI (model serverless GPU), Agents SDK (stateful agents), AI Gateway (observability/kontrol),
     AI Search (RAG managed), Agent Memory (memori persisten), Browser Run (otomasi browser).

4. **Network** — konektivitas & performa.
   - DNS, CDN/Cache, Tunnel, Smart Routing & Speed, Workers VPC, Magic Transit, Spectrum, WAN/Mesh.

5. **Security** — proteksi aplikasi/infrastruktur.
   - WAF & Rate Limiting, Cloudflare One (Zero Trust), Bot Management, Turnstile, DDoS Protection,
     API Shield, Sandbox SDK, Data Loss Prevention.

6. **Media** — konten kaya.
   - Images, Stream (video), Realtime (SFU/TURN/RealtimeKit untuk real-time audio/video/data).

7. **Developer Tools** — DX & operasi.
   - Wrangler CLI, Bindings, Terraform/Pulumi, Observability & Logs, Fundamentals, API & OAuth.

## Prinsip integrasi: Bindings

Inti dari ekosistem Cloudflare adalah **Bindings** — cara Worker/Pages terhubung ke capability lain
(D1, KV, R2, AI, Queues, dsb.) **tanpa mengelola kredensial**. Bindings memberikan kapabilitas
tanpa mengekspos API key ke kode yang di-generate agen. Ini penting untuk keamanan agen modern:
agen memakai binding, tetapi kunci tidak pernah masuk ke kode hasil generate.

## Tiga lapisan stack agentic (baru, 2026)

Sumber blog resmi (agents-platform-flue-sdk) merumuskan munculnya **stack tiga lapis** untuk AI
produksi:

- **Framework (mis. Flue)** — struktur proyek, konvensi, integrasi, CLI, DX.
- **Harness (mis. Pi, Project Think)** — loop agen: panggil tool, baca hasil, kelola konteks.
- **Runtime/Platform (Cloudflare Agents SDK)** — compute, state, storage primitives.

Agents SDK berperan sebagai lapisan bawah yang menyediakan **durable execution, dynamic code
execution, durable filesystem, dan dynamic workflows** ke harness/framework apa pun.

## Mengapa "canonical"?

Dokumen ini menyaring dari sumber resmi agar pembaca berbahasa Indonesia punya acuan terstruktur.
Setiap klaim dilengkapi tautan sumber asli (lihat bagian Sumber) untuk verifikasi.

## Sumber

- Cloudflare Developer Docs (beranda): https://developers.cloudflare.com/
- Beranda Workers (overview platform): https://developers.cloudflare.com/workers/
- Blog: "Agents Platform + Flue SDK" — https://blog.cloudflare.com/agents-platform-flue-sdk/
- Directory produk: https://developers.cloudflare.com/directory/
