# 03 — Durable Objects

> Lapisan: **Compute (1)** — Worker khusus yang menggabungkan **compute + storage** secara stateful.

## Ringkasan kanonik

Durable Objects adalah blok bangunan untuk **aplikasi stateful & sistem terdistribusi**. Dengan
Durable Objects Anda bisa membangun: agen AI, aplikasi kolaboratif, interaksi real-time (chat),
tanpa perlu mengelola koordinasi state, storage terpisah, atau infrastruktur.

Tersedia di Free & Paid plan.

## Apa itu Durable Object?

Durable Object adalah **jenis khusus Cloudflare Worker** yang secara unik **menggabungkan compute
dengan storage**. Seperti Worker biasa, Durable Object:

- Otomatis diprovisikan **geografis dekat permintaan pertama**,
- **Start cepat** saat dibutuhkan,
- **Shut down** saat idle,
- Bisa berjumlah **jutaan** di seluruh dunia.

Tapi berbeda dari Worker biasa:

- Setiap Durable Object punya **nama globally-unique** → bisa dikirimi request dari mana saja,
  sehingga menjadi titik koordinasi antar banyak klien.
- Setiap Durable Object punya **durable storage** terlampir; karena storage hidup bersama object,
  ia **strongly consistent** namun cepat diakses.

Dengan demikian Durable Objects memungkinkan **aplikasi serverless yang stateful**.

## Kapabilitas utama

- **In-memory State** — koordinasi koneksi antar banyak klien/event dalam satu object.
- **Storage API** — storage transaksional, strongly consistent, serializable (SQLite-backed).
- **WebSocket Hibernation** — kelola banyak koneksi WebSocket secara efisien saat scale; object
  "hibernate" saat idle untuk hemat biaya, bangun saat pesan datang.
- **Alarms** — trigger Durable Object untuk menjalankan compute di masa depan pada interval kustom.

## Use case kanonik

- Aplikasi kolaboratif (editor bersama, whiteboard).
- Chat real-time & live notifications.
- Multiplayer games.
- Sistem terdistribusi yang butuh koordinasi & single-point-of-truth per key.
- **Agent stateful** — satu Durable Object per sesi agen (dasar Agents SDK).

## Durable Object Facets (baru)

**Durable Object Facets** memungkinkan Dynamic Workers meng-instantiate Durable Objects dengan
**database SQLite terisolasi** masing-masing — penting untuk arsitektur "tiap app hasil agen punya
DB sendiri".

## Sumber

- Durable Objects overview: https://developers.cloudflare.com/durable-objects/
- Get started: https://developers.cloudflare.com/durable-objects/get-started/
- What are Durable Objects?: https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/
- In-memory State: https://developers.cloudflare.com/durable-objects/reference/in-memory-state/
- SQLite Storage API: https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/
- WebSocket Hibernation: https://developers.cloudflare.com/durable-objects/best-practices/websockets/
- Alarms: https://developers.cloudflare.com/durable-objects/api/alarms/
- Container API: https://developers.cloudflare.com/durable-objects/api/container/
- Facets blog: https://blog.cloudflare.com/durable-object-facets-dynamic-workers/
- Limits: https://developers.cloudflare.com/durable-objects/platform/limits/
- Pricing: https://developers.cloudflare.com/durable-objects/platform/pricing/
