# 01 — Wrangler CLI

> Lapisan: **Developer Tools (7)** — CLI resmi Cloudflare Developer Platform.

## Ringkasan kanonik

**Wrangler** adalah command-line interface (CLI) Cloudflare Developer Platform untuk mengelola
proyek Worker. Ini adalah gerbang kanonik untuk develop, build, dan deploy hampir semua produk
Developer Platform (Workers, Pages, D1, R2, KV, Queues, Workflows, Containers, Vectorize, AI,
Agents, dll).

## Area fungsional

Wrangler mencakup (per docs resmi):

- **API** — set API programatik untuk integrasi workflow lokal terkait Workers.
- **Bundling** — bundling default Wrangler.
- **Commands** — create, develop, deploy Worker + produk lain.
- **Configuration** — file konfigurasi (`wrangler.jsonc` / `wrangler.toml`) untuk kustomisasi dev &
  deploy Worker + produk Developer Platform lain.
- **Custom builds** — kustomisasi cara kode di-compile sebelum diproses Wrangler.
- **Deprecations** — perbedaan antar versi Wrangler (deprecations & breaking changes).
- **Environments** — environment untuk konfigurasi berbeda pada Worker yang sama.
- **Install/Update Wrangler** — install + update ke versi lebih baru.
- **Migrations** — panduan migrasi untuk versi Wrangler spesifik.
- **System environment variables** — env var lokal yang mengubah perilaku Wrangler.

## Perintah kanonik yang sering dipakai

```bash
npx wrangler login           # autentikasi (di luar sandbox; di sandbox pakai API token)
npx wrangler deploy          # deploy Worker ke produksi
npx wrangler dev             # dev server lokal
npx wrangler tail            # stream log Worker
npx wrangler d1 create <name>          # buat D1 database
npx wrangler d1 migrations apply <db>  # terapkan migrasi D1
npx wrangler r2 bucket create <name>   # buat R2 bucket
npx wrangler kv:namespace create <ns>  # buat KV namespace
npx wrangler pages deploy dist         # deploy Pages
npx wrangler containers deploy <name>  # deploy container
npx wrangler secret put <KEY>          # set secret
```

## wrangler.jsonc (config kanonik)

Format **JSONC** (JSON + komentar) direkomendasikan. Mendukung bindings, environments, dan
validasi schema.

## Catatan sandbox (credit/ops aware)

Di sandbox AI Dev, `wrangler login` (OAuth) **tidak berfungsi**. Pakai API token via
`setup_cloudflare_api_key` (BYOK) atau `gsk hosted_*` (Genspark-hosted). Lihat skill
`sovereign-cf-byok-deploy` / `gsk-hosted-deploy`.

## Sumber

- Wrangler overview: https://developers.cloudflare.com/workers/wrangler/
- Commands: https://developers.cloudflare.com/workers/wrangler/commands/
- Configuration: https://developers.cloudflare.com/workers/wrangler/configuration/
- Install/Update: https://developers.cloudflare.com/workers/wrangler/install-and-update/
- Environments: https://developers.cloudflare.com/workers/wrangler/environments/
- API: https://developers.cloudflare.com/workers/wrangler/api/
