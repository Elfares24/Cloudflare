# 05 — Dynamic Workers

> Lapisan: **Compute (1)** — Worker terisolasi yang di-spin up on-demand untuk mengeksekusi kode.

## Ringkasan kanonik

Dynamic Workers memungkinkan Anda **men-spin up Worker terisolasi on-demand** untuk mengeksekusi
kode. Ini adalah fondasi untuk menjalankan **kode yang tidak terpercaya** (mis. kode hasil generate
agen AI) dengan aman.

## Posisi dalam ekosistem

Dynamic Workers adalah primitif di balik beberapa produk kunci:

- **`@cloudflare/codemode`** (Code Mode) — menjalankan snippet kode hasil LLM dalam Dynamic Worker
  segar per snippet, hanya dengan binding yang Anda sediakan. Isolate mulai < 10ms dan ~$0.002/load
  — jauh lebih cepat & murah daripada boot container untuk setiap tool call agen.
- **Durable Object Facets** — Dynamic Worker meng-instantiate Durable Objects dengan database
  SQLite terisolasi masing-masing → "tiap app hasil agen punya DB sendiri".
- **Sandbox SDK** — environment eksekusi kode terisolasi aman (lihat domain Security).

## Mengapa penting untuk agen

Saat agen memakai tool, surface tool tumbuh cepat & model makin buruk memilih tool saat daftar
panjang. Pola yang lebih baik: beri model **satu tool yang mengeksekusi kode**. Model menulis fungsi
TypeScript yang memanggil API yang dibutuhkan, harness menjalankannya di **sandbox**.

Dynamic Workers menyediakan sandbox itu: **fresh isolate per snippet**, jalan, lalu dibuang.
Binding yang Anda sediakan → capability tanpa ekspos kredensial ke kode hasil generate.

## Dynamic Workflows

Dynamic Workers juga mendukung **dynamic workflows** — agen men-generate workflow saat runtime,
lalu engine Workflows mem-persist tiap step, retry kegagalan, dan bisa sleep berjam-jam / menunggu
event eksternal (mis. approval manusia). Lihat `@cloudflare/dynamic-workflows`.

## Sumber

- Dynamic Workers overview: https://developers.cloudflare.com/dynamic-workers/
- Dynamic Workflows usage: https://developers.cloudflare.com/dynamic-workers/usage/dynamic-workflows/
- Durable Object Facets (blog): https://blog.cloudflare.com/durable-object-facets-dynamic-workers/
- Code Mode (blog): https://blog.cloudflare.com/code-mode
- `@cloudflare/codemode` (npm): https://www.npmjs.com/package/@cloudflare/codemode
- Sandbox SDK: https://developers.cloudflare.com/sandbox/
