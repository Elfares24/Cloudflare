# 03 — Terraform & Pulumi (IaC)

> Lapisan: **Developer Tools (7)** — Infrastructure as Code untuk Cloudflare.

## Ringkasan kanonik

Cloudflare mendukung **Infrastructure as Code (IaC)** via dua provider utama:

- **Terraform** — definisikan & simpan konfigurasi Cloudflare di repositori source code (mis.
  GitHub) sebagai deklaratif HCL.
- **Pulumi** — create, deploy, dan manage resource Cloudflare dalam berbagai bahasa pemrograman
  (TypeScript, Python, Go, dsb.).

## Mengapa IaC untuk Cloudflare?

- **Reproducibility** — infrastruktur dapat di-rebuild dari kode.
- **Version control** — perubahan infra ter-track di git, reviewable.
- **Multi-environment** — dev/staging/prod dari konfigurasi sama dengan variable berbeda.
- **Automation** — CI/CD deploy infra seiring kode.

## Terraform (Cloudflare provider)

Pakai `terraform` + provider `cloudflare/cloudflare`. Definisikan zone, records, workers, D1, R2,
KV, WAF rules, Access policies, dll sebagai `resource`. State disimpan remote (mis. Terraform Cloud
/ S3).

## Pulumi (Cloudflare provider)

Pakai `pulumi` + paket `@pulumi/cloudflare`. Cocok bila tim sudah familiar bahasa pemrograman
umum dan ingin logika infra dalam kode (loop, kondisional, fungsi).

## Posisi vs Wrangler

- **Wrangler** → CLI operasional per-proyek (dev/deploy/tail/migrate). Imperatif & cepat.
- **Terraform/Pulumi** → IaC lintas-akun/lintas-resource, deklaratif, version-controlled.

Banyak tim pakai keduanya berdampingan: Terraform/Pulumi untuk setup awal & drift management,
Wrangler untuk deploy kode aplikasi harian.

## Sumber

- Terraform: https://developers.cloudflare.com/terraform/
- Pulumi: https://developers.cloudflare.com/pulumi/
- (Lihat provider docs & contoh di sidebar masing-masing)
