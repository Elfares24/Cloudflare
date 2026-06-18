# 02 — Stack Agentic (Framework / Harness / Runtime)

> Lapisan: **Patterns (8)** — pola tiga lapis untuk AI agen produksi (kanonik, dari blog resmi).

## Tiga lapisan stack agentic

Sumber blog resmi (agents-platform-flue-sdk) merumuskan munculnya **stack tiga lapis** untuk AI
produksi — dari DX pengguna turun ke primitif platform:

### Lapisan 1 — Framework (mis. Flue)
Struktur proyek, konvensi, integrasi, CLI, dan developer experience untuk membangun agen.
Framework membungkus harness dengan pola yang membuat agen produktif untuk dibangun.

- **Flue** (dari tim Astro, open-source) — framework pertama di atas Agents SDK.
- Karakteristik Flue: **deklaratif** — Anda tidak menulis skrip apa yang dilakukan agen, Anda
  mendeskripsikan **apa yang agen tahu** (model, skills, sandbox, instructions). Agen menyelesaikan
  tugas apa pun yang diberikan secara otonom.

### Lapisan 2 — Harness (mis. Pi, Project Think)
Loop agen yang memanggil tool, membaca hasil, mengelola konteks, dan terus berjalan sampai tugas
selesai. Harness tidak bisa menyelesaikan masalah distributed system sendirian — ia bergantung pada
platform untuk state/storage/compute.

- **Pi** — harness yang dipakai Flue (juga dipakai OpenClaw).
- **Project Think** — harness first-party Cloudflare, highly optimized untuk pengalaman agen native.

### Lapisan 3 — Runtime / Platform (Cloudflare Agents SDK)
Compute, state, dan storage primitives — segalanya di atasnya bergantung pada lapisan ini.

- **Durable execution** (Fibers via `runFiber()` / `stash()` / `onFiberRecovered()`).
- **Dynamic code execution** (`@cloudflare/codemode` / Dynamic Workers).
- **Durable filesystem** (`@cloudflare/shell`).
- **Dynamic workflows** (`@cloudflare/dynamic-workflows` / `runWorkflow()`).
- **Bindings** ke ekosistem (AI Gateway, Browser Run, Email Service, Agent Memory, AI Search,
  Containers, inferensi 14+ providers) — tanpa ekspos kredensial.

## Mengapa pemisahan tiga lapis penting

Setiap harness yang berjalan di cloud menghadapi **masalah distributed system yang sama**:

- Agen diinterupsi → bagaimana resume tanpa hilang konteks / buang token?
- Agen butuh jalankan kode tidak terpercaya → bagaimana aman?
- Agen butuh tool yang dilatih untuknya → bagaimana akses tanpa bocor kredensial?

Harness tidak bisa solve sendiri karena tied ke state/storage/compute. Maka **platform** harus
menyediakan primitif. Agents SDK = lapisan bawah itu, tersedia untuk harness/framework apa pun.

## Pola deploy Flue di Cloudflare

Saat target Cloudflare, **tiap Flue agent menjadi Durable Object**:

- Cloudflare auto-scale ke sebanyak mungkin agen yang dibutuhkan.
- Masing-masing punya storage & compute terisolasi.
- Tidak perlu provision server, sticky session, atau khawatir noisy neighbors.
- Durable execution via `runFiber()`, `stash()`, `onFiberRecovered()`.
- `@cloudflare/codemode` + `@cloudflare/shell` untuk sandbox & virtual filesystem.

## Durable Streams (Filosofi Flue)

Flue menyimpan setiap event (prompt, tool response, model choice) sebagai **append-only log** —
ledger yang tak berubah. State agen tidak pernah volatile: bila proses mati, proses lain ambil log
& lanjut dari step terakhir persis.

## Sumber

- Blog "Agents Platform + Flue SDK": https://blog.cloudflare.com/agents-platform-flue-sdk/
- Project Think: https://blog.cloudflare.com/project-think/
- Flue: https://flueframework.com/ , https://flueframework.com/blog/flue-1-0-beta/
- `@flue/runtime` (npm): https://www.npmjs.com/package/@flue/runtime
- Pi harness: https://pi.dev/
- OpenClaw: https://openclaw.ai/
- Flue source (Cloudflare target): https://github.com/withastro/flue
- Agents SDK: https://developers.cloudflare.com/agents/
- Think docs: https://github.com/cloudflare/agents/blob/main/docs/think/index.md
