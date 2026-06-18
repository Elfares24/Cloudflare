# 05 — Cloudflare Fundamentals

> Lapisan: **Developer Tools (7)** — fitur yang melintasi seluruh produk Cloudflare.

## Ringkasan kanonik

**Cloudflare Fundamentals** mencakup fitur dan konsep yang **berlaku lintas produk** — bukan satu
produk spesifik, melainkan dasar yang berlaku di mana pun Anda membangun di Cloudflare.

## Cakupan (secara kanonik)

- **Account** — mengelola akun & kontak Cloudflare.
- **API & API tokens** — token API untuk memanggil API Cloudflare & mengubah setting. Prinsip
  least-privilege: token scoped per-resource per-permission.
- **OAuth** — membuat & integrasi dengan Cloudflare via OAuth (untuk aplikasi yang mengakses akun
  user lain).
- **Zones** — unit domain di Cloudflare.
- **Resource Tagging** — lampirkan metadata key-value ke resource Cloudflare untuk organisasi,
  access control, dan billing attribution.
- **Version Management** — kelola konfigurasi di jaringan global dengan versioning, staging, &
  rollbacks (aman untuk perubahan setting produksi).
- **Notifications** — definisikan notifikasi lintas produk.
- **Billing** — kelola billing, plan, subscription.
- **Tenant** — provision & manage akun/service Cloudflare untuk tim/kustomer (model multi-tenant).
- **Support** — dokumentasi fokus Cloudflare Support.

## Prinsip API token (zero-trust)

- Buat token **scoped seminimal mungkin** per use case (mis. hanya D1 read untuk analytics worker).
- Rotasi token secara berkala.
- Simpan token di **Secrets / Secrets Store**, jangan hardcode.
- Audit pemakaian token.

## Resource Tagging untuk governance

Tag memungkinkan: billing attribution per tim/proyek, access control via policy, organisasi resource
lintas produk. Penting saat skala organisasi bertumbuh.

## Version Management

Saat mengubah konfigurasi global (mis. WAF rules, Cache settings), Version Management memberi:
staging (uji sebelum produksi), versioning (rollback mudah), safety. Mengurangi risiko misconfig
global.

## Sumber

- Fundamentals: https://developers.cloudflare.com/fundamentals/
- Account: https://developers.cloudflare.com/fundamentals/account/
- API: https://developers.cloudflare.com/api/
- OAuth: https://developers.cloudflare.com/fundamentals/oauth/
- Resource Tagging: https://developers.cloudflare.com/resource-tagging/
- Version Management: https://developers.cloudflare.com/version-management/
- Tenant: https://developers.cloudflare.com/tenant/
- Billing: https://developers.cloudflare.com/billing/
- Support: https://developers.cloudflare.com/support/
- Learning Paths: https://developers.cloudflare.com/learning-paths/
- Reference Architecture: https://developers.cloudflare.com/reference-architecture/
