# 02 — Agents SDK

> Lapisan: **AI (3)** — SDK untuk membangun agen AI stateful di Cloudflare.

## Ringkasan kanonik

Cloudflare Agents SDK adalah lapisan **runtime/platform** untuk membangun agen AI yang survive di
produksi. Berdasarkan pelajaran dari *hardening* **Project Think** (agent harness first-party
Cloudflare), Agents SDK menyediakan primitif yang dibutuhkan setiap harness/framework agen:

- **Durable execution**
- **Dynamic code execution**
- **Durable filesystem**
- **Dynamic workflows**

Tersedia untuk harness/framework apa pun yang membangun di atasnya (mis. **Flue** adalah framework
pertama yang membangun di atas Agents SDK).

## Tiga lapisan stack agentic

Sumber blog resmi merumuskan stack tiga lapis untuk AI produksi:

1. **Framework (Flue)** — struktur proyek, konvensi, integrasi, CLI, DX.
2. **Harness (Pi, Project Think)** — loop agen: panggil tool, baca hasil, kelola konteks, lanjut
   sampai tugas selesai.
3. **Runtime/Platform (Agents SDK)** — compute, state, storage primitives.

Agents SDK adalah **lapisan bawah** yang membuat primitif seperti durable execution tersedia untuk
harness & framework apa pun.

## Primitif inti

### 1. Durable Execution — Fibers

Satu turn agen bukan satu request tunggal. Model stream token, panggil tool, tunggu hasil, minta
approval manusia, delegasi subagent — bisa makan menit, dan kapan pun proses bisa terputus/crash.
Saat itu, semua state di memori hilang.

**Fibers** menyelesaikan ini: native checkpointing di dalam Durable Object underlying agen.

- `runFiber()` — catat progres ke SQLite storage Durable Object sebelum turn mulai, checkpoint
  dengan `stash()` saat turn berjalan.
- `onFiberRecovered()` — saat instance agen baru boot setelah interrupt, kembalikan checkpoint
  terakhir → agen tahu turn terputus, sampai di mana, dan bisa putuskan cara lanjut.

```ts
class MyAgent extends Agent {
  async doWork() {
    await this.runFiber("my-task", async (ctx) => {
      const step1 = await expensiveOperation();
      ctx.stash({ step1 });
      const step2 = await anotherExpensiveOperation(step1);
      this.setState({ ...this.state, result: step2 });
    });
  }
  async onFiberRecovered(ctx: FiberRecoveryContext) {
    if (ctx.name !== "my-task") return;
    const { step1 } = (ctx.snapshot ?? {}) as { step1?: unknown };
    if (step1) {
      const step2 = await anotherExpensiveOperation(step1);
      this.setState({ ...this.state, result: step2 });
    }
  }
}
```

### 2. Dynamic Code Execution — Code Mode

Pola modern: beri model **satu tool yang mengeksekusi kode**. Model menulis fungsi TypeScript,
harness menjalankannya di sandbox. `@cloudflare/codemode` membungkus **Dynamic Workers** untuk
menjalankan kode hasil LLM di isolate Worker-nya sendiri dengan hanya binding yang Anda sediakan.

Code Mode buat Dynamic Worker segar per snippet, jalan, buang. Isolate mulai < 10ms & ~$0.002/load
— jauh lebih cepat & murah daripada boot container per tool call.

### 3. Durable Filesystem — `@cloudflare/shell`

Agen (terutama coding agent) hidup di filesystem. `@cloudflare/shell` memberi **virtual filesystem
durable** di dalam Durable Object (backed SQLite): read, write, edit, search, grep, diff — sebagai
tool. Hindari overhead container untuk operasi teks.

Untuk butuh OS penuh (`npm install`, `git`, compiler) → **Containers**. Serta `@cloudflare/workspace`
(terus dibangun) untuk sync virtual filesystem Durable Object ↔ container.

### 4. Dynamic Workflows — `runWorkflow()`

`runWorkflow()` menghubungkan agen ke engine **Workflows**. Agen men-generate workflow saat runtime,
kick-off, lalu bisa tidur. Workflow callback via RPC untuk lapor progres / minta approval. Saat
selesai, agen bangun dengan hasil. Lihat `@cloudflare/dynamic-workflows`.

## Akses ekosistem Cloudflare via bindings

Agent class memberi akses ke capability lain **tanpa ekspos kredensial**:

- **AI Gateway** — per-agent spend tracking & limits.
- **Browser Run** — otomasi web.
- **Email Service** — inbox workflows.
- **Agent Memory** — persistent recall.
- **AI Search** — retrieval.
- **Containers** — workload butuh OS penuh.
- **Inference** 14+ model providers.

Bindings = capability tanpa API key masuk ke kode hasil-generate-agen. Ini krusial untuk keamanan
agen modern.

## Flue — framework pertama di atas Agents SDK

Flue (dari tim Astro) bersifat **deklaratif**: Anda tidak menulis skrip apa yang dilakukan agen,
Anda mendeskripsikan **apa yang agen tahu** (model, skills, sandbox, instructions) — agen menyelesaikan
tugas apa pun yang diberikan secara otonom. Di Cloudflare, tiap Flue agent menjadi **Durable Object**.

## Sumber

- Agents docs: https://developers.cloudflare.com/agents/
- Durable execution (Fibers): https://developers.cloudflare.com/agents/runtime/execution/durable-execution/
- Agent Memory API: https://developers.cloudflare.com/agents/api-reference/agent-memory/
- Blog "Agents Platform + Flue SDK": https://blog.cloudflare.com/agents-platform-flue-sdk/
- Project Think: https://blog.cloudflare.com/project-think/
- Code Mode blog: https://blog.cloudflare.com/code-mode
- `@cloudflare/codemode`: https://www.npmjs.com/package/@cloudflare/codemode
- `@cloudflare/shell`: https://github.com/cloudflare/agents/tree/main/packages/shell
- Flue: https://flueframework.com/ , `npm install @flue/runtime`
- Think docs: https://github.com/cloudflare/agents/blob/main/docs/think/index.md
