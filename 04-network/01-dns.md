# 01 — DNS

> Lapisan: **Network (4)** — DNS otoritatif tercepat & andal.

## Ringkasan kanonik

Cloudflare DNS adalah **DNS otoritatif tercepat di dunia** — secara konsisten menempati peringkat #1
di DNSPerf. Gratis, **API-managed penuh**, dan mendukung **DNSSEC**.

DNS adalah pintu masuk kanonik: sebelum traffic sampai ke compute/storage/security Cloudflare,
resolusi nama terjadi di sini. Karena Cloudflare memakai **Anycast**, query DNS dijawab dari lokasi
terdekat → latensi rendah + ketahanan tinggi.

## Varian DNS Cloudflare

- **DNS (authoritative)** — https://developers.cloudflare.com/dns/
- **DNS Firewall** — mempercepat & melindungi nameserver otoritatif pihak ketiga
  (https://developers.cloudflare.com/dns/dns-firewall/).
- **Internal DNS** — DNS Cloudflare untuk resource internal/private
  (https://developers.cloudflare.com/dns/internal-dns/).

## Konsep kanonik

- **Zones** — domain yang dikelola di Cloudflare.
- **DNS records** — A, AAAA, CNAME, MX, TXT, NS, SRV, CAA, dsb.
- **DNSSEC** — peningkatan keamanan resolusi (tanda tangan kriptografis).
- **CNAME flattening** — Cloudflare meratakan CNAME di apex agar apex bisa jadi alias.
- ** proxied (orange cloud) vs DNS-only (grey cloud)** — record yang di-proxied lewat jaringan
  Cloudflare (aktifkan CDN/security), DNS-only hanya resolusi nama.

## Hubungan dengan ekosistem

- **Registrar** — beli/perpanjang domain di harga pokok + lapisan keamanan tambahan DNS records.
- **SSL/TLS** — setelah DNS arahkan ke Cloudflare, SSL/TLS mengenkripsi traffic.
- **CDN/Cache, WAF, Workers** — record yang di-proxied bisa memakai seluruh stack Cloudflare.

## Sumber

- DNS overview: https://developers.cloudflare.com/dns/
- DNS Firewall: https://developers.cloudflare.com/dns/dns-firewall/
- Internal DNS: https://developers.cloudflare.com/dns/internal-dns/
- Registrar: https://developers.cloudflare.com/registrar/
- (Lihat "Set up Authoritative DNS" di sidebar docs DNS resmi)
