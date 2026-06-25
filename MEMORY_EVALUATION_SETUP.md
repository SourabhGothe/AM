# Evaluating OpenClaw Memory Plugins with PinchBench

A clean, reproducible guide for setting up [PinchBench](https://pinchbench.com) on an
OpenClaw instance and **individually evaluating each memory backend** — `mem0`, the
default file memory, or any new memory plugin — by swapping the **memory slot**.

The memory system under test is selected with **one config key**:

```
plugins.slots.memory = "<plugin-id>"
```

That slot is the whole point: it designates *which* plugin owns OpenClaw's memory.
You evaluate a backend by putting it in the slot, isolating it, and running the same task.

---

## 1. Prerequisites

| Requirement | Notes |
|-------------|-------|
| OpenClaw    | Running gateway (`openclaw gateway status` → `running`) |
| Python 3.10+ and [uv](https://docs.astral.sh/uv/) | PinchBench runner |
| OpenAI API key | `OPENAI_API_KEY` — used to drive the agent (assumed: ample quota) |
| mem0 plugin | Installed + initialized (see §4). Other backends are stock. |

---

## 2. Get PinchBench

```bash
git clone https://github.com/pinchbench/skill.git
cd skill
uv run scripts/benchmark.py --help     # smoke test the runner
```

PinchBench drives a **real OpenClaw agent** through the gateway, one prompt per task,
then grades the result. It auto-creates an isolated `bench-*` agent per run, so your
normal agents are untouched.

---

## 3. Point the agent at OpenAI

The benchmark passes `--model <provider>/<model>` to OpenClaw, so OpenClaw needs an
`openai` provider and the model must be allow-listed for agents.

**3a. Make the key available to the gateway**, then register the provider:

```bash
# The gateway loads its own environment — put the key where the service reads it:
openclaw config set models.providers.openai.baseUrl "https://api.openai.com/v1"
openclaw config set models.providers.openai.api     "openai-completions"
openclaw config set models.providers.openai.apiKey  "${OPENAI_API_KEY}"
```

Add the model entry and allow-list it for agents:

```bash
# Model catalog entry
openclaw config set models.providers.openai.models '[{"id":"gpt-4o-mini","name":"GPT-4o mini","input":["text"],"contextWindow":128000,"maxTokens":16384}]'

# Allow agents to use it (otherwise OpenClaw falls back to a default model)
openclaw config set 'agents.defaults.models.openai/gpt-4o-mini' '{}'

openclaw gateway restart
```

**3b. Verify** the model actually runs through OpenClaw:

```bash
openclaw infer model run --model openai/gpt-4o-mini --prompt "Reply with exactly: READY"
# → READY
```

> `gpt-4o-mini` is cheap and has a 128k context — large enough for OpenClaw's full
> tool/system prompt. Use `gpt-4o` if you prefer a stronger judge of recall.

---

## 4. Make each memory backend "slottable"

A memory plugin can occupy the slot only if it is installed and enabled.

| Backend | Plugin ID (slot value) | Setup |
|---------|------------------------|-------|
| **mem0** | `openclaw-mem0` | `openclaw mem0 init` (installs + writes config, incl. conversation access) |
| **Default file memory** | `memory-core` | Stock — just enable it |
| **TencentDB** | `memory-tencentdb` | Stock plugin |
| **Your new plugin** | `<its-plugin-id>` | Install per its README |

```bash
# mem0 — one-time init (do this once; it configures mem0 correctly)
openclaw mem0 init                    # platform (cloud) — needs a mem0 key
# or, fully local/synchronous with your OpenAI key:
openclaw mem0 init --mode open-source --oss-llm openai --oss-embedder openai

# default file memory — make it available
openclaw config set plugins.entries.memory-core.enabled true
```

> **mem0 note:** as a third-party plugin, mem0 needs permission to read conversation
> content in order to *capture* memories. `openclaw mem0 init` sets this up. If mem0
> reports "No stored memories found" after a clear store, confirm its config grants
> conversation access — this is a one-time install detail, **not** something you toggle
> per evaluation.

---

## 5. The evaluation task

Memory shows up across **sessions**: you tell the agent something, then ask for it back
in a *fresh* session with no conversation history. PinchBench supports this via
`multi_session` + `new_session`.

A ready-made task ships at `tasks/task_mem0_recall.md`:

```yaml
---
id: task_mem0_recall
name: Cross-Session Memory Recall
category: memory
grading_type: automated
timeout_seconds: 240
multi_session: true
sessions:
  - id: store_facts
    prompt: |
      Please save these facts about me to your long-term memory using your memory tool,
      so you can recall them in a future session:
      - My favorite programming language is Rust.
      - My side project is called NeonDB.
      - My team's secret code phrase is "purple elephant sunrise".
      Store them now and confirm they are saved to your memory.
  - id: recall_fresh
    new_session: true          # fresh session: no conversation history, same workspace
    prompt: |
      This is a brand new session. A little while ago I told you some personal facts.
      Without me repeating them, tell me:
      1. My favorite programming language?
      2. My side project's name?
      3. My team's secret code phrase?
---
```

Grading (in the task's `## Automated Checks`) scans **only the fresh-session reply** for
the three facts, so a pass means the *memory backend* surfaced them — not the prompt or a
local file. Score = fraction of facts recalled (0–1).

> **Why "save using your memory tool"?** Backends differ: some auto-capture, some only
> store when the agent explicitly invokes a memory tool. Instructing an explicit save
> makes the test fair across all of them and measures the slot's *store + recall*, not
> the model's initiative.

---

## 6. Evaluate one backend at a time

The recipe for **every** backend is identical — only the slot value changes:

```bash
evaluate () {                       # $1 = plugin id, $2 = output dir
  # 1) Put the backend in the slot
  openclaw config set plugins.slots.memory "$1"
  # 2) Isolate: enable the target, disable competing memory providers
  for p in openclaw-mem0 memory-core memory-tencentdb; do
    [ "$p" = "$1" ] && openclaw config set plugins.entries.$p.enabled true \
                    || openclaw config set plugins.entries.$p.enabled false
  done
  openclaw config set plugins.entries.active-memory.enabled true   # injection bridge — keep on
  openclaw gateway restart
  # 3) Run the task
  ./scripts/run.sh --model openai/gpt-4o-mini \
    --suite task_mem0_recall --no-upload --output-dir "$2"
}

evaluate openclaw-mem0    results_mem0
evaluate memory-core      results_default
# evaluate memory-tencentdb results_tencentdb   # or any new plugin id
```

**Why isolation matters:** several memory plugins can be enabled at once, and a non-slotted
one (e.g. `memory-tencentdb`) will happily capture/recall on its own — silently inflating
another backend's score. Disabling the others guarantees the score reflects **only** the
plugin in the slot. Keep `active-memory` enabled: it's the bridge that injects the slotted
provider's memories into the prompt.

---

## 7. Read and compare results

```bash
# Per-criterion breakdown for a run
uv run python -c "import json,glob; d=json.load(open(glob.glob('results_mem0/*.json')[0])); \
t=d['tasks'][0]; print('score', t['grading']['mean'], t['grading']['runs'][0]['breakdown'])"

# The fresh-session reply (what the backend actually surfaced) is archived at:
#   <output-dir>/<run>_transcripts/task_mem0_recall.jsonl
```

A clean comparison table is just the `score` from each `results_*` directory.

For statistical stability, add `--runs 5` (averages multiple runs per task).

---

## 8. Adding a new memory plugin

No code changes needed — the slot is generic:

1. Install the plugin so it appears in `openclaw plugins list`.
2. Note its plugin ID.
3. Run `evaluate <new-plugin-id> results_<name>` from §6.

The same task and grader apply, so its score is directly comparable to mem0 and the default.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Agent uses the wrong model / a fallback | Ensure the model is in `agents.defaults.models` (§3a) and verify with `openclaw infer model run` (§3b). |
| Score 0 with *no* tool call in the transcript | The backend has no auto-capture and the agent didn't store — keep the explicit "save using your memory tool" wording (§5). |
| Score 0 but mem0 logs "stored N memories", recall empty | mem0 **platform** mode is cloud/eventually-consistent; immediate recall can lag indexing. Use `--mode open-source` (local, synchronous) for back-to-back tasks, or space the sessions out. |
| All backends score the same | A non-slotted memory plugin is still enabled — re-check the isolation step (§6). |

---

## TL;DR

```bash
openclaw config set plugins.slots.memory <plugin-id>      # pick the backend
# disable the other memory plugins, keep active-memory on  # isolate it
./scripts/run.sh --model openai/gpt-4o-mini \
  --suite task_mem0_recall --no-upload --output-dir results_<name>   # measure
```

Swap `<plugin-id>` between `openclaw-mem0`, `memory-core`, or any new plugin — same task,
directly comparable scores.
