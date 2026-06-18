# 04 — Smart Routing & Speed

> Lapisan: **Network (4)** — optimasi jalur & performa delivery.

## Ringkasan kanonik

Lapisan "performance" Cloudflare mencakup sejumlah produk yang mengoptimalkan **jalur jaringan**
dan **delivery konten**:

- **Argo Smart Routing** — route traffic web melintasi jalur jaringan tercepat & andal.
- **Speed** — optimasi delivery aplikasi web: minifikasi, **Brotli compression**, **Early Hints**,
  **HTTP/3**, dan rekomendasi kecepatan.
- **Smart Shield** — kelola traffic secara cerdas, optimalkan content delivery, dan lindungi
  infrastruktur origin.
- **Load Balancing** — maksimalkan performa & availability aplikasi via distribusi traffic.
- **Health Checks** — monitor IP/hostname & notifikasi saat ada masalah.

## Argo Smart Routing

Alih-alih traffic mengambil jalur BGP default, Argo memilih jalur dengan latensi & loss terendah
di jaringan Cloudflare. Hasil: konten dinamis lebih cepat, terutama untuk origin yang jauh.

## Speed — fitur kunci

- **Early Hints** — kirim `103 Early Hints` untuk preconnect/preload sebelum respons final →
  percepat loading.
- **HTTP/3** — transport QUIC untuk koneksi lebih cepat & andal di jaringan tidak stabil.
- **Brotli** — kompresi lebih efisien dari gzip.
- **Minifikasi** — JS/CSS/HTML.
- **Rocket Loader** (legacy) — defer eksekusi JS.

## Load Balancing & Health Checks

- **Load Balancing** — pool origin + policy (round-robin, weighted, geo, dll) + failover.
- **Health Checks** — probe periodik; origin sakit dikeluarkan dari rotasi otomatis.

## Posisi dalam ekosistem

Lapisan ini **di atas DNS/CDN** dan **di bawah aplikasi (Workers/Pages)**: setelah DNS resolve &
cache miss, Smart Routing menentukan jalur; Load Balancing memilih origin; Speed mengoptimalkan
transfer.

## Sumber

- Argo Smart Routing: https://developers.cloudflare.com/argo-smart-routing/
- Speed: https://developers.cloudflare.com/speed/
- Smart Shield: https://developers.cloudflare.com/smart-shield/
- Load Balancing: https://developers.cloudflare.com/load-balancing/
- Health Checks: https://developers.cloudflare.com/health-checks/
