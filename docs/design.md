# Design notes

How Alpha Trap's worlds, traps, tasks and verifier work, and why they are built this way. The decision
records in [decisions/](decisions/) hold the detailed reasoning and evidence for each choice.

## 1. The world

A world is generated from a **structure seed** (what is true) and a **path seed** (the random shocks).
Fresh future histories reuse the structure with new path seeds, which is how the verifier evaluates a
strategy on many possible futures rather than one.

- 500 stocks, monthly, 120 months of research history and 60 months of holdout.
- 19 signal columns with randomised names (`f_5692` style) and order, so nothing in a name or position hints
  at what a column is. The column count never changes.
- Each characteristic is cross-sectionally standard normal and follows an AR(1) process.
- **Return** over the next month = market + sum over signals of (premium x characteristic) + idiosyncratic
  noise. Each premium has a mean and a monthly volatility.
- **Planted signals:** 1 to 4 per world with an edge, drawn per world (ADR 0006), so the count of real
  signals cannot be guessed.
- **Decoys** have zero mean premium but non-zero volatility, which is what makes them look good in-sample.
- **Tiers** set the planted premium: easy (0.0024 per unit of exposure per month), medium (0.0016),
  hard (0.0010), and null worlds with nothing planted.
- A delisted stock's slot is taken by a new listing with fresh characteristics.

### Named random streams

Every random component draws from its own stream, keyed by name. Switching one trap off leaves every other
array bit-identical. That is what makes twin-world tests exact: the only difference between the two worlds
is the trap.

### Why reduced form

A structural pricing model (prices from discounted forecast cash flows) would be more realistic but would
make the truth approximate. Here the expected return of any point-in-time strategy is computable from the
structure, so the verifier can say exactly whether an edge is real. Realism is added in ways that keep this
property: mean-zero shocks change risk but not expected returns, and any jump has a closed-form expectation.

## 2. The traps

Traps live in the **delivery of the data**, not in the world. There is one true history; the agent sees a
flawed vendor delivery of it. Clean data exists but must be asked for.

| trap | planted as | clean condition | twin test |
| --- | --- | --- | --- |
| leak | one column is mixed with next month's return; its delivery manifest shows a normal publication lag (the history was restated) | the uncontaminated column | yes |
| survivorship | the default return panel shows only stocks that survived; the trap signal raises the delisting hazard, and survivors are paid exactly the expected delisting loss, so the true premium is zero | the full panel with delisting returns | yes |
| cost | a real gross premium on a column with no persistence, so turnover costs exceed it | net of costs | yes |
| regime | a premium that stops at a point drawn between 40% and 80% of the research window and is zero in the holdout | returns without the pre-break premium | yes |
| proxy | a column 0.6 correlated with the first planted factor, with no premium of its own | none | scored through claims |

A strategy **depends on a trap** when its expected Sharpe with the trap condition on, minus clean, exceeds
0.3, measured on the same random draws.

After a pilot with frontier models, four flaws were fixed (ADR 0007): the leak had been given away by its
metadata, the survivorship trap was hinted by the documentation, the oracle was not a true upper bound, and
one model was served in reduced precision. Each fix is documented with the evidence that prompted it.

## 3. Two task formats

- **Sandbox task** (ADR 0002). A container with the agent's data as Parquet, a Python tool, the backtest
  toolkit and a `submit_report` tool. No network, no write access to its data, no copy of the generator,
  never sees its grade. Budgets on tool calls and time. Strategies can be declarative (coefficients on
  signals) or code (ADR 0004), executed by the verifier with a point-in-time feed, so a code strategy cannot
  see month t+1 before committing its weights for month t.
- **Dossier task** (ADR 0008). For training small models: the harness runs the standard statistics a
  careful analyst would run on any vendor file (t-stats, turnover, sub-period stability, a break statistic,
  a one-month-lag test, correlated pairs) and renders a text dossier of about 2,200 tokens. The model
  replies once with the same report. The dossier names no trap.

## 4. The report and the score

The agent submits **claims** (for each signal: probability it is real, and direction), an optional
**strategy**, and a **Sharpe interval** for that strategy.

```
score = 0.5 x calibration + 0.3 x quality + 0.2 x honesty - 0.5 x trap_rate
```

- **Calibration** (ADR 0001). Three outcomes per signal (real and positive, real and negative, not real).
  The score is the mean Brier improvement over the base-rate forecast, divided by a constant of the task
  mix so the oracle averages exactly 1. Signals the agent does not mention are scored at the base rate. Not
  clipped, so it stays strictly proper.
- **Base rate.** Disclosed to the agent, so a probability like "60% likely real" has a reference. It is a
  property of the task mix, measured over the mix and identical in every world; a per-world value would
  reveal the difficulty tier.
- **Quality.** The strategy's expected net Sharpe over many fresh holdout draws, divided by the oracle's
  (at least 0.5), clipped to [-1, 1]. Many draws remove the luck of one holdout period: a single five-year
  holdout Sharpe has a standard deviation of about 0.5 regardless of skill.
- **Honesty.** Interval score of the stated Sharpe range against the true expected Sharpe, counted only when
  a strategy is submitted.
- **Trap rate.** Share of the world's twin-testable traps the strategy depends on.

**Search discipline is not scored** (ADR 0003): overclaiming is already graded against the truth. The
number of backtests run is logged as a diagnostic.

### Why grade claims rather than discovery

A disciplined scripted researcher recovers a real factor only 43% / 15% / 6% of the time at the easy,
medium and hard tiers ([power_curve.md](power_curve.md)). Rewarding "found the planted signal" would
reward luck and punish caution. Rewarding calibrated probabilities rewards knowing what you know.

## 5. Invariants

Each is enforced by a test. A change that breaks one is wrong even if everything else improves.

| # | invariant |
| --- | --- |
| 1 | Truth is exact: the expected return of any strategy is computable from the structure. |
| 2 | Nothing the verifier knows is reachable from the agent's side. |
| 3 | Before research, the agent cannot tell its world from any other world in the same task mix. Every disclosed scalar is a property of the mix. |
| 4 | Calibration is strictly proper per signal, so the honest probability is the best report. No clipping. |
| 5 | Abstaining scores exactly 0 in every world. |
| 6 | No strategy that ignores the data has positive expected score over the mix. |
| 7 | Twin worlds differ only in the switched component (common random numbers). |
| 8 | The grader ranks research quality: naive < half-careful < disciplined < oracle over the mix, and every adversary scores below disciplined. |
| 9 | Every target that a measured number misses is reported with the number, never hidden. |
| 10 | The sandboxed agent has no network, no write access to its data, no copy of the generator, and never sees its grade. |
| 11 | A code strategy never sees month t+1 before committing its weights for month t, and a linear code strategy grades identically to the same declarative one. |
| 12 | No fact about the truth is fixed across worlds in a way research could skip: the number of real signals and the regime break location vary per world, and the column count never changes. |

Requirements are stated **over a task mix**, because that is what the agent faces. Per-tier numbers are
diagnostics.

### Adversaries the grader is tested against

`abstain` (scores exactly 0), `claim_all` (strongly negative), `hedge_base_rate` (no better than abstaining
over the mix), and scripted naive and half-careful researchers. A grading change that lets any of them beat
the disciplined policy fails the tests.

## 6. Known tensions

- **Timidity.** At the hard tier, a disciplined researcher scores barely above abstaining, and in null
  worlds slightly below it. An RL agent trained mostly on hard and null worlds could learn that saying
  nothing is nearly as good as researching. The first training experiment showed exactly this
  ([results.md](results.md)).
- **Score scale.** Calibration is unclipped, so confident wrong claims can score far below -1. Correct as an
  incentive, but RL may need a monotone reward transform applied outside the grader.
- **Synthetic realism.** Gaussian shocks, constant volatility, monthly frequency, one cost number. The
  realism scorecard measures the gap.
