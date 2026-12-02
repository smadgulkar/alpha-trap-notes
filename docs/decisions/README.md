# Decision records

> **Public copy (2 Dec 2026).** Records 0001-0010 are reproduced as written, with training, gate and
> held-out seed ranges redacted. They refer to internal documents not included here: `CLAUDE.md` (the
> original design brief), `docs/NORTH_STAR.md` (purpose and invariants; the invariants are in
> [../design.md](../design.md#5-invariants)) and the knowledge base. Later records are not yet public.

One file per decision that changes scoring, world generation or what the agent sees. Numbered,
never renumbered. A superseded record stays and points to its replacement.

Each record states: context, decision, evidence (measured numbers), alternatives rejected,
consequences, and which invariant in `docs/NORTH_STAR.md` it touches.

| # | Date | Title | Status |
| --- | --- | --- | --- |
| [0001](0001-task-mix-base-rate.md) | 2026-11-14 | Disclosed base rate comes from a task mix; calibration normalised by a mix constant | Accepted (owner asked for the fix) |
| [0002](0002-research-sandbox.md) | 2026-11-14 | Research sandbox and episode harness | Accepted (item 11) |
| [0003](0003-search-discipline.md) | 2026-11-14 | Search discipline as a diagnostic, not a score component | Accepted (owner, 2026-11-15) |
| [0004](0004-code-strategies.md) | 2026-11-14 | Code strategies, graded point-in-time | Accepted (item 12) |
| [0005](0005-training-experiment.md) | 2026-11-15 | Training experiment: expert iteration on a small model, verdict fixed in advance | Pre-registered (item 22); **paused by the owner** |
| [0006](0006-world-variation.md) | 2026-11-15 | Real-signal count and regime break drawn per world; owner tier weights | Accepted (owner) |
| [0007](0007-trap-fixes-after-pilot.md) | 2026-11-17 | Trap fixes after the pilot: leak not in the manifest, no survivorship hint, fitted oracle | Accepted (owner) |
| [0008](0008-dossier-task.md) | 2026-11-17 | Single-turn dossier task | Accepted (owner) |
| [0009](0009-dossier-grpo-experiment.md) | 2026-11-17 | Dossier-task GRPO experiment: does the verifier reward improve judgement? | Run 1: NOT SUPPORTED (H5 untestable: both arms abstained on strategy); run 2 superseded by 0010 |
| [0010](0010-strategy-required-grpo.md) | 2026-11-20 | Verifier vs realised-Sharpe reward with a strategy required: AUC, Brier skill, recall at 0.5, trap dependence, true Sharpe | Accepted (owner, 2026-11-27); gate next |

Slice-1 deviations from the brief are listed in `docs/slice1_notes.md` and await owner review. Once
reviewed, each accepted one gets a record here.
