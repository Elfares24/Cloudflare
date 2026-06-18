# 01 — Cloudflare Images

> Lapisan: **Media (6)** — simpan, transformasi, optimasi, dan deliver gambar skala besar.

## Ringkasan kanonik

Cloudflare Images menangani **konversi format, responsive sizing, dan intelligent caching** gambar
secara global. Satu API untuk seluruh pipeline gambar: upload, transform, optimize, deliver.

## Kapabilitas

- **Image storage & upload** — simpan gambar di Cloudflare.
- **Image transformation** — resize, crop, rotate, format conversion (WebP, AVIF).
- **Image optimization** — kompresi cerdas tanpa degradasi visual berlebihan.
- **Global delivery** — gambar di-cache di 330+ kota.

## Fitur optimasi baru (2026)

Per changelog, Images menambahkan:

- **Composite modes** baru.
- **Percentage-based overlay dimensions**.
- **Fit modes**.
- **AI upscaling** — perbesar gambar dengan AI untuk kualitas lebih tinggi.

## Variants

Anda definisikan **variants** (mis. thumbnail, square, hero) — Cloudflare auto-generate turunan
sesuai variant saat gambar di-upload. Ambil via URL variant.

## Posisi dalam ekosistem

- **R2** → source gambar bisa di R2.
- **Workers** → Worker bisa pakai Images API untuk transform dinamis.
- **CDN/Cache** → gambar di-cache global.
- **Vectorize / Workers AI** → captioning/klasifikasi gambar via model multimodal; vektor bisa
  referensi gambar di Images/R2.

## Sumber

- Images overview: https://developers.cloudflare.com/images/
- (Lihat variants, transformations, API di sidebar docs Images resmi)
- Changelog optimasi baru: https://developers.cloudflare.com/changelog/
