# 04 — Changelog Penting (per riset)

> Lapisan: **Referensi (9)** — changelog & rilis penting yang ditemui saat riset (per 2026-06).
> Selalu rujuk changelog resmi untuk daftar mutakhir.

## 2026-06 (saat riset)

- **2026-06-17 — Artifacts**: Manage Artifacts (namespaces, repos, files, forks, repo tokens) dari
  dashboard Cloudflare.
  https://developers.cloudflare.com/changelog/post/2026-06-17-dashboard-management/

- **2026-06-16 — Agents SDK v0.16.1**: tambah **Codemode runtime** & **connector model**, rebuild
  **browser automation** di atas **durable CDP sessions**, perbaiki **Think orchestration**, dan
  tambah **Voice output-device selection**.
  https://developers.cloudflare.com/changelog/post/2026-06-16-agents-sdk-v0161/

- **2026-06-16 — Images**: fitur optimasi baru — composite modes, percentage-based overlay dimensions,
  fit modes, **AI upscaling**.
  https://developers.cloudflare.com/changelog/post/2026-06-16-new-optimization-features/

- **2026-06-16 — Workers AI**: **GLM-5.2** (Z.ai flagship agentic coding model) kini tersedia di
  Workers AI.
  https://developers.cloudflare.com/changelog/post/2026-06-16-glm-52-workers-ai/

- **2026-06-16 — Workers VPC**: **TCP connections via `connect()` over VPC Networks** — VPC Network
  bindings kini support `connect()` Socket API untuk raw TCP, selain HTTP via `fetch()`.
  https://developers.cloudflare.com/changelog/post/2026-06-16-tcp-connect-vpc-networks/

- **2026-06-16 — Workers**: **Custom spans** untuk Workers tracing — buat trace span custom di kode
  Worker untuk instrumentasi logika aplikasi di samping instrumentasi platform otomatis.
  https://developers.cloudflare.com/changelog/post/2026-06-16-custom-spans/

- **2026-06-15 — WAF**: **Cloudforce One threat intelligence** di WAF rules — field `cf.intel.ip`
  untuk threat intel matching di custom rules & rate limiting rules.
  https://developers.cloudflare.com/changelog/post/2026-06-15-threat-intelligence-fields/

- **2026-06-15 — WAF Release** (managed rulesets 2026-06-15).
  https://developers.cloudflare.com/changelog/post/2026-06-15-waf-release/

## Rilis besar sebelumnya (konteks kanonik)

- **Developer Week 2025** (April 2025) — fokus AI agents di Cloudflare; Rita Kozlov membuka dengan
  lanskap development di era AI.
  https://blog.cloudflare.com/developer-week-2025-wrap-up/

- **Containers coming to Workers** (diumumkan April 2025, tersedia ~Juni 2025) — serverless containers
  di Workers.
  https://community.cloudflare.com/t/welcome-to-developer-week-2025/786645

- **Builder Day 2024** (Sep 2024) — 18 update besar Workers platform; integrasi dengan Anthropic
  Claude Managed Agents.
  https://blog.cloudflare.com/builder-day-2024-announcements/

- **gpt-oss di Workers AI** (Agu 2025) — model open-source OpenAI Day 0, support Responses API,
  Code Interpreter.
  https://blog.cloudflare.com/openai-gpt-oss-on-workers-ai/

- **AI Platform** — 14+ model providers tersedia via platform AI Cloudflare.
  https://blog.cloudflare.com/ai-platform/

- **Durable Object Facets** (April 2026) — Dynamic Workers instantiate Durable Objects dengan DB
  SQLite terisolasi masing-masing → "tiap app hasil agen punya DB sendiri".
  https://blog.cloudflare.com/durable-object-facets-dynamic-workers/

- **Code Mode** — eksekusi kode hasil LLM di Dynamic Worker segar per snippet.
  https://blog.cloudflare.com/code-mode

- **Project Think** — agent harness first-party Cloudflare.
  https://blog.cloudflare.com/project-think/

- **Agents Platform + Flue SDK** — stack tiga lapis (Framework/Harness/Runtime); Flue 1.0 Beta di
  atas Agents SDK.
  https://blog.cloudflare.com/agents-platform-flue-sdk/

## Catatan

- Changelog Cloudflare bergerak cepat. Untuk daftar lengkap & terbaru, selalu rujuk:
  https://developers.cloudflare.com/changelog/
- Tanggal di repo ini = saat riset (2026-06-18). Fitur/baru setelahnya belum tercakup.
