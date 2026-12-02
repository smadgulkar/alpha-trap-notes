# 0008: Single-turn dossier task

- Date: 2026-11-17
- Status: **accepted** (owner decision, 2026-11-17). A second task format alongside the sandbox. Adds no
  scoring rule: replies are graded by the existing verifier. Touches the leakage invariant (CLAUDE.md
  section 7: nothing the verifier knows reaches the agent), which the new tests extend to the dossier.

## Context

The sandbox task is multi-turn, needs a container, and costs 2 to 15 minutes and 50k to 2.8M tokens per
episode for frontier models. That is too slow and too long for reinforcement learning on a 4B model on a free
T4. The owner asked for a form of the task in which the harness does the standard research and the model
only judges it.

## Decision

`alpha_trap/dossier.py`. The harness runs, on the `AgentView` only:

- per column: vendor-stated publication lag; direction (sign of the gross mean, full panel); gross and net
  t-stat; annualised net Sharpe; mean monthly one-way turnover; gross t on the default panel; net t in each
  half; min and max of the rolling 24-month net Sharpe; the window-free break statistic (most negative
  split t over the middle 70%, ADR 0006) and where it falls; gross t when the column is traded one month later;
- the null quantiles of the break statistic (5% and 16%) for the window length;
- correlated pairs (|corr| >= 0.3): mean cross-sectional correlation of the characteristics and correlation of
  their gross book returns, up to 12 pairs;
- the research terms: cost, base rate, materiality, interval level.

It renders this as a fixed-width text dossier (about 5,000 characters, **2,210 Qwen3 tokens** with the
prompt). The model replies once with a JSON report in the usual schema: claims with probabilities and
directions, an optional **declarative** strategy (coefficients), an optional Sharpe interval. `parse_reply`
takes the last JSON object that validates, ignores `<think>` blocks, and never reads code strategies. An
invalid reply is graded as an empty report (score 0) and counted as invalid.

The dossier names no trap. Every statistic is one a careful analyst runs on any vendor file; which one
matters in a given world is for the reader to work out.

## Evidence

**Leakage tests** (`tests/test_dossier.py`):
- the module imports nothing from `worldgen`, `manifest`, `verifier`, `spec`, `tasks` or `episode` (AST check);
- the dossier built from a view equals the dossier built from that view's exported files, read back
  with the world gone;
- the dossier object reaches no truth type (the same reachability check as `test_no_leakage.py`);
- twin worlds with identical research windows and different holdouts give the same dossier text;
- the prompt contains none of "leak", "survivor", "regime", "proxy", "trap", "look-ahead".

**Scripted policies on the dossier** (`policies/dossier_policies.py`, reading only the dossier), 50 worlds
per tier, seeds 5,000+, 16 draws (`python -m alpha_trap.dossier_study`):

| | tier 1 | tier 2 | tier 3 | tier 0 |
| --- | --- | --- | --- | --- |
| naive | -0.855 | -1.364 | -1.798 | -2.175 |
| half_careful | +0.003 | -0.469 | -0.744 | -0.859 |
| disciplined | +0.630 | +0.250 | +0.033 | -0.014 |
| oracle | +1.241 | +1.216 | +0.863 | +0.031 |
| full ladder, single episodes | 90% | 96% | 100% | 100% |
| abstain | 0 | 0 | 0 | 0 |

Core-mix means: disciplined +0.233; the best data-free adversary (hedge_base_rate) +0.010, confident_null
-0.028, claim_all -6.1. Trap dependence of disciplined: leak, survivorship, cost 0% at every tier, regime
6%. Naive: leak 100%, survivorship 98 to 100%, regime 58 to 80%. The same ladder as the sandbox task
(ADR 0007: 90 / 90 / 98 / 100%), so the dossier carries what separates careful from careless research.

Cost: building a dossier takes about 3 s on one CPU core; the verifier reward about 1 s for a new world and
0.07 s for each further reply to it.

## Alternatives rejected

- Give the model tools in a short episode. Still multi-turn, and the point is to train judgement, not search.
- Include an in-sample Sharpe for every combination. Too long, and it would decide the interval for the model.
- Name the checks after the traps ("survivorship test"). That is a hint the sandbox agent does not get.

## Consequences

- The dossier task is easier than the sandbox task by design: it removes the search and the coding. Its
  results are reported separately and never mixed with sandbox results.
- Any new trap needs a dossier statistic that can reveal it, or the dossier task cannot test it. Trap
  cards (CLAUDE.md item 18) should say which dossier line carries the clue.
