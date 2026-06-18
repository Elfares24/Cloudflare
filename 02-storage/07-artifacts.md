# 07 — Artifacts

> Lapisan: **Storage (2)** — simpan, version, dan berbagi filesystem artifacts.

## Ringkasan kanonik

Artifacts adalah layanan untuk **menyimpan, men-version, dan berbagi filesystem artifacts** lintas
Workers, API, dan **alat kompatibel git**.

Dengan demikian Artifacts berperan sebagai lapisan penyimpanan yang menggabungkan semantik
filesystem + versioning + distribusi, cocok untuk: output agen, hasil build, paket, dataset, atau
aset yang perlu di-track dan dibagikan.

## Fitur (secara kanonik, dari directory resmi)

- **Namespaces, repos, files, forks** — unit organisasi ala repositori.
- **Repo tokens** — token akses per repo untuk kontrol granular.
- **Dashboard management** — kelola namespace/repos/files/forks/repo tokens dari dashboard Cloudflare.
- **Kompatibel git** — bisa dipakai bersama tooling berbasis git.

## Posisi dalam ekosistem

Artifacts melengkapi storage Cloudflare:

- **R2** → object/blob besar.
- **D1** → data relasional/SQL.
- **KV** → key-value read-heavy.
- **Artifacts** → filesystem artifacts yang di-version & dibagikan, kompatibel git.

## Sumber

- Artifacts overview: https://developers.cloudflare.com/artifacts/
- Changelog: dashboard management (2026-06-17) — https://developers.cloudflare.com/changelog/
