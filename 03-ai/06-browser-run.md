# 06 — Browser Run (Browser Rendering)

> Lapisan: **AI (3)** — kontrol & interaksi dengan instance headless browser terprogram.

## Ringkasan kanonik

Browser Run memungkinkan **mengontrol dan berinteraksi dengan instance headless browser secara
terprogram**. Dalam ekosistem Cloudflare, ini adalah primitif untuk **otomasi web** di edge.

## Posisi dalam ekosistem

Browser Run adalah binding yang tersedia dari Agent class (Agents SDK) → agen dapat **menjelajah
web** sebagai kapabilitas tanpa mengelola infrastruktur browser sendiri.

## Use case kanonik

- **Otomasi web** agen: scrape, navigasi, interaksi form.
- **Riset agen**: membuka halaman, membaca konten dinamis (JS-rendered).
- **Verifikasi visual** aplikasi (debug frontend).
- **Ekstraksi data** dari situs yang butuh rendering.

## Catatan disiplin (canonical / sovereign)

Mengikuti prinsip hemat & "browser use" yang sehat (ala Anthropic computer use):

1. **Jalur kode dulu** — sebelum pakai browser, coba jalur murah: `curl`/`fetch`/API.
2. **Browser = last resort** — pakai hanya jika jalur kode gagal (mis. konten JS-rendered,
   anti-bot berat).
3. **JS rendering mahal** — `render_js=true` mengonsumsi kredit jauh lebih besar; pakai benar-benar
   hanya saat perlu.
4. **Loop kecil** — observe → act → verify, screenshot/console capture untuk debug.

## Hubungan dengan produk lain

- **Agents SDK** — Browser Run sebagai binding kapabilitas web browsing.
- **Browser Isolation** (Cloudflare One) — browser terisolasi aman untuk korporat (berbeda use case:
  keamanan user korporat vs otomasi terprogram).
- **Playwright Console Capture** — tool debug frontend di sandbox dev.

## Sumber

- Browser Run overview: https://developers.cloudflare.com/browser-run/
- Browser Rendering (legacy docs): https://developers.cloudflare.com/browser-rendering/
- Agents SDK (Browser Run binding): https://developers.cloudflare.com/agents/
- Browser Isolation (Cloudflare One): https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/
