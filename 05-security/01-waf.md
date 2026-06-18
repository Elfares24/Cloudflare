# 01 — WAF & Rate Limiting

> Lapisan: **Security (5)** — filter traffic masuk & proteksi celah web app.

## Ringkasan kanonik

Cloudflare **WAF (Web Application Firewall)** memfilter traffic masuk dan melindungi aplikasi dari
kerentanan web. Berjalan di edge — setiap request di-inspeksi sebelum sampai origin.

## Komponen WAF

- **Managed rulesets** — aturan yang dipelihara Cloudflare (OWASP, Cloudflare Specials, dsb.).
- **Custom rules** — aturan berbasis ekspresi (wirefilter) untuk logika spesifik Anda.
- **Rate limiting rules** — kontrol laju request masuk yang cocok ekspresi tertentu. Berbeda dari
  rate limit lama; terintegrasi di WAF modern.
- **Leaked credentials detection** — deteksi kredensial yang pernah bocor di request masuk.
- **Threat intelligence (Cloudforce One)** — field `cf.intel.ip` tersedia di custom rules & rate
  limiting rules untuk matching threat intel.

## Posisi dalam ekosistem

WAF bekerja bersama:

- **DDoS Protection** — mitigasi otomatis serangan volumetrik (lapisan bawah WAF).
- **Bot Management** — bedakan bot baik vs buruk.
- **API Shield** — proteksi khusus endpoint API (schema validation, dsb.).
- **Ruleset Engine** — engine bersama untuk rulesets lintas produk.

## Rate limiting (kanonik)

Rate limiting di WAF memungkinkan membatasi request per-klien/per-IP/per-identifier dalam window
waktu tertentu. Berguna untuk: mencegah brute force, proteksi endpoint mahal (mis. login, AI
inference), throttling abuse.

## Sumber

- WAF overview: https://developers.cloudflare.com/waf/
- Rate limiting rules: https://developers.cloudflare.com/waf/rate-limiting-rules/
- Leaked credentials: https://developers.cloudflare.com/waf/detections/leaked-credentials/
- Threat intelligence fields (changelog): https://developers.cloudflare.com/changelog/
- Ruleset Engine: https://developers.cloudflare.com/ruleset-engine/
- Cloudforce One (threat intel): https://developers.cloudflare.com/security-center/
