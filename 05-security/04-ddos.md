# 04 — DDoS Protection

> Lapisan: **Security (5)** — mitigasi DDoS otomatis tanpa kompromi performa.

## Ringkasan kanonik

Cloudflare **DDoS Protection** melindungi dari serangan DDoS **secara otomatis** dengan performa
yang tidak dikompromikan. Selalu-on, tanpa konfigurasi untuk dasarnya; bisa di-tune lebih lanjut.

## Lapisan mitigasi

Cloudflare memitigasi DDoS di beberapa lapisan:

- **L3/L4 (jaringan)** — via **Magic Transit** & infrastruktur Anycast: volumetrik attack (UDP
  flood, SYN flood, amplification) diserap di skala jaringan Cloudflare.
- **L7 (aplikasi)** — via **WAF / Rate limiting / Bot Management**: HTTP flood, application-layer
  attack ditangani di edge per-request.

## Karakteristik kanonik

- **Otomatis** — deteksi & mitigasi tanpa intervensi manual untuk serangan umum.
- **Tidak ada downtime untuk proteksi** — tidak seperti beberapa layanan yang "fail open" atau
  men-degrade saat attack, Cloudflare menyerap attack di jaringan.
- **Unmetered mitigation** — lalu lintas serangan tidak dihitung ke bandwidth Anda (plan berbayar).
- **Tunable** — sensitivity rules, overrides untuk false positive.

## Hubungan dengan ekosistem

- **Magic Transit / Spectrum / BYOIP** — DDoS L3/L4 untuk IP space Anda.
- **WAF / Rate limiting** — DDoS L7 (HTTP).
- **Origin Rules / Load Balancing** — failover saat origin terkena dampak.
- **Waiting Room** — kelola burst traffic yang sah (mis. flash sale) agar origin tidak jatuh.

## Sumber

- DDoS Protection overview: https://developers.cloudflare.com/ddos-protection/
- (Lihat rules & configuration di sidebar docs DDoS resmi)
- Magic Transit: https://developers.cloudflare.com/magic-transit/
- BYOIP: https://developers.cloudflare.com/byoip/
- Waiting Room: https://developers.cloudflare.com/waiting-room/
