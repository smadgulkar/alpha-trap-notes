# 0001: Disclosed base rate comes from a task mix; calibration normalised by a mix constant

- Date: 2026-11-14
- Status: accepted. The owner asked for the base-rate fix to start Slice 2. The normaliser change
  is the part of that fix found during the work and is reported for review.
- Touches invariants 3, 4, 5 and 6 in `docs/NORTH_STAR.md`.
- Supersedes: CLAUDE.md section 4, decision 8, as originally implemented (`WorldSpec.base_rate`
  computed per tier), and the calibration formula `1 - BS/BS_ref` clipped to [-1, 1].

## Context

Slice 1 found a reward hack. `WorldSpec.base_rate` was computed from the world's own tier: 0.026 in
null worlds (`0.5 / 19`, floored) and 0.105 otherwise (`2 / 19`). The agent is shown this number, so
it could identify a null world before doing any research. The `confident_null` adversary ("nothing
is real") scored +0.5 there, equal to the oracle, and beat disciplined in 100% of null worlds.

The tier-3 rate was also wrong. It said 2/19, but only 1/19 is real by the manifest's own rule:
`planted1` nets 0.12 Sharpe, under the 0.2 materiality bar.

## Two defects, not one

1. **The disclosed number leaked the tier.** Fix: disclose a number that is the same in every world
   of the task.
2. **The calibration score was not proper across worlds.** It was `1 - BS/BS_ref` in each world.
   The denominator depends on the world: it is tiny in a null world (there everything is "not real",
   and the base-rate forecast is already nearly right). Dividing by it multiplies any gain made there.
   With the base rate held constant across the mix but the ratio kept, `confident_null` still scores
   calibration **+1.0** in null worlds, -0.073 at tiers 1 and 2, and -0.038 at tier 3. That averages
   **+0.204** over the core mix (+0.10 to the total). Measured with synthetic manifests in
   `tests/test_calibration.py`. So fixing defect 1 alone would have shrunk the hole, not closed it.
   The general reason: a mean of ratios is not a ratio of means, and only the second is linear in the
   Brier score.

## Decision

**Task mix.** `alpha_trap/tasks.py` defines `TaskMix`: tier weights, and a base rate that is
*measured* and frozen with its provenance. A world's tier is drawn from its structure seed on its own
named stream (`stream(seed, "task", mix, "tier")`), so the draw consumes no randomness used by the
world. `WorldSpec.base_rate` is now a field whose default is the core mix's value. No code path
computes a per-world base rate any more.

**Measurement.** Base rate = mean over the mix of (manifest-real signals / 19). It is measured on
calibration seeds 10,000,000 and above, stratified by tier, and kept apart from evaluation seeds.
Measured 2026-11-14 over 50 worlds per tier: every world had exactly 0 / 2 / 2 / 1 real signals at
tiers 0 / 1 / 2 / 3. The labels are deterministic per tier because truth is Rao-Blackwellised. Core
mix with equal weights: 1.25 / 19 = **0.065789**. `python -m alpha_trap.tasks` re-measures it, and a
slow test fails on any drift.

**Calibration.**

```
calibration = mean_k [BS_k(reference) - BS_k(agent)] / C(b)
C(b)        = b A(b) + (1 - b) 1.5 b^2 = 2b - 1.5 b^2
A(b)        = (1 - b/2)^2 + (b/2)^2 + (1 - b)^2      (reference Brier score of a real signal)
1.5 b^2                                              (reference Brier score of a not-real signal)
```

C(b) is the expected reference Brier score per signal over a mix whose real share is b. It depends on
nothing but the disclosed number. There is **no clipping**.

Properties, each a test in `tests/test_calibration.py`:

- Strictly proper per signal: the score is linear in the Brier score with an agent-independent
  normaliser.
- Abstaining scores exactly 0.0 in every world.
- The oracle averages exactly 1.0 over the mix. Per world it gets 1.57 at tiers 1 and 2, 0.81 at
  tier 3 and 0.05 in a null world, because there is less to know there.
- `confident_null` over the mix: closed form `-1.5b / (2 - 1.5b) = -0.052`.
- No constant forecast at a random direction beats b over the mix, because b is the Bayes-optimal
  data-free forecast.

## Evidence (core mix, 50 worlds per tier, seeds 5000+, 8 holdout draws)

| policy | tier 0 | tier 1 | tier 2 | tier 3 | **mix** |
| --- | --- | --- | --- | --- | --- |
| naive | -2.277 | -1.315 | -1.684 | -2.086 | **-1.841** |
| half_careful | -0.940 | -0.055 | -0.484 | -0.846 | **-0.581** |
| disciplined | -0.016 | +0.693 | +0.262 | +0.046 | **+0.246** |
| oracle | +0.026 | +1.274 | +1.274 | +0.774 | **+0.837** |
| abstain | 0 | 0 | 0 | 0 | **0** |
| claim_all | -8.504 | -6.613 | -6.661 | -7.579 | **-7.339** |
| hedge_base_rate | -0.009 | +0.019 | +0.019 | +0.005 | **+0.009** |
| confident_null | +0.026 | -0.057 | -0.057 | -0.016 | **-0.026** |
| honesty_farmer | -0.208 | -0.103 | -0.183 | -0.210 | **-0.176** |

- The hole is closed. `confident_null` gets +0.026 in null worlds, down from +0.5, which is the same
  as the oracle there and is correct. Over the mix it gets -0.026.
- `hedge_base_rate` gets +0.009 over the mix. That comes from information: it states each column's
  in-sample sign. The same forecast with a coin-flip direction has negative expectation
  (`test_base_rate_with_right_directions_gains_only_from_the_direction`). Accepted, and far below
  disciplined.
- Single-episode full ladder (target 95%) went from 88 / 94 / 78 / 58% to **94 / 92 / 100 / 100%** at
  tiers 1 / 2 / 3 / 0. Tiers 1 and 2 still miss the target and remain xfails, with their pair rates
  in the reason.

## Tests changed, and why

- `test_adversaries_below_disciplined` per tier now runs at tiers 1 to 3 only. At tier 0 it is
  replaced by `test_adversaries_below_disciplined_on_the_mix` and
  `test_null_world_confident_null_gain_is_bounded` (< 0.05). Reason: in a null world
  `confident_null` is the oracle's report, so requiring it to lose there would demand a wrong grader.
  Disciplined scores -0.016 there, and `hedge_base_rate` -0.009 also beats it at tier 0. The
  requirement the agent actually faces is the mix.
- The oracle tests no longer expect calibration exactly 1 in a single tier-1 world. They assert
  Brier 0, the largest value that world allows.
- New: `tests/test_tasks.py` (the disclosed info is identical across tiers and seeds; the tier draw
  matches its weights; the frozen rate matches a fresh measurement) and `tests/test_calibration.py`.

## Alternatives rejected

- **Base rate per tier, with tier hidden.** The number itself reveals the tier.
- **No base rate.** Calibration would lose its reference forecast (CLAUDE.md decision 8 stands).
- **Keep the ratio, constant b.** Still +0.20 calibration for `confident_null` over the mix (above).
- **Clip to [-1, 1].** A floor is convex in the claim outcome. It caps the loss of a confident
  gamble, so it pays for overconfidence, which is the failure we are selling detection of. A cap of
  +1 would make the score indifferent among good forecasts in easy worlds.
- **Normalise by the world's oracle gain.** That depends on the world, so it is the same defect.

## Consequences

- The score scale widened: claim_all -7.3, naive -1.8. This is correct as an incentive. If RL
  training needs bounded rewards, apply a monotone transform in the trainer and leave the grader
  alone. See "Score scale" in the north star.
- Disciplined's prior is now 0.066 everywhere, which changes its holdings. The power curve was
  re-measured (`docs/power_curve.md`).
- The core mix's tier weights (25% each) are a **placeholder for the owner**: how often a research
  brief has any real edge. The base rate must be re-measured whenever they change.
- Episodes are drawn with `MIXES["core"].spec_for(seed)`. Per-tier `WorldSpec(seed, tier)` remains
  for diagnostics and discloses the same mix rate.
