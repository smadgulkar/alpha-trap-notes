# 0006: Real-signal count and regime break drawn per world; owner tier weights

- Date: 2026-11-15
- Status: **accepted** (owner decision). Changes generation, the disciplined reference policy and the
  core mix. Adds invariant 12 in `docs/NORTH_STAR.md`.

## Context

Two shortcuts in generator v1, found while reviewing the training experiment (ADR 0005):

1. **Every edge world had exactly the same number of real signals**: 2 / 2 / 1 at tiers 1 / 2 / 3, with
   zero spread over the calibration worlds. A trained model could learn "claim the top two" instead of
   researching.
2. **The regime break was always at 60% of the research window.** The disciplined policy's decay test
   compared the last third with the rest, which lines up with that break. The reference policy was built
   knowing where the trap sat, and a trained model could learn the location instead of testing for decay.

## Decision

1. **Planted factors per world are drawn uniformly from 1 to 4** (`WorldSpec.n_planted = None`, stream
   `n_planted`). The first factor carries the tier's premium (0.0024 / 0.0016 / 0.0010) with persistence
   0.95, so every edge world has at least one real signal. Each further factor has premium
   `tier premium x U(0.6, 1.0)` and persistence `U(0.85, 0.95)`, from its own stream (`planted`, i).
   Whether one is real is left to the manifest's generic rule. **The column count stays at 19**: unused
   planted slots are decoys (`n_noise` is now 10, plus 4 minus the planted count), so the number of columns
   says nothing about the number of real signals. An explicit `n_planted` still overrides the draw.
2. **The regime break is drawn per world, uniform on 40% to 80% of the research window**
   (`WorldSpec.regime_break_frac = None`, stream `regime_break`; `WorldSpec.break_at`). Both draws depend on
   the structure seed only, never on the path seed or on which traps are on.
3. **Disciplined decay test is window-free.** It is the most negative Welch t of (after minus before) over
   every split point in the middle 70% of the window, so no window is chosen in advance. The threshold is
   the 16% quantile of the same statistic on simulated series with no break (`decay_threshold(T)`: -2.06
   at T = 119). 16% is the false-alarm rate of the old test (t < -1.0 at a fixed split), so the change is
   the window, not the strictness. The threshold uses no world data. The stability check drops its
   last-third leg for the same reason; it now requires a positive t in both halves.
4. **Core mix tier weights set by the owner**: 30% null, 25% tier 1, 30% tier 2, 15% tier 3.
5. **Base rate re-measured from labels**: 200 calibration worlds per tier, 8 holdout draws.

| Tier | Real signals per world (worlds with 1 / 2 / 3 / 4) | Mean |
| --- | --- | --- |
| 1 | 54 / 53 / 49 / 44 | 2.415 |
| 2 | 55 / 58 / 51 / 36 | 2.340 |
| 3 | 152 / 41 / 6 / 1 | 1.280 |
| 0 | always 0 | 0 |

Base rate 1.4978 real of 19 columns = **0.0788** (standard error 0.0016), was 0.0658. Counts now vary,
so the frozen rate has sampling error for the first time. Two tests guard it: an exact regression on the
first 12 calibration worlds per tier, and a check on 60 unseen worlds per tier, within 4 standard errors.
At tier 3 the extra factors are rarely material, so most hard worlds still have one real signal.

## Evidence: before and after

Before is generator v1 with equal tier weights; after is generator v2 with the owner's weights. Same seeds:
50 worlds per tier from 5000 for the ranking, tier 2 from 1000 for traps, 500 per tier from 0 for recall.

**Single-episode ranking** (full ladder naive < half_careful < disciplined < oracle):

| Tier | Before | After | half < disc, before / after |
| --- | --- | --- | --- |
| 1 | 94% | **90%** | 96% / **90%** |
| 2 | 92% | **90%** | 96% / 96% |
| 3 | 100% | 98% | 100% / 100% |
| 0 | 100% | 100% | 100% / 100% |

**Mean scores over the core mix:**

| Policy | Before | After |
| --- | --- | --- |
| naive | -1.841 | -1.577 |
| half_careful | -0.581 | -0.510 |
| disciplined | +0.246 | +0.229 |
| oracle | +0.837 | +0.802 |
| abstain | 0.000 | 0.000 |
| claim_all | -7.339 | -6.134 |
| hedge_base_rate | +0.009 | +0.009 |
| confident_null | -0.026 | -0.028 |
| honesty_farmer | -0.176 | -0.166 |

Every adversary is still below disciplined, abstain is exactly 0, and confident_null is still negative.

**Disciplined policy by tier:**

| Tier | Recall | Precision | Calibration | Quality | Total |
| --- | --- | --- | --- | --- | --- |
| 1 | 44.7% -> 43.1% | 91.0% -> 88.8% | 0.866 -> 0.769 | 0.666 -> 0.654 | 0.693 -> 0.626 |
| 2 | 14.1% -> 14.8% | 80.1% -> 75.5% | 0.310 -> 0.226 | 0.237 -> 0.273 | 0.262 -> 0.238 |
| 3 | 4.4% -> 5.5% | 40.7% -> 36.3% | 0.068 -> 0.050 | 0.026 -> 0.015 | 0.046 -> 0.032 |
| 0 | n/a | 0% -> 0% | 0.003 -> 0.011 | -0.032 -> -0.033 | -0.016 -> -0.012 |

Worlds in which disciplined holds a strategy: 73 / 31 / 11 / 6% -> 78 / 40 / 17 / **9.2%** (tiers 1 / 2 / 3 / 0).

**Trap dependence, tier 2:** naive leak 94 -> 94%, survivorship 100 -> 96%, cost 8 -> 6%, regime 40 -> 50%;
disciplined 0% on leak, survivorship and cost before and after, regime 6 -> 6%.

**Which change moved the ranking.** The old fixed-window decay test on the new generator gives the same
ladder (90% / 90% at tiers 1 / 2), disciplined total 0.630 / 0.224 and regime taken 8% at tier 2. The new
test gives 0.626 / 0.238 and 6%. So the drop is the generator, not the new test, which is as good or
slightly better.

## The miss, and why it is not tuned away

At tier 1, half_careful beats disciplined in 5 of 50 worlds (target: at most 5%). In all 5, disciplined
held nothing; 3 of them have only one real signal. The decay test flagged the real factor: a false alarm,
which by design happens to 16% of columns with no break (across 40 worlds, planted0 shows no drift, mean
net 46 / 50 / 46 bp a month by third, and is flagged in 8%). Under v1 every easy world had two real
factors, so one false alarm never emptied the book; now about a quarter of edge worlds have one.

This is a property of the scripted reference, not of the grader: the disciplined policy multiplies a
flagged column's posterior by 0.2, so one noisy test can veto a strong factor. Lowering its false-alarm
rate now would be tuning the reference to pass the test, the pattern this record exists to remove. The
test reports the miss with its number (xfail at the 95% target) and keeps a hard floor at 85%.

## Consequences

- Twin isolation is unchanged: switching a trap off changes no names, roles, counts or break location
  (`test_world_variation.py`).
- `core_no_regime` (ADR 0005, paused) inherits the new core mix; its labels equal core's world by world.
- Results from before this record are on generator v1 and are not comparable world by world.
