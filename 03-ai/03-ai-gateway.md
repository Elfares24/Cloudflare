# 03 — AI Gateway

> Lapisan: **AI (3)** — observasi & kontrol aplikasi AI. Tersedia di semua plan.

## Ringkasan kanonik

Cloudflare AI Gateway memberi **visibility & control** atas aplikasi AI. Dengan menghubungkan
aplikasi ke AI Gateway, Anda bisa:

- Mengumpulkan insight pemakaian via **analytics & logging**,
- Mengontrol scale dengan **caching, rate limiting, request retries, model fallback**, dll.

Cukup **satu baris kode** untuk mulai.

## Provider yang didukung

Workers AI, Anthropic, Google Gemini, OpenAI, Replicate, dan lainnya — bekerja dengan AI Gateway.
Pada dasarnya AI Gateway berperan sebagai proxy terkelola di depan provider AI Anda.

## Fitur utama

- **Analytics** — metrik: jumlah request, token, dan biaya menjalankan aplikasi.
- **Caching** — layani request langsung dari cache Cloudflare alih-alih provider asli → lebih cepat
  & hemat biaya.
- **Rate limiting** — kontrol scale dengan membatasi jumlah request.
- **Request retries & model fallback** — ketahanan saat provider gagal.
- **Universal `@cf/ai-async` / gateway endpoints** — satu endpoint untuk banyak provider.

## Posisi dalam ekosistem AI

AI Gateway adalah **lapisan kontrol/observasi** di depan inferensi:

- Untuk **Workers AI** (native) maupun provider eksternal (OpenAI/Anthropic/Google/Replicate).
- Memberi per-agent/per-app spend tracking & limits — krusial untuk arsitektur multi-agen.
- Dipakai Agents SDK via binding agar agen menggunakan model tanpa kredensial bocor.

## Mengapa penting untuk produksi

Saat aplikasi AI scale, biaya & reliabilitas jadi masalah. AI Gateway memberi:

- **Visibilitas biaya** per request/token.
- **Kontrol** lewat cache + rate limit + fallback.
- **Ketahanan** lewat retry saat provider timeout.

## Sumber

- AI Gateway overview: https://developers.cloudflare.com/ai-gateway/
- Get started: https://developers.cloudflare.com/ai-gateway/get-started/
- Models (browse): https://developers.cloudflare.com/ai/models/
- Analytics: https://developers.cloudflare.com/ai-gateway/observability/analytics/
- Caching: https://developers.cloudflare.com/ai-gateway/features/caching/
- Rate limiting: https://developers.cloudflare.com/ai-gateway/features/rate-limiting/
- Providers: https://developers.cloudflare.com/ai-gateway/usage/providers/
