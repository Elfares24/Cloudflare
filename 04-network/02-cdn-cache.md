# 02 — CDN & Cache

> Lapisan: **Network (4)** — caching konten global untuk performa tinggi & latensi rendah.

## Ringkasan kanonik

Cloudflare CDN melakukan **caching konten default untuk asset statis** di **330+ kota** di seluruh
dunia, dengan **purge instan** dan **Cache Rules** untuk kontrol granular.

CDN/Cache adalah lapisan performa paling dasar Cloudflare: konten statis (gambar, CSS, JS, video,
file) di-cache dekat pengguna → beban origin turun, latensi turun.

## Cache Rules

**Cache Rules** memberi kontrol penuh atas apa yang di-cache, berapa lama, dan bagaimana. Anda bisa
menyesuaikan TTL, eligibility cache, berdasarkan URL path/headers/cookie/device.

## Fitur terkait

- **Cache Reserve** — cache konten website di persistent data store (tier lebih dalam, mengurangi
  eviksi & beban origin).
- **Smart Shield** — minim beban origin & percepat konten dinamis.
- **Speed** — optimasi delivery: minifikasi, Brotli, Early Hints, HTTP/3.
- **Argo Smart Routing** — route traffic via jalur jaringan tercepat & andal.

## Cache vs Workers untuk personalisasi

- **Cache (CDN)** → konten sama untuk semua (atau subset via cache key rules).
- **Workers** → personalisasi dinamis di edge tanpa hit origin.

## Cache API (dari Worker)

Worker bisa berinteraksi dengan cache via **Cache API** — `caches.default.put/get/match` — untuk
kontrol cache programatik di edge (mis. cache hasil komputasi Worker).

## Sumber

- Cache overview: https://developers.cloudflare.com/cache/
- Get started (Cache Rules): https://developers.cloudflare.com/cache/get-started/
- Cache Reserve: https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/
- Smart Shield: https://developers.cloudflare.com/smart-shield/
- Speed: https://developers.cloudflare.com/speed/
- Argo Smart Routing: https://developers.cloudflare.com/argo-smart-routing/
