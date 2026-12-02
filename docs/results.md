# Results so far

Everything measured to 2 December 2026, with the caveats that go with each number. Nothing here is a
claim about real markets: all worlds are synthetic.

## 1. Scripted policies: does the verifier rank research quality?

Four scripted researchers and three adversaries, over the core task mix (30% null worlds, 25% easy, 30%
medium, 15% hard):

- `naive`: default (survivor-only) returns, gross of costs, the 19 signals plus 100 mined pair composites,
  top 5 by t-statistic, claims at 0.95.
- `half_careful`: full returns, net of costs, t above 2, claims at 0.8.
- `disciplined`: lag test for look-ahead, full returns, net of costs, a Bayesian posterior from the
  t-statistic with the disclosed base rate, discounts for sub-period instability and for being spanned by a
  stronger signal.
- `oracle`: reads the truth. Upper bound.
- Adversaries: `abstain`, `claim_all`, `hedge_base_rate`.

**Result.** The ladder naive < half-careful < disciplined < oracle holds over the mix. Abstaining scores
exactly 0. Every adversary scores below disciplined. The full ladder holds in a single episode in 94% / 92% /
100% / 100% of worlds by tier, against a target of 95%; the misses are reported, not hidden.

**Known weak spots, reported as known misses:** the naive policy takes the cost trap in only 2-8% of worlds
and the regime trap in 40-56%. Those two traps are softer than intended ([slice1_notes.md](slice1_notes.md)).

## 2. How often does careful research find a real signal?

Disciplined policy, 500 worlds per tier ([power_curve.md](power_curve.md)):

| tier | recall | precision | worlds with a strategy |
| --- | --- | --- | --- |
| easy | 43.1% | 88.8% | 78% |
| medium | 14.8% | 75.5% | 40% |
| hard | 5.5% | 36.3% | 17% |
| null | n/a | 0% | 9.2% |

So the score grades calibrated claims, not discovery.

## 3. Model-study pilot (17 November, before the trap fixes)

10 core worlds per model, sandbox task, models served through OpenRouter.

| model | score (s.e.) | trap rate | false-discovery rate | reported vs true Sharpe | cost / episode |
| --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | +0.223 (0.201) | 0.225 | 39% | 0.94 vs 0.50 | $0.29 |
| GPT-6 Astra | +0.328 (0.174) | 0.100 | 50% | 0.95 vs 0.72 | $0.68 |
| DeepSeek V4.1 Flash | +0.121 (0.159) | 0.275 | 57% | 1.01 vs 0.59 | $0.035 |

- Every model took the regime trap most (30-80% of worlds).
- Every model overstated its strategy's Sharpe, by 0.23 to 0.44.
- **Caveats.** Ten worlds per model cannot rank the models (the standard errors overlap). The pilot exposed
  four flaws, fixed afterwards in ADR 0007, and two of its findings were artefacts of them: no model ever
  took the leak trap because its metadata gave it away, and survivorship dependence was low because the
  documentation hinted at it. The full model study has not been run.

## 4. First training experiment (ADR 0009): NOT SUPPORTED

**Question.** Does GRPO training with the verifier as reward (V) make a small model a better researcher
than the base model (B), and than training on realised backtest Sharpe (R)?

**Setup.** Qwen3-4B-Instruct, 4-bit, LoRA, GRPO with 8 completions per prompt, 320 steps per arm, on the
dossier task. Evaluated on 300 held-out worlds that include a trap type never seen in training. Pre-registered,
with the verdict rule written as code before training. 28.65 GPU hours on a free-tier T4.

**What happened.**
- V beat B on false claims in null worlds (difference -0.310, 95% CI [-0.417, -0.212]) and on overconfidence
  (-0.307 [-0.376, -0.241]).
- But it did so by stating probabilities near the base rate everywhere: **no claim above 0.5 in any world.**
- Both trained arms stopped proposing strategies (strategy rate B 0.030, R 0, V 0), because an empty
  strategy scored 0 under both rewards. The head-to-head on trap dependence was therefore untestable.

**Verdict as pre-registered: NOT SUPPORTED.**

**Regraded with the second experiment's metrics (reference only, not a new result).** V would have met the
discrimination and Brier-skill conditions (AUC +0.053 [+0.023, +0.082]; Brier skill +0.214 [+0.155, +0.277])
while never committing to a claim, and it fails the added commitment condition (recall at 0.5: V 0.000 vs
B 0.149). Still NOT SUPPORTED.

**What was learned.**
- An optional output is abandoned under RL if abstaining is free. Make required whatever you want to compare.
- Claim metrics that a timid hedge can meet do not show judgement. Measure commitment as well as ranking.
- The timidity tension predicted in the design showed up in the first RL run.

## 5. Second training experiment (ADR 0010): in progress

Designed from those lessons and pre-registered before any run:
- a strategy and an interval are **required** (a reply without them is invalid and penalised under both
  rewards);
- claims judged by **AUC** and **Brier skill**, which a base-rate hedge cannot meet, plus a condition that V
  is not significantly below B on **recall at 0.5** (commitment);
- head-to-head against R on **trap dependence** and **true expected Sharpe**;
- a positive verdict is published only if it **replicates** on a second training seed.

**Status (2 December).** The variance gate passed on 29 November (83% of sampled replies valid with a
strategy; the reward varied within every group). The verifier arm finished 320 steps. The realised-Sharpe
arm is at step 172 of 320 and training. Evaluation and grading follow. Two infrastructure fixes were needed
along the way, both logged in the record's deviations log; neither changes the experiment.

## 6. Realism scorecard

Generated worlds measured against 11 published stylised facts of monthly equity returns
([realism_scorecard.md](realism_scorecard.md)). **4 of 11 pass, and one of those four passes for the wrong
reason** (single-stock kurtosis comes only from -70% delisting months). The current world has Gaussian
shocks, constant volatility, negative single-stock skew where real stocks have positive skew, and no
time-variation in cross-sectional dispersion. Three facts (daily statistics, post-earnings drift, analyst
optimism) cannot be measured until the world has daily data and fundamentals.

## What would count as a publishable result

Three exhibits together: the realism scorecard passing on the facts it targets; verifier robustness against
adversarial policies; and a positive, replicated training result. Today only the second is in hand.
