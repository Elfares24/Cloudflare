# 05 — Queues (Message Queue)

> Lapisan: **Storage (2)** — antrian pesan dengan pengiriman terjamin tanpa biaya egress.

## Ringkasan kanonik

Cloudflare Queues terintegrasi dengan Workers dan memungkinkan membangun aplikasi yang bisa:

- **Guarantee delivery** (pengiriman terjamin),
- **Offload work from a request** (memindahkan pekerjaan dari request synchronous),
- **Send data Worker-to-Worker**,
- **Buffer / batch data**.

Tersedia di Free & Paid plan. Tidak ada biaya egress bandwidth.

## Kapabilitas

- **Pull consumers** — consumer berbasis pull via HTTP dari infrastruktur di luar Workers
  (berguna untuk integrasi sistem on-prem/non-Cloudflare).
- **Batching & retries** — proses pesan dalam batch, dengan retry otomatis.
- **Dead-letter queues** — pesan gagal persistent.
- **Event subscriptions** — kelola subscription event untuk queue.

## Konfigurasi

Queue dikonfigurasi via Wrangler (`wrangler.jsonc`) dengan binding, lalu dipakai via JavaScript API
(`env.QUEUE.send()`, consumer handler `queue()`).

## Use case kanonik

- **Asynchronous processing** — offload pekerjaan berat dari request pengguna.
- **Worker-to-Worker** komunikasi via pesan.
- **Buffering** untuk beban burst.
- **Batching** sebelum tulis ke R2/D1/eksternal.

## Hubungan dengan produk lain

- **R2** — output batch.
- **Workflows** — orchestration multi-step yang bisa dipicu dari queue.
- **Containers** — beban berat yang dikonsumsi dari queue.

## Sumber

- Queues overview: https://developers.cloudflare.com/queues/
- Get started: https://developers.cloudflare.com/queues/get-started/
- Delivery guarantees: https://developers.cloudflare.com/queues/reference/delivery-guarantees/
- How queues works: https://developers.cloudflare.com/queues/reference/how-queues-works/
- Configure queues: https://developers.cloudflare.com/queues/configuration/configure-queues/
- Batching & retries: https://developers.cloudflare.com/queues/configuration/batching-retries/
- Pull consumers: https://developers.cloudflare.com/queues/configuration/pull-consumers/
- JavaScript APIs: https://developers.cloudflare.com/queues/configuration/javascript-apis/
- Event subscriptions: https://developers.cloudflare.com/queues/event-subscriptions/
- Pricing: https://developers.cloudflare.com/queues/platform/pricing/
- Limits: https://developers.cloudflare.com/queues/platform/limits/
