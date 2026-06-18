# 06 — Hyperdrive

> Lapisan: **Storage (2)** — akselerasi kueri ke database eksternal (cached di edge).

## Ringkasan kanonik

Hyperdrive memungkinkan **menghubungkan Worker ke database eksternal** (mis. PostgreSQL yang sudah
Anda jalankan di cloud lain / on-prem) dengan **kueri yang dipercepat** melalui caching di edge
Cloudflare.

Dengan demikian Worker dapat memakai database yang sudah ada tanpa migrasi, namun tetap mendapat
latensi rendah karena hasil kueri yang sering dipakai di-cache secara global.

## Posisi kanonik

Hyperdrive menjawab kebutuhan: "Saya sudah punya DB di tempat lain, tapi ingin Worker saya tetap
cepat." Alih-alih memaksa migrasi ke D1, Hyperdrive memberi jalan tengah — koneksi + caching edge.

## Kapabilitas (secara kanonik)

- Koneksi ke database eksternal yang support protokol yang kompatibel (mis. PostgreSQL).
- Connection pooling di edge.
- Query result caching untuk menurunkan latensi & beban origin.
- Dikonfigurasi via Wrangler sebagai binding.

## Kapan pakai Hyperdrive vs D1?

- **D1** → database native Cloudflare (SQLite), fully managed, replikasi baca global.
- **Hyperdrive** → akselerasi DB eksternal yang sudah ada; tanpa migrasi data.

## Sumber

- Hyperdrive overview: https://developers.cloudflare.com/hyperdrive/
- (Lihat get-started & configuration di sidebar docs Hyperdrive resmi)
