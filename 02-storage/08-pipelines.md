# 08 — Pipelines

> Lapisan: **Storage (2)** — ingest stream data real-time dan load ke R2.

## Ringkasan kanonik

Pipelines memungkinkan **meng-ingest stream data real-time** dan **me-load-nya ke R2**.

Dengan demikian Pipelines adalah komponen untuk arsitektur **data streaming / ingestion** di
Cloudflare: data mengalir dari sumber (mis. Worker yang memancarkan event) melalui pipeline, lalu
di-persist di R2 untuk analisis/data lake.

## Posisi dalam ekosistem

Pipelines menjembatani compute (Workers yang menghasilkan event) dengan storage (R2 sebagai sink):

```
Worker / sumber event → Pipeline → R2 (data lake)
```

## Hubungan dengan produk lain

- **R2** — sink utama pipeline.
- **R2 Data Catalog / R2 SQL** — query data hasil pipeline (Iceberg tables).
- **Queues** — alternatif untuk message-based dengan delivery guarantee.
- **Workers Analytics Engine** — untuk analytics high-cardinality (berbeda use case).

## Kapan pakai Pipelines?

- Ingest event/log dalam volume besar ke R2 untuk analisis.
- Streaming ETL sederhana ke data lake.
- Buffering & batching data sebelum ditulis ke object storage.

## Sumber

- Pipelines overview: https://developers.cloudflare.com/pipelines/
- R2 Data Catalog: https://developers.cloudflare.com/r2/data-catalog/
- R2 SQL: https://developers.cloudflare.com/r2-sql/
