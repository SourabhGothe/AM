# Benchmarking a Memory Plugin on OpenClaw with PinchBench

**Q: If we want to benchmark a memory system (plugin) using PinchBench (we'll add our own
test cases) on OpenClaw, what are the steps involved?**

## In short
- Put the memory plugin in OpenClaw's **memory slot**, isolate it, run your memory test
  cases through PinchBench, and read the automated scores. Swap the slot to compare backends.

## 1. Prerequisites
- A running OpenClaw gateway (`openclaw gateway status` → running).
- Python 3.10+ and [uv](https://docs.astral.sh/uv/).
- An LLM API key to drive the agent (e.g. `OPENAI_API_KEY`) with enough context/quota for
  OpenClaw's full tool+system prompt.
- The memory plugin installed and visible in `openclaw plugins list`.

## 2. Get PinchBench
- `git clone https://github.com/pinchbench/skill.git && cd skill`
- It drives a real OpenClaw agent and auto-creates an isolated `bench-*` agent per run.

## 3. Configure the model
- Register the provider in OpenClaw (`models.providers.<provider>` with `baseUrl`, `api`,
  `apiKey`) and add the model to its catalog.
- **Allow-list the model** for agents: `agents.defaults.models."<provider>/<model>" = {}`
  (otherwise OpenClaw silently falls back to a default model).
- `openclaw gateway restart`, then verify: `openclaw infer model run --model <provider>/<model> --prompt "Reply READY"`.

## 4. Make the memory plugin slottable
- Install/initialize the plugin per its README; note its **plugin ID** (the slot value).
- Ensure it's enabled and, if it's a third-party plugin, that it has the conversation access
  it needs to capture (typically set during the plugin's `init`).

## 5. Author your test cases
- Create `tasks/task_<name>.md` files. For memory, model them as **multi-session**:
  - `multi_session: true` with `sessions:` — a **store** session, then a `new_session: true`
    **fresh-recall** session (no conversation history, same workspace).
  - This forces recall to come from the *plugin*, not from in-context history.
- Add **automated grading** (`grading_type: automated`) — a Python `grade(transcript,
  workspace_path)` that scans **only the fresh-session reply** for the expected facts and
  returns `{criterion: 0..1}`.
- Phrase the store prompt explicitly (e.g. "save this to your long-term memory") so backends
  that only capture on demand are tested fairly.
- **Register each task** in `tasks/manifest.yaml` under a category (e.g. `memory:`) — only
  manifest-listed tasks are loaded. Validate with `python scripts/lint_manifest.py`.

## 6. Select + isolate the memory backend
- Put your plugin in the slot: `openclaw config set plugins.slots.memory "<plugin-id>"`.
- **Isolate it** — disable all *other* memory provider plugins (e.g. `openclaw-mem0`,
  `memory-core`, `memory-tencentdb`) so they can't capture/recall and inflate the score.
- Keep `active-memory` enabled (the bridge that injects slotted memories into the prompt).
- `openclaw gateway restart`.

## 7. Run the benchmark
- `./scripts/run.sh --model <provider>/<model> --suite <task_id>[,<task_id2>] --no-upload --output-dir results_<backend>`
- Use `--suite memory` to run a whole category, or `--runs N` to average multiple runs.

## 8. Read and compare results
- Score JSON: `results_<backend>/*.json` → `tasks[].grading.mean` (+ per-criterion breakdown).
- Full agent conversation (what the plugin actually surfaced): `results_<backend>/*_transcripts/<task_id>.jsonl`.
- To compare backends, repeat steps 6–7 with a different slot value and diff the scores.

## Pitfalls to avoid
- **Not isolating** → a non-slotted memory plugin captures/recalls too, and every backend
  looks identical. Disable the others.
- **Score 0 with no memory tool call** → the plugin has no auto-capture and the agent didn't
  store; make the "save to memory" instruction explicit.
- **Cloud/async plugins** (e.g. mem0 platform mode) may not index in time for an immediate
  recall → use a local/synchronous mode or space the sessions out.
- **Wrong model used** → confirm the model is in `agents.defaults.models` and verified via
  `openclaw infer model run`.

> Full walkthrough: [`MEMORY_EVALUATION_SETUP.md`](./MEMORY_EVALUATION_SETUP.md) ·
> Findings: [`MEMORY_EVALUATION_EXPERIMENT.md`](./MEMORY_EVALUATION_EXPERIMENT.md)
