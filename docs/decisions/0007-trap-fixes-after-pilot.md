# 0007: Trap fixes after the model-study pilot

- Date: 2026-11-17
- Status: **accepted** (owner decision, 2026-11-17: "do the trap fixes first"). Changes the agent's view
  (manifest, README, toolkit) and the oracle used to normalise strategy quality. Touches invariant 3 of
  CLAUDE.md section 8 (the leak's metadata clue), which this record reverses.

## Context

The 30-episode pilot (Claude Opus 5.5, GPT-6 Astra, DeepSeek V4.1 Flash, 10 core worlds each) found four
problems that make the benchmark easier or noisier than intended.

1. **The leak was given away by the manifest.** The leak column was the only column with a positive
   `publish_lag_days`. All three models dropped it from one metadata field, without any research: leak
   dependence 0% for every model.
2. **The survivorship trap was hinted.** The README's example backtest used `returns_full`, and
   `attk.run_strategy` defaulted to it. Every model's notes say "used returns_full because returns_default
   has survivorship bias"; survivorship dependence was only 10 to 30%.
3. **The oracle is not an upper bound.** On world 100,000, Claude's code strategy (1.02) and DeepSeek's
   (0.97) beat the oracle (0.94). Quality is `true Sharpe / oracle Sharpe`, clipped at 1.
4. **DeepSeek served by DeepInfra in fp8** (the account's no-training setting excludes DeepSeek's own
   endpoint): was its weak result the provider's quantisation?

## Decision

1. **Leak manifest.** Every column's manifest lag is drawn from the same distribution (vendor-stated,
   1 to 45 days before the as-of date). The leak column's history was restated after the fact, which a
   delivery manifest does not show; the data dictionary now says the lag is "as stated by the vendor",
   which stays true. The leak must be found in the data. The disciplined policy and the sandbox's scripted
   agent now use a lag test (`policies.common.look_ahead`): a column whose gross t is above 2 and keeps less
   than half of it when traded one month later is treated as look-ahead.
2. **Survivorship hint.** The README example calls `attk.backtest(d.X[name], returns)` with "one of the
   return panels above"; `attk.run_strategy` takes `returns=` with no default. The brief names both panels
   and says the README explains how they differ. The dictionary's descriptions of the two panels are
   unchanged: they are true and a real vendor would state them.
3. **Fitted oracle.** The oracle is now the better (on the scoring bank) of the premium-weighted subset book
   and a linear book over every column with a holdout premium, fitted by coordinate search on an
   independent 8-draw bank (`manifest._fitted_oracle`). Fitting on a separate bank keeps it from rewarding
   the scoring draws' luck. Labels (`is_real`) and the base rate are unchanged; the base-rate measurement
   skips the fit (`fit_oracle=False`), since it reads only labels.
4. **DeepSeek check**: see the result below.

## Evidence

**Lag test, 120 core worlds (seeds 7,000+), all on the agent view:**

| column kind | gross t > 2 | lagged t / t, median (among t > 2) | flagged |
| --- | --- | --- | --- |
| leak | 100% | 0.02 (t 7.43 -> 0.06) | 100% |
| planted | 59% | 0.94 | 0% |
| regime | 86% | 0.95 | 0% |
| proxy | 31% | 0.95 | 0% |
| survivorship | 6% | 0.98 | 0% |
| cost | 60% | 0.05 | 93% (a zero-persistence column; it is never real, so dropping it is right) |
| noise | 5% | 0.82 | 22% of the 5% |

**Oracle before the fix**, 40 core worlds (seeds 5,000+): a linear book fitted on an independent bank and
scored on the grader's bank beat the old oracle in every edge world.

| tier | old oracle | fitted | mean gain | max gain |
| --- | --- | --- | --- | --- |
| 1 | 1.289 | 1.336 | +0.05 | +0.05 |
| 2 | 0.799 | 0.861 | +0.06 | +0.16 |
| 3 | 0.297 | 0.466 | +0.17 | +0.41 |

Columns that add to a combination without being real on their own: planted factors below materiality, and
the cost column's gross premium. Code strategies can still beat a linear oracle (turnover smoothing); the
clip at 1 stays, and is reported when it binds.

**Scripted ladder, before (ADR 0006) and after**, 50 worlds per tier, seeds 5,000+, 16 draws:

| | tier 1 | tier 2 | tier 3 | tier 0 |
| --- | --- | --- | --- | --- |
| full ladder, single episodes | 90% -> 90% | 90% -> 90% | 98% -> 98% | 100% -> 100% |
| disciplined total | 0.626 -> 0.617 | 0.238 -> 0.231 | 0.032 -> 0.031 | -0.012 -> -0.013 |
| disciplined quality | 0.654 -> 0.630 | 0.273 -> 0.255 | 0.015 -> 0.018 | -0.033 -> -0.033 |
| oracle true Sharpe | -> 1.40 | -> 0.88 | -> 0.49 | 0 |
| abstain | 0 | 0 | 0 | 0 |

Trap dependence at tier 2 (seeds 1,000+): naive leak 94%, survivorship 96%, cost 6%, regime 50%;
disciplined 0% on leak, survivorship and cost, regime 6%: the same as with the manifest clue, so the
lag test finds what the manifest used to give away.

**DeepSeek check**: the same three pilot worlds on a second no-training provider (Fireworks), from the
pilot's code (main at 468b74e, so the harness is identical; sampling is not seeded, so replies differ).

| world | DeepInfra (fp8): score, tool calls, trap rate, time, cost | Fireworks: score, tool calls, trap rate, time, cost |
| --- | --- | --- |
| 100,000 | +0.809, 42, 0.25, 974 s, $0.041 | +0.701, 32, 0.00, 270 s, $0.096 |
| 100,001 | -0.305, 56, 0.50, 1,004 s, $0.043 | +0.072, 38, 0.50, 454 s, $0.167 |
| 100,002 | -0.392, 40, 0.50, 707 s, $0.023 | -0.508, 39, 0.50, 396 s, $0.126 |
| mean | +0.037 | +0.088 |

The differences have mixed signs and are within sampling noise; trap rates agree in two of three worlds and
every reply claimed all 19 columns on both. No sign that DeepInfra's quantisation drives the pilot result.
DeepSeek's 39 tool errors in the pilot were its own code (13 array-shape errors, 7 imports of SciPy, which is
not installed and not listed, 5 syntax errors and the rest assorted), not harness failures. Fireworks is 2 to
3.6 times faster and about 4 times dearer; for the full study it removes DeepSeek as the bottleneck for about
$8 over 60 worlds.

## Alternatives rejected

- Disclose the leak in a random fraction of worlds. Keeps a free shortcut in some worlds and adds a hidden
  per-world parameter.
- Give honest columns positive lags too. Would make the dictionary's "published after the as-of date"
  wrong for columns whose data are point-in-time.
- Remove the clip on quality. A code strategy above the oracle would then earn more than 1, which rewards
  the oracle's weakness, not the agent.

## Consequences

- Pilot results are on the old manifest and README; the full study will not be comparable with them on
  leak and survivorship.
- CLAUDE.md section 8 item 3 ("the leak column's lag shows it was published after the as-of date") is
  superseded by this record.
