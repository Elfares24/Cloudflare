# 03 — Jaringan Global Cloudflare

> Lapisan: **Overview (0)** — mengapa "Region: Earth" menjadi fondasi seluruh ekosistem.

## "Region: Earth"

Cloudflare membanggakan jaringan global yang hadir di **330+ kota** di seluruh dunia. Tagline yang
sering dipakai di dokumentasi resmi adalah **"Region: Earth"** — sebuah pernyataan bahwa compute,
storage, dan layanan Cloudflare berjalan di tepi internet secara terdistribusi, bukan di satu region
cloud tertentu.

Konsekuensi kanonik dari model ini:

- **Tidak ada cold start region kompleks** — Worker isolate V8 mulai cepat di lokasi terdekat pengguna.
- **Latensi rendah secara default** — permintaan dijawab dekat dengan pengguna.
- **Performa & keandalan tinggi** tanpa mengelola multi-region manual.

## Anatomis jaringan

Komponen yang membentuk jaringan Cloudflare (secara kanonik):

1. **Anycast DNS** — DNS otoritatif tercepat (sering peringkat #1 DNSPerf), API-managed, DNSSEC.
2. **CDN / Cache** — caching konten statis default + Cache Rules untuk kontrol penuh, purge instan.
3. **Smart Shield & Argo Smart Routing** — mengelola beban origin & routing jalur tercepat/andal.
4. **Tunnel** — menghubungkan origin/private network ke Cloudflare tanpa IP publik.
5. **Workers VPC / Magic / Spectrum / WAN / Mesh** — konektivitas privat & non-HTTP (TCP/UDP).

## Compute di tepi jaringan

Workers & Durable Objects **otomatis diprovisikan geografis dekat dengan permintaan pertama**,
lalu *shut down* saat idle. Durable Objects bisa berjumlah jutaan di seluruh dunia, masing-masing
dengan nama global-unik dan storage strongly-consistent.

D1 mendukung **Global Read Replication** — menambah read replica lintas region untuk menurunkan
latensi baca & meningkatkan throughput baca.

## Implikasi untuk arsitektur

Karena jaringan terdistribusi, pola arsitektur Cloudflare mendorong:

- **Edge-first**: logika & data sedekat mungkin ke pengguna.
- **Stateful via Durable Objects**: koordinasi multi-klien tanpa server persisten.
- **Storage co-located**: D1/KV/R2/Vectorize diakses via bindings dari compute di tepi.
- **No egress fee** pada R2/Queues — mengubah ekonomi data lake & antrean.

## Sumber

- Cloudflare Network (corporate): https://www.cloudflare.com/network/
- Workers overview: https://developers.cloudflare.com/workers/
- D1 Global Read Replication: https://developers.cloudflare.com/d1/best-practices/read-replication/
- Durable Objects: https://developers.cloudflare.com/durable-objects/
- R2 overview: https://developers.cloudflare.com/r2/
- Queues overview: https://developers.cloudflare.com/queues/
