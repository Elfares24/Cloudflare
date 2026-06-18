# 06 — Magic Transit / Spectrum / WAN / Mesh

> Lapisan: **Network (4)** — konektivitas tingkat jaringan (L3/L4) & non-HTTP.

## Ringkasan kanonik

Selain HTTP/CDN, Cloudflare menyediakan lapisan konektivitas jaringan yang lebih dalam untuk
trafik non-HTTP dan jaringan korporat:

- **Magic Transit** — fungsi jaringan skala Cloudflare untuk jaringan on-premise, cloud-hosted, dan
  hybrid (L3, termasuk DDoS protection di level jaringan).
- **Spectrum** — amankan & percepat aplikasi berbasis **TCP/UDP** apa pun (bukan hanya HTTP).
- **Cloudflare WAN** — gantikan WAN legacy & hubungkan traffic source apa pun ke jaringan Cloudflare
  secara aman.
- **Cloudflare Mesh** — hubungkan service & device dengan mesh networking terenkripsi post-quantum.
- **Multi-Cloud Networking** — otomatisasi resource discovery & sederhanakan manajemen infrastruktur
  public cloud.

## Magic Transit

Membawa fungsi jaringan (routing, firewall, DDoS mitigation) ke jaringan Anda dengan skala
Cloudflare. Traffic BGP di-anycast ke Cloudflare, difilter, diteruskan ke origin Anda via GRE
tunnel / tunnel lain. Cocok untuk organisasi dengan IP space sendiri (lihat juga **BYOIP**).

## Spectrum

Untuk aplikasi TCP/UDP (SSH, RDP, gaming, MQTT, custom protocol, email SMTP/IMAP, dsb.). Spectrum
memberi keamanan (DDoS, TLS) & performa Cloudflare tanpa HTTP. Bisa di-deploy dengan **BYOIP** dan
**Keyless SSL** untuk kompliance.

## Cloudflare WAN (Cloudflare One Appliance)

Menggantikan WAN tradisional: hubungkan branch site ke Cloudflare One via appliance hardware/virtual
terkelola. Trafi dari branch langsung ke jaringan Cloudflare → SASE/Zero Trust.

## Cloudflare Mesh

Mesh networking terenkripsi **post-quantum** antar service & device. Sebagai konektor di
Cloudflare One, mesh memungkinkan Worker/VPC menjangkau destination private via jalur aman.

## Multi-Cloud Networking

Otomatisasi discovery resource & sederhanakan manajemen infrastruktur public cloud (AWS/GCP/Azure)
dari Cloudflare.

## Sumber

- Magic Transit: https://developers.cloudflare.com/magic-transit/
- Spectrum: https://developers.cloudflare.com/spectrum/
- Cloudflare WAN: https://developers.cloudflare.com/cloudflare-wan/
- Cloudflare WAN Appliance: https://developers.cloudflare.com/cloudflare-wan/configuration/appliance/
- Cloudflare Mesh: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/
- Multi-Cloud Networking: https://developers.cloudflare.com/multi-cloud-networking/
- BYOIP: https://developers.cloudflare.com/byoip/
- Keyless SSL: https://developers.cloudflare.com/ssl/keyless-ssl/
