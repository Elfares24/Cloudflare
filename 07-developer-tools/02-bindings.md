# 02 — Bindings

> Lapisan: **Developer Tools (7)** — cara Worker/Pages terhubung ke kapabilitas tanpa kredensial.

## Ringkasan kanonik

**Bindings** adalah inti integrasi ekosistem Cloudflare. Binding menghubungkan Worker/Pages ke
**kapabilitas** (storage, compute, AI, queue, dll) **tanpa mengelola kredensial / connection string**
di kode. Binding dideklarasikan di `wrangler.jsonc`, lalu tersedia di `env.BINDING`.

## Mengapa binding penting (kanonik)

1. **Keamanan** — kredensial tidak masuk kode. Agen yang men-generate kode tidak bisa membocorkan
   API key karena yang ada hanya binding.
2. **Performa** — koneksi native ke service, bukan HTTP overhead.
3. **DX** — deklarasi config, buang boilerplate connection.
4. **Portabilitas env** — binding sama di dev & prod; nilai berbeda per environment.

## Jenis binding (kanonik)

- **D1** (`env.DB`) — database SQL.
- **KV** (`env.KV`) — key-value.
- **R2** (`env.R2`) — object storage.
- **Queues** (`env.QUEUE` + consumer handler) — message queue.
- **Vectorize** (`env.VECTORIZE`) — vector database.
- **Durable Objects** (`env.MY_DO`) — stateful compute+storage.
- **Workers AI** (`env.AI`) — inferensi model.
- **Hyperdrive** (`env.HYPERDRIVE`) — akselerasi DB eksternal.
- **Containers** (`env.MY_CONTAINER`) — container serverless.
- **Services / Service Bindings** — Worker-ke-Worker via binding.
- **AI Gateway** (`env.AI_GATEWAY`) — gateway AI.
- **Browser Run** — otomasi browser.
- **Email Service** — inbox workflow.
- **Vars** (`env.KEY`) — env variable non-rahasia.
- **Secrets** (`env.SECRET`) — nilai rahasia (via `wrangler secret put`).
- **JSON secrets / Secrets Store** — secret terstruktur/reusable lintas akun.

## Contoh deklarasi & pemakaian

`wrangler.jsonc`:
```jsonc
{
  "d1_databases": [{ "binding": "DB", "database_name": "mydb", "database_id": "..." }],
  "kv_namespaces": [{ "binding": "KV", "id": "..." }],
  "r2_buckets": [{ "binding": "R2", "bucket_name": "mybucket" }],
  "ai": { "binding": "AI" }
}
```

`src/index.ts`:
```ts
export default {
  async fetch(req, env, ctx) {
    await env.KV.put('k', 'v');
    const rows = await env.DB.prepare('SELECT 1').all();
    const ai = await env.AI.run('@cf/meta/llama-3-8b-instruct', { prompt: 'hi' });
    return Response.json({ rows, ai });
  },
} satisfies ExportedHandler<Env>;
```

## Service Bindings (Worker-ke-Worker)

Service binding memungkinkan Worker A memanggil Worker B via `env.SERVICE.fetch()` — internal,
latensi rendah, tanpa HTTP ke internet.

## Bindings & keamanan agen (zero-trust)

Prinsip zero-trust: berikan agen hanya binding yang benar-benar dibutuhkan (least-privilege). Code
Mode / Dynamic Workers hanya menerima binding yang Anda sediakan → capability-scoped, kredensial
tidak bocor ke kode hasil-generate.

## Sumber

- Bindings (Workers runtime-apis): https://developers.cloudflare.com/workers/runtime-apis/bindings/
- D1 binding: https://developers.cloudflare.com/d1/worker-api/
- KV binding: https://developers.cloudflare.com/kv/api/read-key-value-pairs/
- Service bindings: https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/
- Secrets: https://developers.cloudflare.com/workers/configuration/secrets/
- Secrets Store: https://developers.cloudflare.com/secrets-store/
