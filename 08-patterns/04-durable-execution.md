# 04 — Durable Execution untuk Agent

> Lapisan: **Patterns (8)** — pola eksekusi tahan gangguan untuk agen produksi.

## Masalah kanonik

Satu turn agen **bukan satu request tunggal**. Model stream token, panggil tool, tunggu hasil,
mungkin minta approval manusia, atau delegasi subagent. Sekuens itu bisa makan detik atau menit,
dan kapan pun proses bisa diinterupsi/crash.

Saat itu, semua state agen di memori hilang: koneksi streaming, tool call pending, posisi agen
dalam turn. Konversation history tersimpan di disk, tapi pengguna lihat spinner yang tidak
pernah resolve → **UX rusak**.

## Solusi Cloudflare: Fibers (Agents SDK)

**Fibers** menyediakan **native checkpointing** langsung di dalam Durable Object yang mendasari
agen. Dua primitif kunci:

### `runFiber(name, fn)`
Rekam progres ke SQLite storage Durable Object **sebelum** turn mulai, lalu **checkpoint dengan
`ctx.stash()`** saat turn berjalan.

### `onFiberRecovered(ctx)`
Saat instance agen baru boot setelah interupsi, hook ini mengembalikan **checkpoint terakhir**.
Agen tahu turn terputus, sampai di mana, dan bisa putuskan cara lanjut.

## Pola kode kanonik

```ts
import { Agent } from "agents";
import type { FiberRecoveryContext } from "agents";

class MyAgent extends Agent {
  async doWork() {
    await this.runFiber("my-task", async (ctx) => {
      const step1 = await expensiveOperation();
      ctx.stash({ step1 });                              // checkpoint

      const step2 = await anotherExpensiveOperation(step1);
      this.setState({ ...this.state, result: step2 });
    });
  }

  async onFiberRecovered(ctx: FiberRecoveryContext) {
    if (ctx.name !== "my-task") return;
    const { step1 } = (ctx.snapshot ?? {}) as { step1?: unknown };
    if (step1) {
      // lanjut dari checkpoint, tidak ulang dari awal
      const step2 = await anotherExpensiveOperation(step1);
      this.setState({ ...this.state, result: step2 });
    }
  }
}
```

## Strategi recovery (pilihan harness)

`onFiberRecovered()` memberi harness keputusan **cara resume** turn:

- **Rekonstruksi penuh** (mis. Project Think) — perbaiki state turn yang rusak.
- **Replay parsial** — ulang bagian tertentu saja yang aman diulang.
- **Abort & minta user** — bila tidak aman lanjut.

## Pola pendukung: Code Mode & Shell

Durable execution + eksekusi kode aman + filesystem durable = kombinasi kanonik agen coding:

- **`@cloudflare/codemode`** — fresh Dynamic Worker per snippet kode hasil LLM (binding terbatas,
  < 10ms start, ~$0.002/load). Agen tulis fungsi → jalan terisolasi → buang.
- **`@cloudflare/shell`** — virtual filesystem durable di Durable Object (SQLite-backed):
  read/write/edit/search/grep/diff sebagai tool. Hindari overhead container untuk operasi teks.

## Pola pendukung: Dynamic Workflows

Bila agen butuh orchestrate pipeline multi-step yang konsisten diulang:

- `runWorkflow()` hubungkan agen ke engine Workflows.
- Agen men-generate workflow → kickoff → bisa tidur.
- Workflow callback via RPC (progres / approval).
- Saat selesai → agen bangun dengan hasil.

## Bila butuh OS penuh

Untuk `npm install`, `git`, compiler, atau beban berat → **Containers**. `@cloudflare/workspace`
(terus dibangun) menjaga virtual filesystem Durable Object sinkron dengan filesystem container —
transisi mulus dari Worker ringan ke Linux environment hanya saat perlu.

## Sumber

- Blog "Agents Platform + Flue SDK": https://blog.cloudflare.com/agents-platform-flue-sdk/
- Durable execution (Fibers): https://developers.cloudflare.com/agents/runtime/execution/durable-execution/
- Code Mode (blog): https://blog.cloudflare.com/code-mode
- `@cloudflare/codemode`: https://www.npmjs.com/package/@cloudflare/codemode
- `@cloudflare/shell`: https://github.com/cloudflare/agents/tree/main/packages/shell
- Dynamic Workflows: https://developers.cloudflare.com/dynamic-workers/usage/dynamic-workflows/
- Workflows: https://developers.cloudflare.com/workflows/
- Containers: https://developers.cloudflare.com/containers/
