# 02 — Cloudflare Pages

> Lapisan: **Compute (1)** — full-stack front-end yang langsung ter-deploy ke jaringan global.

## Ringkasan kanonik

Cloudflare Pages adalah platform untuk membangun **aplikasi full-stack serverless** yang langsung
ter-deploy ke jaringan global Cloudflare. Tersedia di semua plan.

Pages khusus ramah front-end & framework modern (Next.js, Astro, React, Vue, SvelteKit, Hugo, dll)
dengan **Git-integration** sebagai jalur deploy utama.

## Cara deploy

- **Git integration** — hubungkan provider Git (GitHub/GitLab), auto-deploy tiap push.
- **Direct Upload** — unggah asset prebuilt langsung ke Pages.
- **C3 (create-cloudflare)** — scaffold + deploy dari CLI.

## Pages Functions

**Pages Functions** memungkinkan kode server-side di Pages → fungsionalitas dinamis tanpa server
dedicated. Pages Functions pada dasarnya adalah **Workers** yang ter-deploy sebagai bagian dari
proyek Pages (fusi Workers & Pages). Bisa akses bindings: D1, KV, R2, Queues, AI, dsb.

## Fitur operasional

- **Rollbacks** — revert instan ke deployment produksi sebelumnya.
- **Redirects** — atur redirect via `_redirects` file.
- **Headers** — atur security/headers via `_headers` file.
- **Preview deployments** — tiap branch dapat URL preview.

## Limit (kanonik)

- Free plan: **500 deploy/bulan** (lihat halaman limits resmi untuk detail mutakhir).

## Kapan pakai Pages vs Workers?

Garis besar kanonik saat ini:

- **Pages** = fokus front-end + Git-driven deploy + preview per branch.
- **Workers** = fokus API/compute + `wrangler deploy` + fleksibilitas penuh.
- Banyak fungsionalitas tumpang tindih karena Pages Functions = Workers. Untuk proyek baru full-stack,
  banyak tim memakai **Workers + static assets** (Workers asset binding) sebagai pola modern.

## Sumber

- Pages overview: https://developers.cloudflare.com/pages/
- Get started (Git): https://developers.cloudflare.com/pages/get-started/git-integration/
- Direct Upload: https://developers.cloudflare.com/pages/get-started/direct-upload/
- Pages Functions: https://developers.cloudflare.com/pages/functions/
- Rollbacks: https://developers.cloudflare.com/pages/configuration/rollbacks/
- Redirects: https://developers.cloudflare.com/pages/configuration/redirects/
- Framework guides: https://developers.cloudflare.com/pages/framework-guides/
- Limits: https://developers.cloudflare.com/pages/platform/limits/
