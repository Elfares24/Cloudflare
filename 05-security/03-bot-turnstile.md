# 03 — Bot Management & Turnstile

> Lapisan: **Security (5)** — proteksi bot buruk & verifikasi manusia tanpa CAPTCHA menyebalkan.

## Bot Management

**Cloudflare Bots** melindungi domain dari **bot traffic buruk**. Sistem membedakan bot baik
(search engine, monitor) vs bot buruk (scraping, credential stuffing, DDoS app layer).

Fitur (secara kanonik):

- **Super Bot Fight Mode** — mode dasar untuk bedakan bot verified vs automated.
- **Bot Management** (plan lanjutan) — kontrol granular berdasarkan bot score.
- **Sequence rules / Fraud Detection** — aturan sekuens yang memakai cookie untuk melacak urutan &
  timing request (deteksi fraud berbasis pola perilaku).

## Turnstile

**Turnstile** adalah **alternatif CAPTCHA cerdas** Cloudflare. Menggantikan CAPTCHA tradisional
yang menyebalkan pengguna dengan verifikasi non-intrusif berbasis sinyal browser/telemetri.

Keunggulan kanonik:

- **Pengalaman pengguna lebih baik** — sering tanpa interaksi sama sekali.
- **Privasi lebih baik** — tidak seperti reCAPTCHA yang track pengguna lintas situs.
- **Gratis** untuk unlimited widgets.

Pemakaian: embed widget Turnstile di form → verifikasi token server-side via siteverify API.

## Kapan pakai apa?

- **Bot Management** → proteksi otomatis di edge untuk traffic masuk seluruh situs.
- **Turnstile** → verifikasi "ini manusia" di titik interaksi spesifik (form login, signup,
  checkout, password reset).

## Hubungan dengan ekosistem

- **WAF** — bot score bisa dipakai di custom rules WAF.
- **Challenges (Cloudflare Challenges)** — tantangan ringan untuk verifikasi bukan bot.
- **WARP / Cloudflare One** — pengguna korporat ter-autentikasi tidak tertangkap challenge bot.

## Sumber

- Bots overview: https://developers.cloudflare.com/bots/
- Sequence rules / Fraud Detection: https://developers.cloudflare.com/bots/additional-configurations/sequence-rules/
- Turnstile: https://developers.cloudflare.com/turnstile/
- Cloudflare Challenges: https://developers.cloudflare.com/cloudflare-challenges/
