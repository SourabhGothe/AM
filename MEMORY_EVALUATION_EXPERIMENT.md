# Experiment: Individually Evaluating OpenClaw Memory Backends with PinchBench

## Objective

Determine whether **PinchBench** can be used to evaluate each OpenClaw **memory backend
in isolation** — specifically `mem0`, `memory-tencentdb`, and the default file memory
(`memory-core`) — and produce per-backend, directly comparable scores.

**Result: Yes.** PinchBench can individually evaluate each memory system by swapping the
memory **slot** (`plugins.slots.memory`) and isolating the target plugin. The exercise
also revealed that the three backends use fundamentally different *capture models*, which
is the key to interpreting their scores.

---

## Method

### The probe task

We authored a custom multi-session task (`task_mem0_recall`) that targets **cross-session
memory** — the one thing a memory plugin is for:

1. **Session 1 (store):** the agent is given three distinctive facts (favorite language =
   *Rust*, project = *NeonDB*, code phrase = *"purple elephant sunrise"*) and asked to save
   them.
2. **Session 2 (fresh, `new_session: true`):** a clean session with no conversation history
   asks for those facts back, without restating them.

Automated grading scans **only the fresh-session reply** for the three facts (score 0–1).
A pass therefore means the *memory backend* surfaced the facts across a session boundary —
not the prompt and not in-context recall.

### Backend selection and isolation

- Backend under test is placed in the slot: `plugins.slots.memory = "<plugin-id>"`.
- All *other* memory provider plugins are disabled, so the score reflects only the slotted
  backend. `active-memory` (the injection bridge) is left enabled.
- Same model, same task, one run per arm.

Plugin IDs: `openclaw-mem0` (mem0), `memory-tencentdb` (TencentDB), `memory-core` (default).

---

## Results

### Headline matrix

| Backend (slot) | Capture model | "Please remember…" prompt | Explicit "save using your memory tool" |
|----------------|---------------|---------------------------|-----------------------------------------|
| **memory-tencentdb** | Passive auto-capture (background pipeline every turn) | **3/3** ✅ | — |
| **memory-core** (default) | Manual; agent must call a memory tool; local + **synchronous** | 0/3 | **3/3** ✅ |
| **mem0** (platform/cloud) | Triage/skill-driven capture; cloud recall; **async** | 0/3 → stores after config; recall lags | partial (recalls once cloud-indexed) |

### What each arm showed

- **TencentDB — 3/3, transparently.** Its background capture pipeline stored the facts
  automatically; the fresh session recalled all three with no special prompting. This is the
  "it just works" backend.

- **Default `memory-core` — 0/3, then 3/3.** With a plain "please remember" prompt the agent
  simply acknowledged verbally and **invoked no memory tool**, so nothing was stored
  (its SQLite store and `MEMORY.md` were never written). With an explicit "save to your
  long-term memory using your memory tool" prompt, the agent called the store tool, and in
  the fresh session called **`memory_get`**, retrieved the facts, and answered **3/3**.
  memory-core is local and **synchronous**, so it works immediately in a back-to-back task.

- **mem0 — required a fix, then constrained by cloud latency.** Initially mem0 stored
  *nothing* and reported "No stored memories found." Its capture runs on the `agent_end`
  hook, which OpenClaw blocks for third-party plugins unless conversation access is granted.
  After enabling that (a one-time mem0 config detail), mem0 logged `stored 3 memories`.
  However, mem0 was running in **platform (cloud)** mode, which is *eventually consistent*:
  recall in the immediately-following session returned 0. We confirmed mem0 **does** work
  given indexing time — a brand-new agent ~2 minutes later recalled all three facts via
  mem0's recall tool. The benchmark's back-to-back store→recall timing simply outruns the
  cloud index.

---

## Key findings

1. **The slot is the right abstraction.** Switching `plugins.slots.memory` cleanly selects
   which backend owns memory, and the same task + grader applies to every backend — including
   new ones — with no code changes. Scores are directly comparable.

2. **Isolation is mandatory.** Multiple memory plugins can be enabled simultaneously, and a
   non-slotted one (TencentDB, in our case) will capture/recall on its own and silently
   inflate another backend's score. Our first runs all scored 100% for this reason; disabling
   the other memory providers fixed it. **Always isolate to the slot.**

3. **Backends have different capture models — interpret scores accordingly.**
   - *Passive auto-capture* (TencentDB): stores every turn, no prompting needed.
   - *Manual tool* (memory-core): stores only when the agent invokes a memory tool.
   - *Triage/cloud* (mem0): stores via a capture hook, recalls from a cloud index.
   A single task/prompt is **not neutral** across these. Prompt wording swung memory-core
   from 0/3 to 3/3 — so a fair comparison standardizes the prompt (e.g., explicit "save to
   memory") and reports the capture model alongside the score.

4. **Per-backend config gates the result.** mem0 captured nothing until conversation access
   was granted — a configuration issue, not a memory-quality one. A 0 can mean "misconfigured,"
   so always confirm the backend actually stored (check its logs/store) before concluding.

5. **Timing/consistency matters for cloud backends.** mem0 *platform* mode is async, so a
   synchronous store→recall benchmark underrates it. For an apples-to-apples run, use mem0 in
   **open-source/local** mode (synchronous, OpenAI or Ollama for extraction/embeddings), add an
   inter-session delay, or space the sessions out.

---

## Conclusion

**PinchBench can individually evaluate OpenClaw memory backends.** Put the backend in the
memory slot, disable the others, and run a multi-session store→recall task; the automated
score reflects that backend alone.

For a *rigorous* comparison:

- **Isolate** to the slot (disable competing memory plugins).
- **Standardize** the task, prompt wording, and session timing across backends.
- **Normalize consistency**: run cloud backends (mem0 platform) in a synchronous mode or with
  a store→recall delay so latency doesn't masquerade as a memory miss.
- **Interpret** each score against the backend's capture model (passive vs manual vs cloud).
- Use `--runs N` for statistical stability.

Under those conditions, the three backends are cleanly distinguishable: TencentDB recalls
transparently, the default `memory-core` is reliable and synchronous once the agent is told to
save, and mem0 works but is best evaluated in a synchronous/local configuration.

---

## Reproduce

See [`MEMORY_EVALUATION_SETUP.md`](./MEMORY_EVALUATION_SETUP.md) for the full step-by-step setup
and the `evaluate <plugin-id> <output-dir>` recipe used to produce the matrix above.
