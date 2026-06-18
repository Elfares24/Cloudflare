# 04 — Observability & Logs

> Lapisan: **Developer Tools (7)** — visibilitas performa, keamanan, dan reliabilitas.

## Ringkasan kanonik

Cloudflare menyediakan berbagai produk observability untuk memvisualisasikan data performa,
keamanan, dan reliabilitas yang dikumpulkan dari produk Cloudflare.

## Produk observability

- **Analytics** — visualisasi data performa/keamanan/reliabilitas lintas produk.
- **GraphQL Analytics API** — akses data HTTP request & produk Cloudflare via GraphQL. Cocok untuk
  dashboard custom & automation.
- **Workers Analytics Engine** — analytics **unlimited-cardinality** skala besar via API write dari
  Worker + SQL API untuk query. Beda dari Analytics umum: dirancang untuk event analytics dengan
  dimensi banyak (mis. per-user, per-feature).
- **Logs** — akses log detail dengan metadata dari produk Cloudflare (Logpush ke destination
  eksternal: S3, R2, Datadog, dsb.).
- **Log Explorer** — simpan & jelajahi log di dashboard/API Cloudflare langsung (tanpa destination
  eksternal).
- **Web Analytics** — analitik performa web: Core Web Vitals & data performa dari 100% page view
  tanpa cookie / sampling.
- **Workers Observability (logs/metrics)** — log & metric bawaan untuk Worker (lihat docs Workers).
- **Notifications** — definisikan apa yang ingin di-notifikasi & bagaimana.

## Workers Tracing — custom spans (baru)

Worker tracing kini mendukung **custom spans** — buat trace span custom di kode Worker untuk
instrumentasi logika aplikasi spesifik, di samping instrumentasi platform otomatis. Penting untuk
distributed tracing di arsitektur multi-Worker.

## Posisi dalam ekosistem

Observabilitas menyatukan sinyal dari seluruh lapisan:

- **Network** (DNS, Cache, Argo) → Analytics.
- **Security** (WAF, Bot, DDoS) → Security Events, Analytics.
- **Compute** (Workers, DO, Workflows) → Workers Observability, Analytics Engine.
- **AI** (Workers AI, AI Gateway) → AI Gateway analytics (token, cost).

## Sumber

- Analytics: https://developers.cloudflare.com/analytics/
- GraphQL Analytics API: https://developers.cloudflare.com/analytics/graphql-api/
- Workers Analytics Engine: https://developers.cloudflare.com/analytics/analytics-engine/
- Logs: https://developers.cloudflare.com/logs/
- Log Explorer: https://developers.cloudflare.com/log-explorer/
- Web Analytics: https://developers.cloudflare.com/web-analytics/
- Workers Observability (logs): https://developers.cloudflare.com/workers/observability/logs/
- Custom spans changelog: https://developers.cloudflare.com/changelog/
- Notifications: https://developers.cloudflare.com/notifications/
