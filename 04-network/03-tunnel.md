# 03 — Cloudflare Tunnel

> Lapisan: **Network (4)** — hubungkan origin/private network ke Cloudflare tanpa IP publik.

## Ringkasan kanonik

Cloudflare Tunnel menghubungkan **server origin, API, dan service Anda ke Cloudflare tanpa IP
publik yang routable**. Tunnel membuat koneksi outbound dari mesin Anda ke jaringan Cloudflare,
sehingga resource internal dapat diakses via Cloudflare **tanpa membuka port inbound** ke internet.

## Mengapa penting (kanonik)

Model tradisional: origin punya IP publik → rentan serangan, perlu firewall, expose geografis.

Model Tunnel: origin hanya membuat koneksi outbound → tidak ada port inbound terbuka → permukaan
serangan jauh lebih kecil. Cloudflare mem-proxy traffic masuk melalui tunnel.

## Dua varian utama

1. **Cloudflare Tunnel (public exposure)** — ekspos hostname publik ke origin di private network
   (https://developers.cloudflare.com/dns/private-origins/). Cocok untuk: situs/app yang origin-nya
   di rumah/kantor/VPS private.
2. **Cloudflare Tunnel for SASE (Zero Trust)** — hubungkan private network & resource ke Cloudflare
   One (https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/).
   Cocok untuk: akses internal karyawan via Zero Trust.

## cloudflared

Daemon `cloudflared` berjalan di mesin origin, menjaga koneksi tunnel ke Cloudflare. Bisa
install sebagai service (systemd), di container, atau via orchestrator.

## Hubungan dengan ekosistem

- **Workers VPC** — Worker bisa membuka TCP socket ke private destination yang reachable via
  Cloudflare Tunnel (atau Mesh/WAN on-ramp) melalui binding VPC.
- **Cloudflare One (Zero Trust)** — Tunnel adalah konektor primer untuk SASE.
- **Access** — kontrol siapa boleh mencapai resource di balik tunnel.

## Sumber

- Cloudflare Tunnel overview: https://developers.cloudflare.com/tunnel/
- Public to private (proxy hostname ke private origin): https://developers.cloudflare.com/dns/private-origins/
- Tunnel for SASE: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- Workers VPC (connect() via Tunnel): https://developers.cloudflare.com/workers-vpc/
