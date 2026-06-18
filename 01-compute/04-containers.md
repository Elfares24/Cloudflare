# 04 — Containers

> Lapisan: **Compute (1)** — serverless containers yang dipanggil dari Worker untuk beban berat.

## Ringkasan kanonik

Containers **menambah Worker dengan container serverless**. Tersedia di **Workers Paid plan**.
Anda bisa menjalankan kode dalam **bahasa pemrograman apa pun**, untuk **runtime apa pun**, sebagai
bagian dari aplikasi yang dibangun di atas Workers.

Deploy image container ke **"Region: Earth"** tanpa mengelola infrastruktur — cukup definisikan
Worker dan jalankan `wrangler deploy`.

## Kapan pakai Containers

- Aplikasi **resource-intensive**: butuh CPU core paralel, memori besar, atau disk besar.
- Aplikasi/library yang butuh **filesystem penuh, runtime spesifik, atau environment Linux**.
- Aplikasi/tool yang sudah didistribusikan sebagai **container image**.

## Model: Worker sebagai pengendali

Container instance di-spin up **on-demand** dan dikendalikan oleh kode yang Anda tulis di Worker.
Alih-alih merantaian API call atau menulis Kubernetes operator, Anda **cukup tulis JavaScript**:

```js
import { Container, getContainer } from "@cloudflare/containers";

export class MyContainer extends Container {
  defaultPort = 4000;        // port container mendengarkan
  sleepAfter = "10m";        // hentikan instance jika tidak ada request 10 menit
}

export default {
  async fetch(request, env) {
    const { "session-id": sessionId } = await request.json();
    // ambil instance container untuk session ID
    const containerInstance = getContainer(env.MY_CONTAINER, sessionId);
    // teruskan request ke instance container di port default-nya
    return containerInstance.fetch(request);
  },
};
```

## Fitur

- **Stateless & stateful routing** — termasuk per-session.
- **Regional placement**.
- **Integrasi Workflow & Queue**.
- **Eksekusi kode hasil AI** (agen generate code → jalan di container terisolasi).
- **Workload short-lived** maupun long-lived.
- **SSH** ke instance berjalan via Wrangler.
- **Durable Object Container API** — runtime API low-level untuk start/stop/komunikasi langsung
  dari Durable Object.

## `sleepAfter`

Container bisa dikonfigurasi agar berhenti otomatis setelah tidak ada request selama durasi tertentu
(mis. `"10m"`) — hemat biaya untuk beban intermittent.

## Sumber

- Containers overview: https://developers.cloudflare.com/containers/
- Get started: https://developers.cloudflare.com/containers/get-started/
- Examples: https://developers.cloudflare.com/containers/examples/
- Wrangler containers commands: https://developers.cloudflare.com/workers/wrangler/commands/containers/
- Durable Object Container API: https://developers.cloudflare.com/durable-objects/api/container/
- SSH: https://developers.cloudflare.com/containers/ssh/
- Limits: https://developers.cloudflare.com/containers/platform-details/limits/
