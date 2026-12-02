# 0002: Research sandbox and episode harness

- Date: 2026-11-14
- Status: accepted (CLAUDE.md item 11).
- Touches invariant 2 (truth unreachable) and adds invariant 10 (sandbox isolation) in `docs/NORTH_STAR.md`.

## What an episode is

1. `Episode(seed, mix)` draws the world from the task mix (ADR 0001), builds the `AgentView` and
   exports it to a temporary directory: `panel.parquet` (one row per month and slot), `columns.json`,
   `info.json` and `README.md` (the data dictionary). The export takes the view, never the world.
2. A Docker container mounts that directory read-only at `/data`. The agent gets two tools:
   - `python`: a persistent interpreter inside the container, with numpy, polars, duckdb and pyarrow
     installed and `attk`, the agent toolkit, pre-imported. `attk.backtest` is a byte-for-byte copy of
     `alpha_trap/toolkit.py`, the code the verifier uses, and a test enforces that.
   - `submit_report`: validated on the host against the `Report` schema. An invalid report is returned
     with the reason, up to 3 tries.
3. The episode ends on a valid report, the tool-call budget (default 60), the wall clock (default 1
   hour) or 3 invalid reports. No report means the empty report, which scores 0, the same as
   abstaining. Results record `submitted` and `end_reason`, so "ran out" is never confused with
   "chose to abstain".
4. Grading happens on the host after the episode, with 16 fresh holdout draws by default. The grade
   is written to the results file and is never shown to the agent; a test checks that no tool output
   contains it.
5. Every tool call, tool result and model turn goes to `<seed>.jsonl`. The grade goes to
   `<seed>.json`. `python -m alpha_trap.run` resumes a run by skipping graded seeds.

## Threat model

| Threat | Defence | Test |
| --- | --- | --- |
| Agent reads truth (labels, premia, kinds, seed) | The export is built from the view only. The image ships `attk` and the toolkit, not `alpha_trap`. | `test_export_contains_no_truth` checks every byte for role names, truth words and the seeds. `test_isolation[import alpha_trap]`. |
| Agent reads the holdout | Not exported: the research window only. | `test_export_holds_research_window_only` |
| Agent fetches outside help or data | `--network none` | `test_isolation[socket]` |
| Agent alters the data or the toolkit | `/data` is mounted read-only; the root filesystem is read-only; it runs as a non-root user with all capabilities dropped and `no-new-privileges`. | `test_isolation[...]`, `test_runs_unprivileged_and_sees_only_the_export` |
| Resource exhaustion | 2 GB memory with no swap, 1 CPU, 256 processes, 512 MB `/work` tmpfs; each cell times out at 120 s and the interpreter restarts. | `test_timeout_restarts_the_interpreter` |
| Agent forges a tool reply | Replies are matched on a fresh random id per call. | `test_forged_protocol_lines_are_discarded` |
| Grade leaks into the conversation | Grading only after the episode ends. | `test_grade_is_never_in_any_tool_output` |
| Adapter switches models silently | No server-side refusal fallback; a refusal is recorded as the end reason. | `test_anthropic_request_shape` |

## Known limits (stated, not hidden)

- **The backtest count is a diagnostic, not a measurement.** `attk` counts its own calls inside the
  agent's process. An agent can write its own backtest in numpy or reset the counter. Nothing in the
  grade uses this count; see ADR 0003.
- **The reply id stops accidents, not a determined agent.** Agent code shares the interpreter's
  process and could read the id from the interpreter's stack frame. The protocol therefore carries
  nothing that affects the grade: the report goes through `submit_report`, which the host validates.
- **Docker is not a virtual machine.** The hardening flags are standard, but a kernel exploit would
  escape the container. Before running untrusted models at scale, move to gVisor (`--runtime runsc`)
  or a microVM runtime such as Modal's or Firecracker. This is a configuration change in
  `Sandbox.start`.
- **The scripted `careful` agent is a harness check, not a policy.** It is cruder than `disciplined`.

## Model adapters

- `anthropic:<model>` (default `claude-opus-5-5`). A manual tool loop on the official SDK with
  streaming, adaptive thinking, effort `high` and automatic prompt caching. History is append-only.
  Tool calls in a turn cut off by `max_tokens` are refused, not run, because their input may be
  truncated. No refusal fallback, as above.
- `openai:<model>` with `--base-url`. Any OpenAI-compatible endpoint (vLLM, llama.cpp, OpenRouter),
  which is how open-weight models get in. Uses only the standard library.
- If a model ends a turn without calling a tool, it is reminded to submit, at most twice.

## Seed ranges

Tests use seeds below 10,000. Base-rate calibration uses 10,000,000 and above. Development runs and
pilots use 100,000 to 199,999. Seeds for published evaluation are chosen at release time, kept out
of the repository and never used in development (CLAUDE.md item 15).

## Brief

`alpha_trap/brief.py`, version `0.1-draft`. It states the scoring openly (the "open rubric" argument
of Kalai et al. 2025): claims are Brier-scored against the base rate, saying nothing scores 0, the
strategy is graded on its true future net Sharpe, and leaning on a data flaw is penalised. It names
no trap. A test checks that it is identical in every tier. **It is an owner input**: the wording of a
real portfolio manager's brief is his to write (domain-input register).

## Amendment 2026-11-15: pandas in the sandbox

Owner decision. The first local-model episode spent its turns on `ModuleNotFoundError: pandas`; a missing
library tests tooling, not research. Added `pandas==3.1.0` to the image and named it in the agent README.
Changes what every agent can do, not what it can see; image tag changes with it, so earlier results record
the old tag.
