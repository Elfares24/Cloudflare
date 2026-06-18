# 05 — Workers VPC

> Lapisan: **Network (4)** — Virtual Private Cloud untuk Worker, cross-cloud private connectivity.

## Ringkasan kanonik

Workers VPC menghubungkan **Virtual Private Cloud milik Cloudflare Worker** ke cloud private Anda,
memungkinkan membangun aplikasi **cross-cloud**. Worker dapat menjangkau destination private
yang tidak terekspos ke internet publik.

## connect() Socket API over VPC Networks (baru)

VPC Network bindings kini mendukung **`connect()` Socket API** untuk koneksi **TCP mentah**,
selain traffic HTTP via `fetch()`. Worker bisa membuka **TCP socket** ke private destination yang
reachable melalui:

- **Cloudflare Tunnel** terikat,
- **Cloudflare Mesh**, atau
- **Cloudflare WAN** on-ramp.

Dengan demikian Worker tidak terbatas HTTP — bisa bicara protokol TCP apa pun ke resource private.

## Use case kanonik

- Worker mengakses database/API **private** di cloud lain (AWS VPC, GCP, on-prem) tanpa expose
  publik.
- Worker membuka koneksi TCP ke service internal (mis. Redis, legacy TCP service) via tunnel/mesh.
- Arsitektur hybrid: edge Cloudflare + private backend di cloud korporat.

## Posisi vs Hyperdrive

- **Hyperdrive** → akselerasi kueri ke **database eksternal** (HTTP/protocol kompatibel) via caching
  edge.
- **Workers VPC** → konektivitas **jaringan private** level TCP/HTTP umum ke infrastruktur mana pun.

## Sumber

- Workers VPC overview: https://developers.cloudflare.com/workers-vpc/
- TCP via connect() changelog: https://developers.cloudflare.com/changelog/
- Cloudflare Tunnel: https://developers.cloudflare.com/tunnel/
- Cloudflare Mesh: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-mesh/
- Cloudflare WAN: https://developers.cloudflare.com/cloudflare-wan/
