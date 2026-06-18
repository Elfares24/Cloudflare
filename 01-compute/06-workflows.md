# 06 — Workflows

> Lapisan: **Compute (1)** — aplikasi multi-step durable di Workers.

## Ringkasan kanonik

Workflows memungkinkan membangun aplikasi **multi-step durable** di Cloudflare Workers. Tersedia di
Free & Paid plan.

Anda bisa merangkai banyak step, **otomatis retry task gagal**, dan **persist state selama menit,
jam, bahkan minggu** — tanpa mengelola infrastruktur.

## Yang diberikan Workflows

- **Durable multi-step execution** tanpa timeout.
- **Pause untuk event/approval eksternal.**
- **Retry & error handling otomatis.**
- **Observability & debugging bawaan.**

## Use case kanonik

- Aplikasi AI yang andal (pipeline inferensi multi-step).
- Data pipeline.
- Manajemen lifecycle user (email otomatis, trial expiration).
- **Human-in-the-loop** approval systems.

## Contoh: image processing workflow

```js
export class ImageProcessingWorkflow extends WorkflowEntrypoint {
  async run(event: WorkflowEvent, step: WorkflowStep) {
    const imageData = await step.do('fetch image', async () => {
      const object = await this.env.BUCKET.get(event.payload.imageKey);
      return await object.arrayBuffer();
    });
    const description = await step.do('generate description', async () => {
      const imageArray = Array.from(new Uint8Array(imageData));
      return await this.env.AI.run('@cf/llava-hf/llava-1.5-7b-hf', {
        image: imageArray,
        prompt: 'Describe this image in one sentence',
        max_tokens: 50,
      });
    });
    await step.waitForEvent('await approval', {
      event: 'approved',
      timeout: '24 hours',
    });
    await step.do('publish', async () => {
      await this.env.BUCKET.put(`public/${event.payload.imageKey}`, imageData);
    });
  }
}
```

## Kapabilitas utama

- **Durable step execution** — `step.do()` dengan retry & error handling.
- **Sleep & scheduling** — `step.sleep()` / `step.sleepUntil()` (detik, jam, hari).
- **Wait for external events** — `step.waitForEvent()` untuk webhook/input user/sistem eksternal.
- **Lifecycle management** — trigger, pause, resume, terminate instance via API.

## Dynamic Workflows (untuk agen)

`@cloudflare/dynamic-workflows` memungkinkan **agen menulis workflow sendiri** saat runtime untuk
meng-orchestrate pipeline multi-step yang harus konsisten diulang (mis. code review yang resolve
bug, riset yang hasil stabil). Agent kick-off workflow → bisa tidur → workflow callback via RPC
→ agent bangun dengan hasil.

## Hubungan dengan Durable Objects

Workflows dibangun di atas Durable Objects. Setiap instance workflow pada dasarnya berjalan dengan
persistensi state yang dijamin platform.

## Sumber

- Workflows overview: https://developers.cloudflare.com/workflows/
- Get started: https://developers.cloudflare.com/workflows/get-started/guide/
- Workers API (steps): https://developers.cloudflare.com/workflows/build/workers-api/
- Sleeping & retrying: https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/
- Events & parameters: https://developers.cloudflare.com/workflows/build/events-and-parameters/
- Trigger workflows: https://developers.cloudflare.com/workflows/build/trigger-workflows/
- Examples: https://developers.cloudflare.com/workflows/examples/
- Pricing: https://developers.cloudflare.com/workflows/reference/pricing/
- Limits: https://developers.cloudflare.com/workflows/reference/limits/
- Dynamic Workflows (Dynamic Workers): https://developers.cloudflare.com/dynamic-workers/usage/dynamic-workflows/
