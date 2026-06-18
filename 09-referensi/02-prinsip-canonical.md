# 02 — Prinsip Canonical (penyusunan repo ini)

> Lapisan: **Referensi (9)** — prinsip yang menjaga repo ini sebagai acuan kanonik terpercaya.

## 1. Sumber asli diutamakan

Setiap klaim teknis **merujuk URL resmi Cloudflare** (developers.cloudflare.com / blog.cloudflare.com).
Tidak ada opini tanpa rujukan. Pembaca dapat cross-check ke sumber terbaru kapan pun.

## 2. Content layering (berlapis)

Konten disusun dari **gambaran besar turun ke detail**:

```
00 Overview (apa itu ekosistem, taxonomy, jaringan)
   ↓
01-07 Domain produk (compute, storage, ai, network, security, media, dev-tools)
   ↓
08 Patterns (pola arsitektur produksi)
   ↓
09 Referensi (glosarium, prinsip, sumber, changelog)
```

Lapisan 0 memberi konteks; lapisan 1–7 detail per produk; lapisan 8 menyatukan pola lintas produk;
lapisan 9 alat bantu verifikasi.

## 3. Bahasa Indonesia, istilah teknis dipertahankan

Penjelasan dalam **Bahasa Indonesia**; istilah teknis dipertahankan dalam bahasa aslinya (mis.
"Durable Objects", "Fibers", "Bindings") agar: (a) konsisten dengan docs resmi, (b) pencarian
mudah, (c) tidak hilang nuansa teknis.

## 4. Batch-by-batch, sesuai taxonomy resmi

Penyusunan per **batch domain** mengikuti taxonomy directory resmi Cloudflare. Tiap batch =
satu domain (Compute, Storage, AI, dst.). Status batch tercatat di README.

## 5. Credit-aware (hemat riset)

Riset difokuskan ke **halaman overview resmi** + blog kunci agar hemat. Kedalaman ditambah per
kebutuhan. Tidak boros sub-agent/deep-research bila crawler sudah cukup.

## 6. Verifiable

Setiap dokumen diakhiri bagian **Sumber** berisi tautan resmi. Jika pembaca ragu, verifikasi
langsung ke Cloudflare. Repo ini bukan sumber primer — ia **panduan terstruktur berbahasa Indonesia
ke sumber primer**.

## 7. Bukan pengganti docs resmi

Repo ini **menyaring & menerjemahkan**, bukan menggantikan docs resmi. Untuk detail API/limit/pricing
terkini, selalu rujuk docs resmi (yang dicantumkan). Cloudflare update cepat — ada kemungkinan
fitur baru/changelog setelah repo ini ditulis.

## 8. Lisensi & atribusi

Materi dirangkum/diterjemahkan dari dokumentasi & blog resmi Cloudflare untuk tujuan referensi.
Hak cipta asli tetap pada Cloudflare, Inc. Tautan sumber asli dicantumkan di setiap dokumen.

## Catatan penyusunan

- Repo dibangun dari nol karena `cloudflare-canonic.zip` yang di-upload hanya berisi skeleton
  `.git` kosong (ter-truncate saat upload, central directory hilang). Konten dibuat berbasis
  sumber resmi Cloudflare.
- Tanggal referensi: lihat changelog & tanggal update docs resmi. Beberapa fitur (Artifacts
  dashboard, Agents SDK v0.16.1, GLM-5.2 di Workers AI, TCP via VPC, custom spans) adalah
  rilis 2026-06 sesuai changelog resmi.
