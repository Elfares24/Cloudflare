# 05 — Agent Memory

> Lapisan: **AI (3)** — memori AI persisten untuk agen & aplikasi.

## Ringkasan kanonik

Agent Memory adalah **memori bertenaga AI yang persisten** untuk agen & aplikasi. Fungsinya:
secara otomatis **mengekstrak, mengklasifikasikan, dan memanggil kembali (recall) pengetahuan**
dari percakapan.

Dengan demikian Agent Memory menjawab kebutuhan klasik agen: **ingat konteks lintas sesi** tanpa
harus meng-ulang seluruh riwayat setiap kali. Memori di-struktur agar dapat di-recall relevan.

## Posisi dalam ekosistem

Agent Memory adalah salah satu binding yang tersedia dari **Agent class** (Agents SDK). Agen
memakainya via binding → mendapat persistent recall **tanpa** mengelola infrastruktur memori
sendiri.

## Hubungan dengan produk lain

- **Agents SDK** — Agent Memory diakses via `this.env` / API reference agent-memory.
- **Vectorize** — recall semantik bisa memakai Vectorize di bawah hood (lihat docs resmi untuk
  detail implementasi mutakhir).
- **Durable Objects** — state sesi agen yang aktif; Agent Memory untuk ingatan jangka panjang.

## Use case kanonik

- Agen yang mengingat preferensi user lintas sesi.
- Aplikasi yang mengingat konteks percakapan sebelumnya.
- Sistem yang mengekstrak fakta dari percakapan & memanggilnya saat relevan.

## Sumber

- Agent Memory overview: https://developers.cloudflare.com/agent-memory/
- Agents API reference (agent-memory): https://developers.cloudflare.com/agents/api-reference/agent-memory/
- Agents SDK: https://developers.cloudflare.com/agents/
