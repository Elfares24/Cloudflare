# 01 — Glosarium Istilah Cloudflare

> Lapisan: **Referensi (9)** — istilah teknis Cloudflare (dipertahankan dalam bahasa aslinya, dijelaskan dalam Bahasa Indonesia).

## A

- **AI Gateway** — proxy terkelola di depan provider AI untuk observability (analytics, logging) &
  kontrol (caching, rate limiting, retry, fallback).
- **AI Search** — pipeline RAG terkelola penuh: indexing otomatis → Vectorize → retrieval + generasi.
- **Agent Memory** — memori persisten yang mengekstrak, mengklasifikasikan, dan me-recall pengetahuan
  dari percakapan.
- **Agents SDK** — SDK Cloudflare untuk membangun agen stateful; lapisan runtime/platform stack agentic.
- **Anycast** — mekanisme routing jaringan di mana satu IP diumumkan dari banyak lokasi; query/request
  dijawab lokasi terdekat. Dasar jaringan global Cloudflare.
- **Argo Smart Routing** — routing traffic via jalur jaringan tercepat & andal Cloudflare.
- **Artifacts** — layanan simpan/version/berbagi filesystem artifacts, kompatibel git.

## B

- **Bindings** — cara Worker/Pages terhubung ke kapabilitas (D1, KV, R2, AI, dll) tanpa kredensial
  di kode. Dideklarasikan di `wrangler.jsonc`, tersedia di `env.BINDING`.
- **Browser Run** — kontrol & interaksi instance headless browser terprogram (otomasi web).
- **Browser Isolation** — eksekusi konten web aktif di browser terisolasi aman (Cloudflare One).

## C

- **Cache Rules** — kontrol granular caching (TTL, eligibility, cache key).
- **Cache Reserve** — tier cache persisten untuk mengurangi eviksi & beban origin.
- **Cloudflare One** — produk SASE/Zero Trust: Access, Gateway, Browser Isolation, DLP, email security,
  DEX, CASB.
- **Code Mode (`@cloudflare/codemode`)** — eksekusi snippet kode hasil LLM di Dynamic Worker segar per
  snippet (binding terbatas, < 10ms start).
- **Containers** — container serverless yang dipanggil dari Worker untuk beban berat / OS penuh.
- **CNAME flattening** — meratakan CNAME di apex domain agar apex bisa jadi alias.

## D

- **D1** — database SQL serverless berbasis SQLite, managed, dengan Time Travel & Global Read Replication.
- **DDoS Protection** — mitigasi DDoS otomatis (L3/L4 via Magic Transit; L7 via WAF/Rate limiting).
- **DEX (Digital Experience Monitoring)** — monitor kesehatan device/network/app lintas organisasi ZT.
- **DLP (Data Loss Prevention)** — scan traffic web & SaaS untuk data sensitif.
- **DNSSEC** — peningkatan keamanan resolusi DNS via tanda tangan kriptografis.
- **Durable Objects** — Worker khusus menggabungkan compute + storage; stateful, per-entitas
  strongly-consistent, nama global-unik.
- **Durable Object Facets** — Dynamic Workers meng-instantiate Durable Objects dengan DB SQLite
  terisolasi masing-masing.
- **Dynamic Workers** — Worker terisolasi on-demand untuk eksekusi kode (fondasi Code Mode, Sandbox).
- **Dynamic Workflows** — agen/framework men-generate workflow saat runtime; engine Workflows
  mem-persist tiap step, retry, sleep, wait event.

## E

- **Early Hints** — respons `103` untuk preconnect/preload sebelum respons final; percepat loading.
- **Email Service** — kirim email transaksional skala besar.

## F

- **Fibers** — native checkpointing di Durable Object (Agents SDK): `runFiber()` + `stash()` +
  `onFiberRecovered()` untuk durable execution agen.
- **Flue** — framework agen deklaratif (tim Astro), pertama di atas Agents SDK; di Cloudflare tiap
  agent jadi Durable Object.
- **Flagship** — feature flags dievaluasi di edge untuk Workers.

## H

- **Hyperdrive** — akselerasi kueri ke database eksternal via caching edge.
- **HTTP/3** — transport QUIC untuk koneksi cepat & andal di jaringan tidak stabil.

## I

- **Isolate (V8)** — unit eksekusi Worker; bukan container/VM, mulai sangat cepat & ringan.

## K

- **KV (Workers KV)** — key-value global low-latency untuk read-heavy.
- **Keyless SSL** — pakai SSL Cloudflare sambil eksklusif pegang private key.

## M

- **Magic Transit** — fungsi jaringan skala Cloudflare untuk on-prem/cloud/hybrid (L3 + DDoS).
- **Mesh (Cloudflare Mesh)** — mesh networking terenkripsi post-quantum antar service/device.
- **MoQ (Media over QUIC)** — protokol live media berbasis QUIC.

## P

- **Pages** — platform full-stack front-end, Git-driven deploy + preview per branch.
- **Pages Functions** — kode server-side Pages (pada dasarnya Workers).
- **Pipelines** — ingest stream data real-time dan load ke R2.
- **Project Think** — agent harness first-party Cloudflare, highly optimized.
- **proxied (orange cloud) / DNS-only (grey cloud)** — record yang di-proxied lewat jaringan
  Cloudflare; DNS-only hanya resolusi nama.

## Q

- **Queues** — antrian pesan dengan delivery guarantee tanpa egress fee; pull & push consumers.

## R

- **R2** — object storage tanpa egress bandwidth fee; S3-compatible.
- **R2 Data Catalog** — tabel Iceberg di R2.
- **R2 SQL** — query engine serverless terdistribusi untuk R2 Data Catalog.
- **RealtimeKit / SFU / TURN** — infrastruktur real-time audio/video/data.
- **Rollbacks (Pages)** — revert instan ke deployment produksi sebelumnya.

## S

- **Sandbox SDK** — environment eksekusi kode terisolasi aman.
- **Secrets / Secrets Store** — nilai rahasia untuk Worker; Secrets Store untuk secret terstruktur
  reusable lintas akun.
- **Service Bindings** — Worker-ke-Worker via binding (internal, latensi rendah).
- **Smart Placement** — menempatkan Worker dekat data/backend yang diakses untuk optimasi latensi.
- **Smart Shield** — kelola traffic cerdas, optimasi delivery, lindungi origin.
- **Spectrum** — amankan & percepat aplikasi TCP/UDP apa pun (non-HTTP).
- **Stream** — simpan/encode/deliver video live & on-demand, satu API.

## T

- **Time Travel (D1)** — restore database ke menit apa pun dalam 30 hari terakhir.
- **Time Services** — NTP, NTS, Roughtime.
- **Turnstile** — alternatif CAPTCHA cerdas, non-intrusif.

## V

- **Vectorize** — vector database global untuk semantic/similarity search & RAG.
- **VPC (Workers VPC)** — Virtual Private Cloud Worker untuk konektivitas private cross-cloud.

## W

- **WAF (Web Application Firewall)** — filter traffic masuk, proteksi celah web app.
- **WAN (Cloudflare WAN)** — gantikan WAN legacy, hubungkan branch site ke Cloudflare.
- **Web Analytics** — Core Web Vitals & performa, 100% page view tanpa cookie/sampling.
- **WebSocket Hibernation** — kelola koneksi WebSocket efisien saat scale; object hibernate saat idle.
- **Workers** — platform serverless, isolate V8, edge-first.
- **Workers AI** — inferensi model AI serverless di GPU edge.
- **Workers Analytics Engine** — analytics unlimited-cardinality via write dari Worker + SQL query.
- **Workflows** — aplikasi multi-step durable (retry, sleep, wait event).
- **Wrangler** — CLI resmi Cloudflare Developer Platform.

## Z

- **Zero Trust** — filosofi "trust nothing, verify everything"; implementasi Cloudflare One.
