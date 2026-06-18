# 01 — Cloudflare Workers

> Lapisan: **Compute (1)** — serverless execution environment di tepi jaringan Cloudflare.

## Ringkasan kanonik

Cloudflare Workers adalah platform serverless untuk membangun, men-deploy, dan menskalakan aplikasi
di jaringan global Cloudflare dengan satu perintah — tanpa mengelola infrastruktur, tanpa konfigurasi
kompleks, tanpa cold-start region.

Workers berjalan di atas **isolate V8** (bukan container/VM), sehingga startup sangat cepat dan
ringan. Eksekusi terjadi dekat dengan pengguna (edge-first).

## Yang ditawarkan Workers

- **Performa cepat & andal** di mana pun di dunia.
- **Full-stack apps** dengan framework pilihan: React, Vue, Svelte, Next, Astro, React Router, dll.
- **Multi-bahasa**: JavaScript, TypeScript, Python, Rust, WebAssembly, dll.
- **Observability bawaan** (logs, metrics).
- **Pricing fleksibel** — gratis untuk mulai, terjangkau saat scale.

## Menghubungkan ke data via Bindings

Inti Workers adalah **Bindings** — hubungan langsung ke capability storage/compute tanpa kredensial:

- Storage: **D1** (SQL), **KV** (key-value), **Queues** (message), **Hyperdrive** (akselerasi DB eksternal)
- Compute: **Workers AI** (GPU serverless), **Workflows** (durable multi-step), **Vectorize** (vector DB), **R2** (object)
- Media: **Cache/CDN**, **Images**

Bindings berarti: deklarasi di `wrangler.jsonc` → `env.BINDING` tersedia di kode. Tidak ada
connection string/API key di kode — keamanan tingkat platform.

## Mulai cepat

```bash
npm create cloudflare@latest my-app
```

Deploy template dari dashboard atau via Wrangler CLI (`wrangler deploy`).

## Smart Placement

**Smart Placement** mengoptimalkan latensi: Worker ditempatkan dekat dengan data/backend yang
diaksesnya, bukan selalu dekat pengguna — penting untuk Worker yang berat berinteraksi dengan DB/API.

## Hubungan dengan produk compute lain

- **Pages** → front-end full-stack (sekarang fusi dengan Workers; Pages Functions = Workers).
- **Durable Objects** → Worker khusus yang **stateful** (compute + storage strongly-consistent).
- **Workflows** → Worker multi-step durable (retry, sleep, wait event).
- **Containers** → beban berat yang butuh OS penuh, dipanggil dari Worker.
- **Dynamic Workers** → Worker terisolasi on-demand (untuk kode yang tidak terpercaya, mis. hasil agen).

## Sumber

- Workers overview: https://developers.cloudflare.com/workers/
- Get started guide: https://developers.cloudflare.com/workers/get-started/guide/
- Bindings: https://developers.cloudflare.com/workers/runtime-apis/bindings/
- Smart Placement: https://developers.cloudflare.com/workers/configuration/placement/
- Framework guides: https://developers.cloudflare.com/workers/framework-guides/
- Storage options: https://developers.cloudflare.com/workers/platform/storage-options/
