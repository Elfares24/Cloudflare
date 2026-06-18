# 02 — Cloudflare One (Zero Trust)

> Lapisan: **Security (5)** — gantikan perimeter legacy dengan jaringan Cloudflare (SASE/ZTNA).

## Ringkasan kanonik

**Cloudflare One** menggantikan perimeter keamanan legacy dengan jaringan Cloudflare untuk
melindungi organisasi Anda. Ini adalah produk **SASE / Zero Trust** Cloudflare yang menyatukan
akses, gateway, isolasi, & proteksi data.

## Komponen Cloudflare One

- **Access (ZTNA)** — tentukan **siapa boleh mencapai aplikasi** menggunakan policies. Menggantikan
  VPN tradisional: akses per-app, per-user, dengan autentikasi + device posture.
- **Gateway** — atur policies untuk inspeksi traffic **DNS, Network, HTTP, dan Egress**. Termasuk
  filtering DNS, HTTP proxy, network firewall.
- **Browser Isolation** — eksekusi konten halaman web aktif di **browser terisolasi aman** (Remote
  Browser Isolation). Klien melihat stream, bukan DOM asli → proteksi endpoint dari malware web.
- **Data Loss Prevention (DLP)** — scan traffic web & aplikasi SaaS untuk data sensitif.
- **Email security** — proteksi email/web/jaringan dari phishing & malware.
- **Digital Experience Monitoring (DEX)** — monitor kesehatan device, network, aplikasi lintas
  organisasi Zero Trust.
- **CASB** — scan aplikasi SaaS & cloud untuk masalah keamanan data.
- **Cloudflare One Client (WARP)** — hubungkan device korporat ke organisasi Zero Trust.
- **Cloudflare One Appliance** — hubungkan branch site via appliance hardware/virtual terkelola.
- **Cloudflare Tunnel for SASE** — konektor primer: hubungkan private network/resource ke Cloudflare One.
- **Cloudflare Mesh** — mesh networking terenkripsi post-quantum antar service/device.

## Filosofi Zero Trust

"Trust nothing, verify everything." Tidak ada perimeter tepercaya implicit — setiap akses
diverifikasi (identitas + device + konteks) sebelum diizinkan.

## Hubungan dengan ekosistem

- **Tunnel** → konektor untuk resource private.
- **WARP Client** → agent device.
- **WAF / Bot / DDoS** → proteksi aplikasi yang terekspos publik (berbeda lapisan dari ZTNA).
- **Gateway + DLP + CASB** → lapisan SaaS/cloud security.

## Sumber

- Cloudflare One overview: https://developers.cloudflare.com/cloudflare-one/
- Access policies: https://developers.cloudflare.com/cloudflare-one/access-controls/policies/
- Gateway (traffic policies): https://developers.cloudflare.com/cloudflare-one/traffic-policies/
- Browser Isolation: https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/
- Data Loss Prevention: https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/
- Email security: https://developers.cloudflare.com/cloudflare-one/email-security/
- DEX: https://developers.cloudflare.com/cloudflare-one/insights/dex/
- CASB: https://developers.cloudflare.com/cloudflare-one/integrations/cloud-and-saas/
- Cloudflare One Client: https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/
- Cloudflare WAN: https://developers.cloudflare.com/cloudflare-wan/
- Tunnel for SASE: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
