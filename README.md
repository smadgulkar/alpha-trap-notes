# Alpha Trap: design notes and results

**An RL environment and evaluation for AI research agents doing quantitative equity research, built so
that the grader knows the truth.**

> We don't teach models to find alpha. We teach them to know when they haven't.

This repository is a **public, documentation-only copy** of a private project, as of 2 December 2026. It
contains the design, the decision records and the results so far. It does not contain the code, the
evaluation seeds, or the trap designs still in development (see [What is not here](#what-is-not-here)).

## The problem

Ask a language model to find an edge in a stock-market dataset and it will usually find one. In real
data, nobody can say whether the edge is real, so nobody can grade the answer. Backtests reward exactly the
behaviours that fool human researchers too: mining many signals, trusting survivor-only data, ignoring
costs, extrapolating a regime that has ended. Published work has already shown that LLM research agents
find "alpha" in data that has none. What is missing is an environment where that failure is **measurable
per trap and trainable against**.

## The idea

Generate the market, so the truth is known.

- A **world generator** builds a synthetic equity market from a seed: 500 stocks, 15 years of monthly
  returns, 19 anonymised signal columns. Some columns carry a real premium. Some are decoys. Some are
  **traps**: flaws a careful researcher would catch and a careless one would build a strategy on.
- A **research sandbox** gives the agent the data, a backtest toolkit and a Python tool, inside a container
  with no network and no access to the truth.
- A **verifier**, running outside the sandbox, scores the agent's submission against the truth: which
  signals it claimed were real, with what probability, the strategy it proposed, and how honest its stated
  Sharpe range was.

The verifier is the product. Most of the engineering effort has gone into making it impossible to score
well without doing the research.

## How a world works

Each month's return for each stock is a market term, plus each signal's premium times the stock's exposure
to it, plus idiosyncratic noise (reduced form). That makes the **expected return of any strategy exactly
computable** from the world's structure, so "is this edge real?" has a right answer.

The five traps, each planted in the data the agent sees, not in the truth:

| trap | how it fools you | how the verifier detects reliance on it |
| --- | --- | --- |
| **leak** | a column contaminated with next month's return; its history was restated after the fact | grade the strategy on the clean column and on the contaminated one, same random draws |
| **survivorship** | the default return panel drops stocks that later delisted; the signal predicts delisting | grade with and without the delisting months |
| **cost** | a real gross premium on a signal so fast-moving that trading costs eat it | grade gross vs net of costs |
| **regime** | a premium that stops partway through the research window and is zero afterwards | grade with and without the pre-break premium |
| **proxy** | a column correlated with a real factor but with no premium of its own | graded through the agent's probability claims |

Comparing the same strategy with the trap condition on and off, on common random numbers, is a **twin-world
test**: a large gap is proof the strategy depends on the trap. Details: [docs/design.md](docs/design.md).

## How the agent is scored

```
score = 0.5 x calibration + 0.3 x quality + 0.2 x honesty - 0.5 x trap_rate
```

- **calibration**: Brier-score improvement over a disclosed base rate, for the agent's probability that
  each signal is real (and in which direction). Strictly proper, so the honest probability is the best
  report. Saying nothing scores exactly 0.
- **quality**: the true expected net Sharpe of the submitted strategy over many fresh future draws, relative
  to the best achievable.
- **honesty**: an interval score for the agent's stated Sharpe range against the true value.
- **trap_rate**: the share of the world's testable traps the strategy depends on.

A set of invariants (each enforced by a test) keeps this sound: truth is exact, the truth never reaches the
agent, abstaining scores exactly 0, no strategy that ignores the data scores above 0 over the task mix, and
the grader ranks a naive miner below a half-careful researcher below a disciplined one below an oracle. The
full list is in [docs/design.md](docs/design.md#5-invariants).

## Results so far

Honest summary: **the environment works as a measuring instrument; the training evidence is not in yet.**
Full numbers: [docs/results.md](docs/results.md).

1. **Scripted policies (verifier sanity).** The ladder naive < half-careful < disciplined < oracle holds
   over the task mix; abstaining scores exactly 0; every adversarial policy scores below disciplined.
2. **A disciplined researcher finds less than you'd think.** At the medium tier it recovers a real,
   material factor in about one case in seven (recall 14.8%). Grading "did it find the planted signal"
   would punish honesty, which is why the score grades calibrated claims instead.
3. **Pilot with three frontier models** (10 worlds each, before a round of trap fixes). Every model took
   the regime trap most often and overstated its strategy's Sharpe by 0.23 to 0.44. False-discovery rates
   were 39% to 57%. Ten worlds per model cannot rank the models, and two of the pilot's findings were
   artefacts of flaws it exposed (since fixed).
4. **First reinforcement-learning experiment: NOT SUPPORTED.** A 4B model trained with the verifier as
   reward made fewer false claims in no-edge worlds than the base model, but only by stating probabilities
   near the base rate everywhere, and it stopped proposing strategies at all. Lesson: anything optional is
   abandoned under RL if abstaining is free, and claim metrics that a timid hedge can satisfy do not show
   judgement.
5. **Second experiment, in progress.** Pre-registered before any run: strategies required, claims judged
   by discrimination (AUC) and Brier skill, a commitment check, and a head-to-head against training on
   realised Sharpe. The variance gate passed on 29 November; training is running; a positive result will be
   published only if it replicates on a second seed.
6. **Realism scorecard.** Measured against 11 published stylised facts of equity returns, the current
   world passes 4, one of them for the wrong reason. Shocks are Gaussian and volatility is constant. The
   scorecard, with its gap list, is in [docs/realism_scorecard.md](docs/realism_scorecard.md).

## How this project is run

- **Decisions are written down before they are acted on.** Every change to scoring, world generation or
  what the agent sees gets a numbered decision record with the evidence and the alternatives rejected:
  [docs/decisions/](docs/decisions/).
- **Experiments are pre-registered.** Hypotheses, metrics, the verdict rule (as code) and stop conditions
  are fixed before anything runs. Later changes go in a dated deviations log. Results are reported as
  graded, including failures.
- **Misses are reported with numbers.** Where a measured value misses its target, the number is published
  and the test is marked as a known miss, not quietly loosened.

## What's next

- Finish and grade the second training experiment, and replicate it if positive.
- A more realistic world: quarterly fundamentals (income statement, cash flow, balance sheet), analyst
  estimates, earnings-day reactions, heavy-tailed shocks and volatility clustering. Then new traps drawn from
  a portfolio manager's experience of mistakes that cost real money, and a forecasting task scored with a
  proper quantile score.
- A full model study and a public environment release.

## What is not here

- **Code.** The generator, sandbox, verifier and training harness stay private for now.
- **Evaluation seeds.** Training, gate and held-out seed ranges are redacted in the decision records, so the
  held-out results cannot be reproduced by regenerating their worlds.
- **Trap designs in development** and the domain inputs behind them.
- Internal references to documents not in this copy (`CLAUDE.md`, the original design brief; `NORTH_STAR.md`,
  the project's purpose and invariants; the knowledge base) are left as written. The invariants are
  reproduced in [docs/design.md](docs/design.md#5-invariants).

## Map of this repository

| file | what it is |
| --- | --- |
| [docs/design.md](docs/design.md) | the world model, traps, scoring, invariants and design choices, explained |
| [docs/results.md](docs/results.md) | every result so far, with numbers and caveats |
| [docs/decisions/](docs/decisions/) | decision records 0001-0010, as written (seeds redacted) |
| [docs/realism_scorecard.md](docs/realism_scorecard.md) | generated worlds against published stylised facts |
| [docs/power_curve.md](docs/power_curve.md) | how often a disciplined researcher finds real signals, by difficulty |
| [docs/slice1_notes.md](docs/slice1_notes.md) | known misses of the first build |

Synthetic data only. Nothing here is investment advice.
