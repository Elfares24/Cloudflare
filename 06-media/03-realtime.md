# 03 — Realtime (SFU / TURN / RealtimeKit)

> Lapisan: **Media (6)** — infrastruktur real-time audio, video, dan data berlatensi rendah.

## Ringkasan kanonik

Cloudflare **Realtime** adalah suite infrastruktur untuk aplikasi real-time (video call, audio
chat, streaming interaktif, kolaborasi). Mencakup tiga komponen:

- **RealtimeKit** — SDK & API untuk membangun aplikasi real-time dengan **latensi terendah** di
  skala apa pun.
- **Realtime SFU** — infrastruktur **Selective Forwarding Unit** serverless untuk video, audio, dan
  data aplikasi real-time.
- **TURN Service** — **relay point** untuk traffic antara klien WebRTC, memastikan konektivitas
  bahkan saat NAT/firewall memblokir koneksi peer-to-peer langsung.

## Konsep WebRTC kanonik

Aplikasi real-time biasanya memakai **WebRTC**. Arsitekturnya:

1. **Signaling** — pertukaran SDP/ICE (di luar WebRTC, via WebSocket/HTTP).
2. **STUN** — bantu klien temukan IP publik mereka.
3. **TURN** — relay bila P2P gagal (NAT ketat, firewall korporat). Di sinilah Cloudflare TURN
   Service masuk.
4. **SFU** — alih-alih mesh P2P (berat di klien), semua klien kirim ke SFU sekali, SFU forward ke
   penerima. Lebih scalable. Di sinilah Cloudflare Realtime SFU masuk.

## RealtimeKit

RealtimeKit memberi **SDK & API tingkat tinggi** agar Anda tidak menulis WebRTC mentah. Cocok
untuk: video conferencing app, live event interaktif, audio space, remote collab tool.

## Posisi dalam ekosistem

- **Durable Objects** — signaling & state sesi real-time (mis. room state, participant list) cocok
  di Durable Object per room.
- **Workers** — autentikasi, room creation, token generation.
- **MoQ** — alternatif protokol live media berbasis QUIC.

## Sumber

- Realtime overview: https://developers.cloudflare.com/realtime/
- RealtimeKit: https://developers.cloudflare.com/realtime/realtimekit/
- Realtime SFU: https://developers.cloudflare.com/realtime/sfu/
- TURN Service: https://developers.cloudflare.com/realtime/turn/
- MoQ: https://developers.cloudflare.com/moq/
