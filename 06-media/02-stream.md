# 02 — Cloudflare Stream

> Lapisan: **Media (6)** — simpan, encode, deliver, dan putar video di situs/app.

## Ringkasan kanonik

Cloudflare Stream memungkinkan **meng-upload, menyimpan, meng-encode, dan meng-deliver video live
dan on-demand** dengan **satu API**, tanpa mengelola infrastruktur video (encoder, CDN, player).

## Kapabilitas kanonik

- **Upload & storage** — simpan video di Stream (atau pull dari R2/URL).
- **Automatic encoding** — multi-bitrate, multi-resolution (adaptive bitrate streaming).
- **Global delivery** — video di-cache di jaringan Cloudflare, latensi rendah.
- **Built-in player** — embed player Stream, atau pakai API player.
- **Live streaming** — stream live via RTMP/SRT, Cloudflare encode & deliver HLS.
- **Signed URLs / tokens** — kontrol akses per viewer.
- **Analytics** — view count, watch time.

## Posisi dalam ekosistem

- **R2** → alternatif storage source video; Stream untuk pipeline video terkelola.
- **Workers** → Worker bisa generate signed URL, kontrol akses, orchestrate upload.
- **MoQ (Media over QUIC)** — protokol live media generasi baru (berbeda dari HLS Stream).

## Kapan pakai Stream vs R2 mentah?

- **Stream** → butuh encoding + adaptive bitrate + player + live → pipeline terkelola penuh.
- **R2** mentah → Anda encode sendiri & deliver via CDN sendiri; kontrol penuh, tanpa biaya Stream
  per menit.

## Sumber

- Stream overview: https://developers.cloudflare.com/stream/
- (Lihat live, upload, player, signed URLs di sidebar docs Stream resmi)
- MoQ: https://developers.cloudflare.com/moq/
