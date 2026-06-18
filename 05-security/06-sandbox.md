# 06 — Sandbox SDK

> Lapisan: **Security (5)** — environment eksekusi kode terisolasi yang aman.

## Ringkasan kanonik

**Sandbox SDK** Cloudflare memungkinkan membangun **environment eksekusi kode yang terisolasi dan
aman**. Ini adalah lapisan untuk menjalankan kode yang tidak terpercaya — krusial untuk agen AI yang
men-generate & mengeksekusi kode, serta platform multi-tenant yang menjalankan kode user.

## Posisi dalam ekosistem

Sandbox SDK berkerabat dengan **Dynamic Workers** & **Code Mode**:

- **Dynamic Workers** — Worker terisolasi on-demand untuk eksekusi kode.
- **`@cloudflare/codemode`** — Code Mode, menjalankan snippet kode hasil LLM di Dynamic Worker
  segar per snippet (fresh isolate, binding terbatas, < 10ms start).
- **Sandbox SDK** — lapisan SDK untuk membangun sandbox terkelola di atas primitif tersebut.

## Mengapa penting untuk agen

Saat agen menulis kode lalu menjalankannya, Anda butuh jaminan isolasi:

- Kode hasil LLM tidak boleh mengakses kredensial lain.
- Hanya kapabilitas yang Anda berikan (via binding) yang tersedia.
- Eksekusi satu snippet tidak bocor ke snippet lain.

Sandbox SDK menyediakan ini. Isolate mulai cepat & murah vs container — cocok untuk eksekusi
frekuensi tinggi per tool call agen.

## Use case kanonik

- **Agent code execution** — agen tulis fungsi → jalan di sandbox.
- **Multi-tenant code platform** — tiap user/app jalankan kode terisolasi.
- **CI linting / quick eval** — evaluasi kode input tanpa risiko ke host.

## Hubungan dengan Containers

- **Sandbox SDK / Dynamic Workers / Code Mode** → eksekusi ringan, isolate, cepat, murah.
- **Containers** → butuh OS penuh, runtime spesifik, beban berat (mis. `npm install`, git, compiler).

Pilih sesuai berat beban: ringan & sering → Sandbox/Dynamic Workers; berat & butuh OS → Containers.

## Sumber

- Sandbox SDK overview: https://developers.cloudflare.com/sandbox/
- Dynamic Workers: https://developers.cloudflare.com/dynamic-workers/
- Code Mode (blog): https://blog.cloudflare.com/code-mode
- `@cloudflare/codemode` (npm): https://www.npmjs.com/package/@cloudflare/codemode
- Containers: https://developers.cloudflare.com/containers/
