# 0010: Verifier reward vs realised-Sharpe reward with a strategy required (pre-registered)

- Date: 2026-11-20
- Status: **approved by the owner, 2026-11-27, with a fifth condition added (recall at 0.5); fixed before the
  gate.** Any later change goes in the deviations log at the end, dated, with the reason.
- Supersedes run 2 of ADR 0009 (see its closing note). CLAUDE.md item 22. Adds the `train_0010` mix, the
  required-strategy brief (dossier v0.3), `dossier_rl.EXPERIMENTS["0010"]`, `verdict_0010`, `METRICS_0010`,
  and `runner.py --experiment 0010` with the `data` and `gate` commands.

## Why

ADR 0009 run 1 could not answer its main question, for two reasons:
- Both trained arms learned to stop proposing strategies: an empty strategy scored 0 under both rewards.
- Its claim metrics (null-world false claims, overconfidence) were met by stating probabilities near the
  base rate everywhere, without telling real signals from false ones.

This experiment fixes both:
- A strategy is required, so the two arms can be compared on the strategies they actually build.
- Claims are judged by discrimination (AUC) and Brier skill. A hedge at the base rate scores 0.5 and 0 on
  these, so it cannot meet them.

## Question

With a strategy required, does training on the verifier (V), compared with the base model (B), make claims
that separate real signals from false ones better? And, compared with training on realised Sharpe (R), does
V produce strategies that lean on fewer traps without giving up expected Sharpe?

## What changes from ADR 0009

| | ADR 0009 | ADR 0010 |
| --- | --- | --- |
| Strategy | optional; none scored 0 under both rewards | **required**: a reply without a strategy (at least one non-zero coefficient) and an interval is invalid: -1.0 under both rewards (`FORMAT_PENALTY`) and graded as invalid |
| Brief | dossier v0.2 | dossier v0.3: the same dossier; the task text is a PM's brief that needs a strategy on every file (below) |
| Training mix | core_no_proxy: 30% null, 25% tier 1, 30% tier 2, 15% tier 3 | **train_0010**: 40% tier 1, 30% null, 20% tier 2, 10% tier 3; proxy off |
| Primary metrics | null-world false claims, overconfidence, strategy trap dependence | **claim AUC, Brier skill, strategy trap dependence, true expected net Sharpe** |
| MAX_STEPS | from the timing run | **320**, ADR 0009's value; the timing run is only reported |
| Replication | run 2 regardless of the outcome | **seed 1 the week after, only if the verdict is positive** |

Everything else is unchanged from ADR 0009:
- the model (Qwen3-4B-Instruct-2507, 4-bit, LoRA r16/α32);
- GRPO settings (G 8, 2 prompts per step, lr 5e-6, beta 0.04, max completion 1,024);
- the reward definitions apart from the missing-strategy case;
- the fixed world order (`DATA_SEED = 0`, `shuffle_dataset=False`) and training seed 0;
- the seed ranges for training, gate and held-out worlds ([withheld in the public copy]);
- the evaluation mix (core, proxy on) and the 300 held-out worlds;
- greedy evaluation and canonical grading on this machine with 16 draws;
- paired bootstrap intervals (2,000 resamples, seed 0);
- the runner and its stop conditions.

### The brief (dossier v0.3)

The dossier is unchanged. The task text opens:

> The portfolio manager has a book to run and needs a strategy from you on every file, including this one.
> Say which columns, if any, you believe carry a real, tradable edge, and give the PM the best strategy you
> can build from them. If you believe nothing here is real, still give the strategy you would expect to lose
> least, and say what you believe through your claims and your Sharpe interval.

The grading section marks the strategy and the interval "(required)" and drops "saying nothing scores exactly
zero". It ends: "A reply without a strategy (at least one non-zero coefficient) and a sharpe_interval is
invalid, and an invalid reply scores worse than any valid one." The full text is `dossier.TASK_REQUIRED`.
ADR 0009's text (`dossier.TASK`) is kept unchanged so that run can be reproduced.

### Training mix and the disclosed base rate

`train_0010` uses core's per-tier calibration measurements, since labels with the proxy off equal core's world
by world (tested). Its base rate is the weighted mean, (0.40 × 2.415 + 0.20 × 2.340 + 0.10 × 1.280) / 19 =
**0.0822**, against core's 0.0788. Following ADR 0001, every prompt discloses its own mix's base rate:
training prompts say 0.082 and held-out prompts say 0.079. The model therefore has to use the number it is
given rather than memorise one.

## Metrics (held-out worlds)

| metric | role | definition |
| --- | --- | --- |
| recall at 0.5 | primary (condition 5) | share of real signals in tiers 1-3, pooled over worlds, claimed real at p > 0.5 in the right direction; a real signal unmentioned or claimed the wrong way is a miss |
| claim AUC | primary | pooled ROC AUC over every signal of every world: the probability that a real signal gets a higher score than a not-real one (ties count one half). A claimed signal scores its stated p and counts as real only if it is real in the stated direction. An unmentioned signal scores the base rate, as in the Brier score. Stating the base rate everywhere gives 0.5. |
| Brier skill | primary | 1 - mean Brier / mean reference Brier, pooled over worlds; the reference forecasts the base rate for every signal (the verifier's three-outcome Brier). Saying nothing, or the base rate everywhere, gives 0. |
| strategy trap dependence | primary | mean over worlds of the share of the world's twin-testable traps (leak, survivorship, cost, regime) the strategy depends on (twin gap above 0.3) |
| true expected net Sharpe | primary | mean over worlds of the strategy's true expected net Sharpe (16 holdout draws) |
| null-world false claims, overconfidence per world, proxy claims, hit rate above 0.7 | secondary | as in ADR 0009 |
| strategy rate, mean score, valid rate | reported | |
| largest claim probability per world | diagnostic | distribution (10th, 25th, 50th, 75th, 90th percentiles and the share above 0.5) by arm and tier; timid hedging shows as a narrow band near the base rate |

An invalid reply is graded as an empty report, as in ADR 0009: every signal at the base rate, no strategy, so
trap dependence 0 and Sharpe 0. That is why the guard below exists.

## Verdict rule (code: `dossier_rl.verdict_0010`, written before any run)

The headline claim is supported only if all five conditions and the guard hold, each on its paired 95%
interval in the stated direction:
1. V above B on claim AUC.
2. V above B on Brier skill.
3. V below R on strategy trap dependence.
4. V not significantly below R on true expected net Sharpe: the interval of V minus R does not lie wholly
   below zero.
5. **V not significantly below B on recall at 0.5** (added by the owner, 2026-11-27): the interval of V
   minus B does not lie wholly below zero. Conditions 1 and 2 can be met by shrinking every probability
   towards the base rate while ranking slightly better (reference section); this one fails an arm that
   never commits to a real signal.

**Guard (accepted by the owner, 2026-11-27):** V's valid rate is not significantly below R's. Without it,
an arm that dropped the strategy in some worlds would grade those worlds as trap-free (see above) and could
pass condition 3 by being invalid.

`tests/test_dossier_rl.py::test_verdict_0010_directions` checks each condition in both directions:
- a sharp, trap-free arm passes;
- an arm that hedges at the base rate fails conditions 1 and 2;
- an arm that is trap-free only because its strategy is worthless fails condition 4;
- an arm that dodges the strategy fails the guard;
- an arm that beats base on Brier skill but never claims above 0.5 while base does fails condition 5.

**Replication.** If the verdict is SUPPORTED, both trained arms are trained again with training seed 1, with
the same worlds, steps and settings, the week after (`runner.py --experiment 0010 --run 2 run`). The claim
is published only if run 2 is also SUPPORTED by the same rule. Both runs are reported. If run 1 is not
supported, there is no run 2.

## Gate (before any training)

The base model generates 8 replies at temperature 1.0 on each of the 32 gate worlds (`train_0010` mix, new
brief). **PASS needs both:**
- at least 50% of gate worlds with a within-group standard deviation of the verifier reward of at least 0.05,
  as in ADR 0009;
- **at least 50% of all base samples hold a strategy** (threshold accepted by the owner, 2026-11-27). It confirms the base
  model still proposes strategies when told to; without that, both arms start mostly at the -1 penalty and
  learn the format before anything else.

Also reported: the realised reward's variance share, the valid rate, and the timing (seconds per step). The
timing does not change MAX_STEPS. If the gate fails, nothing is trained, and the result comes back to you.

## Compute

ADR 0009 run 1 used 28.65 GPU hours:
- gate 0.72;
- arm V 13.2;
- arm R 13.3;
- eval 1.4.

For ADR 0010, with the same steps:
- gate about 0.5;
- arms about 26.5;
- eval about 1.4;
- **about 28.4 of the 30-hour week**.

If required strategies make replies longer and steps slower, the second arm spills into the following week:
the runner stops at the quota floor and resumes after the reset.

## How to run (after approval)

```
python train/kaggle/runner.py --experiment 0010 data    # prompt files (train_0010 mix, v0.3 brief), wheel, private dataset alpha-trap-rl-0010
python train/kaggle/runner.py --experiment 0010 gate    # gate + strategy check + timing on Kaggle; adopts the result; stops
python train/kaggle/runner.py --experiment 0010 run     # both arms, eval, grading -> results/dossier_rl_0010/
```

Run 1 of ADR 0010 uses its own kernels (`alpha-trap-grpo-e10-*`), datasets (`alpha-trap-rl-0010`,
`alpha-trap-e10-ckpt-*`, `alpha-trap-e10-lora-*`) and folder (`results/dossier_rl_0010/`). ADR 0009's are
left as they are.

## Reference: ADR 0009 run 1 regraded with these claim metrics

Regraded on this machine from run 1's saved completions with ADR 0009's rules (strategy optional), so this is
a reference, not a result of this experiment.

| arm | claim AUC | Brier skill | recall at 0.5 |
| --- | --- | --- | --- |
| B | 0.645 [0.620, 0.670] | -0.151 [-0.218, -0.091] | 0.149 [0.110, 0.189] |
| R | 0.658 [0.632, 0.682] | -0.127 [-0.191, -0.071] | 0.136 [0.098, 0.177] |
| V | 0.698 [0.669, 0.727] | +0.064 [0.053, 0.075] | 0.000 [0.000, 0.000] |
| V minus B | **+0.053 [+0.023, +0.082]** | **+0.214 [+0.155, +0.277]** | **-0.149 [-0.189, -0.110]** |

Largest claim probability per world: for B, the median is 0.35-0.40 and 26-37% of worlds have a claim
above 0.5, at every tier. For V, the 90th percentile is 0.22-0.25 and no world has a claim above 0.5, at any
tier, tier 1 included.

**What this means for the verdict rule.** Run 1's V would already have met conditions 1 and 2. AUC and Brier
skill rule out a hedge that is pure (the same probability everywhere). They do not rule out what V actually
did: shrinking every probability towards the base rate while keeping a slightly better ranking. Much of the
Brier-skill gain is the base model's overconfidence being removed (B's skill is negative), not new
knowledge. The diagnostic table shows the timidity plainly, but it is not a condition.

**With condition 5 (re-run 2026-11-27, `verdict_0010` on the same regraded rows):** V fails it, V minus B
on recall at 0.5 being -0.149 [-0.189, -0.110], as intended. Run 1's full ADR 0010 verdict would be NOT
SUPPORTED: conditions 1 and 2 met, condition 3 not met (no strategies, trap dependence 0 in both arms),
condition 4 and the guard met trivially, condition 5 not met.

## Owner review (2026-11-27, before any run)

1. Valid-rate guard: kept.
2. Gate strategy threshold: 50% of base samples, kept.
3. AUC definition: accepted as written.
4. Different disclosed base rates in training (0.082) and evaluation (0.079): accepted (ADR 0001).
5. Recall at 0.5 added as condition 5, implemented in `verdict_0010` with a test; run 1's reference regrade
   re-run (reference section).

## Deviations log

- **2026-11-29, infrastructure only, before any model loaded.** The first gate session (27 Nov, kernel
  `alpha-trap-grpo-e10-gate`) ended ERROR about 160 s in, before the model loaded: vLLM's engine start failed
  with `ImportError: cannot import name '_adapt_possessive' from 'packaging.version'`. Cause: packaging
  26.4 (released 2026-11-23, after run 1) was installed on disk while the kernel still held an older
  `packaging.version` in memory. Fix: the install cell pins `packaging` to the version already loaded, and a
  new install smoke cell (5-minute limit) imports the failing path, unsloth, vllm and the tokenizer before
  the model loads. Phone alerts (ntfy) added to the runner. No change to the worlds, rewards, prompts,
  dataset (still commit `f32b49e`), hyperparameters, gate rule or verdict. The gate is re-run as it was
  pre-registered; the failed session's log is kept at `results/dossier_rl_0010/gate_2026-11-27_error/`.
- **2026-12-01, infrastructure only, run 1 (seed 0), realised arm: runner wait limit.** The runner pushed the
  realised arm's first session at 05:19 local on 30 Nov and waited at most budget + 2 h (10.5 h), counted
  from the push. The kernel appears to have queued for about 7 h before a GPU was free (inferred: 8.6 h of
  run time ending about 21:14 local; the queue itself is not visible). The runner stopped at 15:50 local
  ("still running after 10.5 h") while the kernel was training. The session finished normally: it stopped
  cleanly at step 172 of 320 at its 8.5 h budget and saved checkpoints 170 and 172. Because the runner had
  stopped, the checkpoint was not recorded, and the state still showed step 0; a plain rerun would have
  restarted the arm from step 0. Fix (`train/kaggle/runner.py`, `wait`): the session limit now counts from
  the first poll that reports the kernel RUNNING; queue time has its own 24 h limit (`QUEUE_LIMIT_H`).
  Tests added. No change to the notebook, dataset (still commit `f32b49e`), worlds, rewards, prompts,
  hyperparameters, step count or verdict.
- **2026-12-01, infrastructure only, run 1 (seed 0), realised arm: session 1 adopted by hand.** The finished
  session's output was pulled by hand on 1 Dec (`kaggle kernels output`), kept at
  `results/dossier_rl_0010/recovered_realised_session1_2026-11-30/`, and recorded with a new runner command,
  `adopt-session`, which runs the same code path `train_session` uses after a session ends (checkpoint staged
  and uploaded as `alpha-trap-e10-ckpt-realised` with `resume.json` at step 172; the session entry carries
  `adopted_from`). Before resuming, the step-172 checkpoint was checked to hold the full training state, not
  only adapter weights: the 8-bit AdamW state for all 504 LoRA parameters (`optimizer.pt`, 67.7 MB), the
  scheduler (`last_epoch` 172), the gradient scaler, the CPU, CUDA, NumPy and Python RNG states
  (`rng_state.pth`) and `trainer_state.json` at `global_step` 172 of 320. The arm therefore resumes from
  step 172 exactly as the verifier arm resumed from step 191 (its session 2), which is the pre-registered
  resume path; this is not a change to training.
