# 05 — API Shield

> Lapisan: **Security (5)** — identifikasi & tangani kerentanan API.

## Ringkasan kanonik

**API Shield** membantu mengidentifikasi dan menangani **kerentanan API** Anda. Karena API kini
menjadi permukaan serangan utama banyak aplikasi (mobile app, SPA, agen), API Shield memberi lapisan
proteksi khusus di atas WAF umum.

## Kapabilitas (secara kanonik)

- **API Discovery** — otomatis temukan & petakan endpoint API dari traffic yang lewat Cloudflare.
- **Schema validation** — validasi request terhadap schema (OpenAPI/Swagger) — tolak request yang
  tidak sesuai sebelum sampai origin.
- **Rate limiting per-endpoint** — throttle per route, per klien.
- **Sequence rules** — deteksi urutan panggilan API yang tidak wajar (mis. skip step autentikasi).
- **JWT validation** — verifikasi token di edge.

## Mengapa penting

Banyak API bocor karena: endpoint tidak terdokumentasi (shadow API), input tidak tervalidasi,
BOLA (Broken Object Level Authorization), rate limit absen. API Shield menutup celah ini di edge.

## Hubungan dengan ekosistem

- **WAF** — API Shield bekerja di atas ruleset engine WAF.
- **Bot Management** — bedakan klien API sah vs abuse.
- **Leaked credentials detection** — deteksi token bocor di request.
- **Workers** — API yang di-host di Workers juga mendapat proteksi edge ini.

## Sumber

- API Shield overview: https://developers.cloudflare.com/api-shield/
- (Lihat discovery, schema validation, dll. di sidebar docs API Shield resmi)
- WAF: https://developers.cloudflare.com/waf/
- Ruleset Engine: https://developers.cloudflare.com/ruleset-engine/
