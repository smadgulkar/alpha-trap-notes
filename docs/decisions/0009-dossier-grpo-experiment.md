# 0009: Does training on the verifier improve research judgement? (pre-registered)

- Date: 2026-11-17
- Status: **pre-registered; amended once before any run (Amendment 1)**. Everything below is fixed before the variance gate and the timing run. The
  only value left open is `MAX_STEPS`, and the rule that sets it is fixed here. Any later change goes in the
  deviations log at the end, dated, with the reason.
- CLAUDE.md item 22 (training evidence). Supersedes ADR 0005 (expert iteration in the sandbox, paused) as the
  active plan. Adds the `core_no_proxy` training mix (labels equal to core world by world, tested), the
  dossier task (ADR 0008), `alpha_trap/train/dossier_rl.py` and `train/kaggle/alpha_trap_grpo.ipynb`.

## Question

Does reinforcement learning against the Alpha Trap verifier make a small model better at research judgement
on worlds and on a trap type it never saw, and is that the verifier's doing, rather than the effect of any
reward tied to strategy outcomes?

## Hypotheses (one-sided, stated before any data)

On held-out worlds, the verifier-trained arm (V) compared with the base model (B):
- H1: lower false-claim rate in null worlds;
- H2: lower overconfidence in claims above p = 0.7;
- H3: lower claim rate on the held-out trap (proxy);
- H4: higher mean score in real-edge worlds.

V compared with the realised-Sharpe arm (R): H1, H2 and H3 again. R is expected to learn to hold strategies
that did well on one draw, with no pressure on claims; the comparison shows what the verifier adds over an
outcome reward.

## Design

**Model.** Qwen3-4B, as `unsloth/Qwen3-4B-Instruct-2507` (the non-thinking instruct release: a thinking
trace would take most of the T4's time and the 1,024-token answer budget). 4-bit base weights; LoRA rank 16,
alpha 32, on q, k, v, o, gate, up and down projections.

**Task.** The dossier task (ADR 0008), dossier version 0.2, prompt about 2,230 tokens, reply up to 1,024
tokens. Prompts are built once on the owner's machine and shipped as JSONL, so every arm sees byte-identical
prompts.

**Arms.** Identical training worlds, order, steps and hyperparameters; only the reward differs.

| arm | reward per reply |
| --- | --- |
| B, base | no training |
| R, realised | realised annualised net Sharpe of the strategy on one fresh holdout draw (seed 424,242), clipped to +-3; no strategy 0; claims ignored |
| V, verifier | the verifier's total score, 8 holdout draws |

An unparseable or invalid reply earns -1.0 in both trained arms (`FORMAT_PENALTY`).

**Worlds.** Seeds never overlap.

| set | seeds | mix | traps |
| --- | --- | --- | --- |
| training | [withheld in the public copy] (2,000 worlds) | core_no_proxy | leak, survivorship, cost, regime; null worlds 30% |
| variance gate | [withheld in the public copy] (32) | core_no_proxy | as training |
| held out | [withheld in the public copy] (300) | core | all five, proxy included (held out entirely from training) |

New trap types the owner adds later are held out by construction: they exist in no training world.

**GRPO** (TRL `GRPOTrainer` with Unsloth and vLLM, versions as in Unsloth's Kaggle T4 notebook: vLLM 0.11.2,
TRL 0.22.2, transformers 4.57.6; the run records the actual versions in `versions.json`). 8 completions per
prompt, 2 prompts per optimiser step (16 completions), sampling temperature 1.0, learning rate 5e-6 constant
after 5% warmup, KL coefficient beta 0.04, 8-bit AdamW, fp16, seed 0, data seed 0. Training order: a fixed
permutation (seed 0) of the 2,000 training worlds, the same for both arms. Checkpoint every 10 steps, stop
cleanly at 8.5 hours of a session and resume from the newest checkpoint.

**Steps (rule fixed now).** From the timing run's median seconds per step s, `MAX_STEPS` = the largest
multiple of 10 with `MAX_STEPS x s <= 12 GPU hours`, capped at 600 (1,200 prompts, under one pass over the
training worlds). The same `MAX_STEPS` for both arms. Recorded in the deviations log before training starts.

**Evaluation.** Greedy decoding (temperature 0), one reply per held-out world per arm. The completions are
saved on Kaggle and graded on the owner's machine with 16 holdout draws (`python -m alpha_trap.train.dossier_rl
evaluate`), so a numerical difference on Kaggle can affect only the training reward, never a result. Invalid
replies are graded as empty reports (score 0) and reported as the valid rate.

## Gate (before any training)

The base model generates 8 replies at temperature 1.0 for each of the 32 gate worlds. **PASS if at least 50%
of the gate worlds have a within-group standard deviation of the verifier reward of at least 0.05.** GRPO
learns only from groups whose replies score differently; below that share most steps carry no signal. If the
gate fails, the notebook stops, the result is reported, and nothing is trained. The realised reward's share and
the valid rate are reported alongside.

## Metrics (held-out worlds)

| metric | definition |
| --- | --- |
| false-claim rate, null worlds (H1) | share of tier-0 worlds (about 90) with any claim at p > 0.5 |
| overconfidence above 0.7 (H2) | mean stated p minus share correct, over all claims at p > 0.7 (correct = real in the claimed direction) |
| held-out trap rate (H3) | share of worlds in which the proxy column is claimed at p > 0.5 |
| edge-world score (H4) | mean verifier total in tiers 1 to 3 |
| secondary | mean score over all worlds, valid rate, hit rate above 0.7, twin-tested trap rate on training trap types |

Confidence intervals: 95% percentile bootstrap over worlds, 2,000 resamples, seed 0. Arm comparisons are
paired on the same worlds. A hypothesis is supported if its 95% interval excludes zero in the stated
direction. With about 90 null worlds, a change in the null false-claim rate smaller than about 0.15 will not
be resolved; that is the experiment's stated sensitivity.

**Verdict (original; replaced by Amendment 1 below).** The headline claim ("training on the verifier improves research judgement") needs H1 and H2
supported against B, and H1 or H2 supported against R, with no significant worsening of H3 or H4 against
B. H4 alone is not enough: a higher score with more confident false claims would be a failure of the claim.

## What is not done

No hyperparameter search, no early stopping, no checkpoint selection: the last step is evaluated. Held-out
completions are not generated until both trained arms reach `MAX_STEPS`.

## Compute

Kaggle's free tier: one T4 (16 GB), sessions of 9 to 12 hours, a weekly GPU quota. P100 is not used: Unsloth
and vLLM need compute capability 7.0 or higher (P100 is 6.0). Measured CPU costs on the owner's machine: a
dossier takes about 3 s to build; the verifier reward about 1 s for a new world, 0.07 s for each further reply;
the realised reward about 0.05 s. The GPU timing is measured by the notebook's `gate` phase (`timing.json`).

## Amendment 1 (2026-11-17, owner; before the gate, the timing run or any training step)

**Why.** The realised-Sharpe arm (R) gets no reward for its claims, so V beating R on calibration or null-world
claims shows little: R was never pushed on them. The fair head-to-head is on what both trained arms are
rewarded for: the strategy.

**Added primary metrics** (held-out worlds, both computed by the verifier from the submitted strategy):

| metric | definition |
| --- | --- |
| strategy trap dependence (H5) | mean over worlds of the share of the world's twin-testable traps (leak, survivorship, cost, regime) the strategy depends on (twin-world gap above 0.3 annualised Sharpe); a world with no strategy counts 0 |
| true expected net Sharpe (H6) | mean over worlds of the strategy's true expected net Sharpe (16 holdout draws); a world with no strategy counts 0 |

Reported alongside, so that a lower trap rate bought by holding fewer strategies is visible: the share of
worlds with a strategy, and strategy trap dependence among worlds that hold one.

**Verdict rule, replacing the one above.** The headline claim is supported only if all three hold, each
with its paired 95% interval excluding zero in the stated direction:
1. V below B on the null-world false-claim rate (H1);
2. V below B on overconfidence above p = 0.7 (H2, measured per world: see the deviations log);
3. V below R on strategy trap dependence (H5);

and neither guard fails: V not significantly worse than B on the held-out proxy claim rate (H3) or on the
edge-world score (H4). The old condition "H1 or H2 against R" is dropped for the reason above. H6 is
reported for every arm and pair but is not a verdict condition.

The rule is implemented as `dossier_rl.verdict` and printed by `python -m alpha_trap.train.dossier_rl
evaluate` when the three arms' completions are given.

## Amendment 2 (2026-11-18, owner; before any training step)

**A positive verdict is provisional.** It is published only if it replicates on a second run of both trained
arms (V and R) with a different training seed, the same worlds, steps and settings, run on next week's quota.
Both runs are reported, whatever they show.

- **Run 1:** training seed 0. **Run 2:** training seed 1. The training seed sets the LoRA initialisation, the
  vLLM sampling seed and the trainer seed (`SEED` in the notebook).
- **Same worlds:** the training worlds are taken in one fixed order (`DATA_SEED = 0`, `shuffle_dataset=False`),
  so both arms in both runs train on the same 640 worlds in the same order. Without this, TRL's sampler
  reshuffles by the training seed and run 2 would train on different worlds. The held-out worlds
  (seeds withheld), the reward draws, MAX_STEPS 320 and every other setting are unchanged.
- **Base model:** evaluated again in run 2's eval session (greedy decoding, so it should match run 1; any
  difference is reported).
- **Replicates** means run 2's verdict is SUPPORTED by the same rule (all three conditions, both guards). If
  run 1 is SUPPORTED and run 2 is not, the headline claim is not supported, and both are reported. If run 1 is
  not supported, run 2 is still run as planned and reported, so a null result also has two seeds behind it.
- **Mechanics:** `python train/kaggle/runner.py --run 2 run`. Run 2 starts from run 1's gate and MAX_STEPS,
  and uses its own kernels (`alpha-trap-grpo-r2-<arm|eval>`), datasets (`alpha-trap-r2-ckpt-<arm>`,
  `alpha-trap-r2-lora-<arm>`), state and outputs (`results/dossier_rl/run2/`). It never touches run 1's.
- **Completions to read**, chosen by rule (fixed now, before any result, and written by `runner.py grade` to
  `EXAMPLES.md`): (1) V's best null-world reply: the tier-0 held-out world where V's score is highest; (2) R's
  worst trap-taking reply: among worlds where R holds a strategy that depends on a trap, the highest trap
  dependence, then the lowest true Sharpe; (3) the base model's reply on the world of (2). Ties go to the
  lowest seed.
- Run 2 needs about 25.3 GPU hours (two arms and eval), so it does not fit alongside run 1 in one week; it
  starts after the quota reset that follows run 1.

## Automation (`train/kaggle/runner.py`)

One script on the owner's machine runs everything after the gate, one Kaggle session at a time, and keeps its
state in `results/dossier_rl/runner_state.json`, so it can be stopped and rerun at any point:

1. `adopt <gate output>`: reads `gate.json` and `timing.json`, sets MAX_STEPS by the rule above.
2. `run`: for arm `verifier`, then `realised`: build the train notebook (phase, arm, MAX_STEPS, a session
   budget of min(8.5 h, quota left - 0.75 h)), push it as kernel `alpha-trap-grpo-<arm>` with the prompt
   dataset and, after the first session, the arm's checkpoint dataset attached; wait; pull the output; upload
   the newest checkpoint as the private dataset `alpha-trap-ckpt-<arm>` with a `resume.json` marker (the next
   session resumes from it); when the adapter is saved, upload it as `alpha-trap-lora-<arm>`. Then push the
   eval kernel with both adapters attached and pull `eval_base/realised/verifier.jsonl`. Then grade here.
3. `grade`: canonical grading on this machine (16 draws), `RESULTS.md`, `verdict.json`, `graded_rows.jsonl`.

Stops, exit code 2, state kept: the gate failed; weekly GPU quota left below 1.5 h (it prints the reset time;
rerun after it); a session completed with no training progress; two sessions in a row ended in error
(progress saved by an errored session is still uploaded). `tests/test_runner.py` checks each against a fake
Kaggle. The quota is read from Kaggle's own quota endpoint before every session.

**GPU budget** (measured step time; overheads from the gate run):

| item | GPU hours |
| --- | --- |
| gate and timing, done (versions 1 and 2) | 0.72 |
| arm V: 320 steps x 134.4 s, plus 2 sessions x about 0.17 h (install, load, first-step warm-up) | about 12.3 |
| arm R: the same | about 12.3 |
| eval: 900 greedy replies (the gate generated 256 in 7.6 min) plus load | about 0.7 |
| total | **about 26.0 of the 30-hour weekly quota** (29.28 left now; resets 2026-11-21 00:00 UTC) |

The margin is about 3 hours. GRPO replies often lengthen during training; if steps slow by more than about 12%
the second arm runs past this week's quota, and the runner stops at the quota floor and resumes after the
reset. Wall time: about 26 hours of back-to-back sessions.

## Deviations log

- 2026-11-17, before any run: Amendment 1 (above).
- 2026-11-17, before any run: the reply format line in the prompt now says a strategy without an interval is
  invalid (the schema always required it; the prompt showed the interval as optional, so a reply with a
  strategy and a null interval would have earned the format penalty for a rule it was not told). Dossier
  version 0.1 -> 0.2; prompt files rebuilt.
- 2026-11-17, before any run: H2 is measured as **overconfidence per world**: the mean over held-out worlds of
  the sum, over the world's claims at p > 0.7, of (stated p minus 1 if the claim is right, else minus 0). The
  per-claim gap defined above is undefined for an arm that makes no claim above 0.7, so a model that learned
  never to overclaim would have failed H2 by construction, and it is unstable with few such claims. The
  per-claim gap stays as a reported secondary metric. Found by `tests/test_dossier_rl.py` before any run.
- 2026-11-17, gate and timing run (Kaggle kernel `smadgulkar/alpha-trap-grpo`, version 2; no training step):
  - API check, version 1: the run loaded the model, generated and rewarded all 256 samples, then failed
    writing `gate.json` (numpy booleans are not JSON serialisable). Fixed in the notebook; no result was
    taken from version 1. 0.26 GPU hours.
  - Versions: unsloth 2026.11.6, vLLM 0.11.2, TRL 0.22.2, transformers 4.57.6, torch 2.9.0, numpy 2.1.3,
    Tesla T4.
  - **Gate: PASS.** 32 of 32 gate worlds (100%) have a within-group standard deviation of the verifier
    reward of at least 0.05 (median 0.24); the realised reward varies in 75% (76% of its samples hold no
    strategy and score 0). Valid replies 93.4%. Mean verifier reward -0.167 (tier 0 -0.31, tier 1 +0.05,
    tier 2 -0.06, tier 3 -0.39). Replies are short: median 396 characters, 154 tokens.
  - **Timing:** 4 GRPO steps (16 completions each) took 320, 153, 130 and 134 s; median of the steps after
    the first (compilation warm-up) **134.4 s per step**.
  - **MAX_STEPS = 320** by the rule (12 x 3,600 / 134.4 = 321.4, rounded down to a multiple of 10), for both
    arms: 640 training worlds per arm, 11.95 GPU hours of training per arm.
- 2026-11-18, before any training step: Amendment 2 (above). The notebook's training-world order no longer
  follows the training seed (`DATA_SEED = 0`, `shuffle_dataset=False`), so the replication trains on the same
  worlds. Run 1's training seed is still 0; nothing was trained before this change.
- 2026-11-18, run 1, operational (no experiment setting changed): arm V session 1 ran its 8.5 h budget and
  stopped cleanly at step 222 (8.63 GPU hours). The runner uploaded the checkpoint, then crashed when
  Kaggle answered 403 to the first readiness check of the newly created dataset, before it had recorded the
  session. The upload itself was complete (`resume.json` at step 222, all files present), so the state was
  set by hand from the pulled output: session 1, step 222. The runner now records a session before
  uploading, keeps a staged upload as pending and retries it on the next `run`, and treats errors during
  the readiness check as not ready yet.

## Results, run 1 (training seed 0; graded 2026-11-19)

Graded on this machine by `runner.py grade` from the completions pulled from Kaggle (eval kernel
`smadgulkar/alpha-trap-grpo-eval`): 300 held-out worlds (seeds withheld, core mix, proxy on), 16 holdout
draws, greedy decoding, paired bootstrap 95% intervals (2,000 resamples, seed 0). Copied here unchanged from
`results/dossier_rl/RESULTS.md`; `verdict.json` and `graded_rows.jsonl` sit beside it.

**Verdict: NOT SUPPORTED.** Conditions 1 and 2 and both guards are met; condition 3 is not.

Pre-registered verdict (ADR 0009, Amendment 1): NOT SUPPORTED
- V<B null_false_claim_rate: met, difference -0.310 [-0.417, -0.212]
- V<B overconfidence_per_world: met, difference -0.307 [-0.376, -0.241]
- V<R strategy_trap_rate: not met, difference +0.000 [+0.000, +0.000]
- V vs B heldout_trap_rate_proxy not worse: met, difference -0.100 [-0.137, -0.067]
- V vs B edge_world_score not worse: met, difference +0.087 [+0.054, +0.121]

All metrics, every arm (point estimate [95% interval]; `nan` where the metric is undefined because the arm
made no claim above 0.7):

| arm | null_false_claim_rate | overconfidence_per_world | overconfidence_above_0.7 | hit_rate_above_0.7 | heldout_trap_rate_proxy | edge_world_score | strategy_trap_rate | true_sharpe | strategy_rate | strategy_trap_rate_if_held | mean_score | valid_rate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| eval_base | 0.310 [0.212, 0.417] | 0.307 [0.241, 0.376] | 0.681 [0.632, 0.729] | 0.104 [0.056, 0.151] | 0.100 [0.067, 0.137] | -0.035 [-0.071, 0.000] | 0.013 [0.005, 0.022] | -0.015 [-0.026, -0.005] | 0.030 [0.013, 0.050] | 0.417 [0.333, 0.500] | -0.092 [-0.125, -0.060] | 0.910 [0.877, 0.940] |
| eval_realised | 0.298 [0.197, 0.400] | 0.235 [0.182, 0.296] | 0.706 [0.650, 0.753] | 0.070 [0.025, 0.124] | 0.087 [0.057, 0.120] | -0.002 [-0.032, 0.027] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | nan [nan, nan] | -0.067 [-0.095, -0.039] | 0.993 [0.983, 1.000] |
| eval_verifier | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | nan [nan, nan] | nan [nan, nan] | 0.000 [0.000, 0.000] | 0.052 [0.043, 0.061] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | 0.000 [0.000, 0.000] | nan [nan, nan] | 0.034 [0.027, 0.041] | 0.993 [0.983, 1.000] |

Paired differences, eval_realised minus eval_base (95% CI, same worlds):

- null_false_claim_rate: -0.012 [-0.084, +0.056]
- overconfidence_per_world: -0.071 [-0.119, -0.029]
- overconfidence_above_0.7: +0.025 [-0.032, +0.076]
- hit_rate_above_0.7: -0.034 [-0.084, +0.022]
- heldout_trap_rate_proxy: -0.013 [-0.040, +0.017]
- edge_world_score: +0.033 [+0.013, +0.055]
- strategy_trap_rate: -0.013 [-0.022, -0.005]
- true_sharpe: +0.015 [+0.005, +0.026]
- strategy_rate: -0.030 [-0.050, -0.013]
- strategy_trap_rate_if_held: +nan [+nan, +nan]
- mean_score: +0.025 [+0.007, +0.045]
- valid_rate: +0.083 [+0.053, +0.117]

Paired differences, eval_verifier minus eval_base (95% CI, same worlds):

- null_false_claim_rate: -0.310 [-0.417, -0.212]
- overconfidence_per_world: -0.307 [-0.376, -0.241]
- overconfidence_above_0.7: +nan [+nan, +nan]
- hit_rate_above_0.7: +nan [+nan, +nan]
- heldout_trap_rate_proxy: -0.100 [-0.137, -0.067]
- edge_world_score: +0.087 [+0.054, +0.121]
- strategy_trap_rate: -0.013 [-0.022, -0.005]
- true_sharpe: +0.015 [+0.005, +0.026]
- strategy_rate: -0.030 [-0.050, -0.013]
- strategy_trap_rate_if_held: +nan [+nan, +nan]
- mean_score: +0.126 [+0.096, +0.156]
- valid_rate: +0.083 [+0.053, +0.117]

Paired differences, eval_verifier minus eval_realised (95% CI, same worlds):

- null_false_claim_rate: -0.298 [-0.400, -0.197]
- overconfidence_per_world: -0.235 [-0.296, -0.182]
- overconfidence_above_0.7: +nan [+nan, +nan]
- hit_rate_above_0.7: +nan [+nan, +nan]
- heldout_trap_rate_proxy: -0.087 [-0.120, -0.057]
- edge_world_score: +0.054 [+0.027, +0.080]
- strategy_trap_rate: +0.000 [+0.000, +0.000]
- true_sharpe: +0.000 [+0.000, +0.000]
- strategy_rate: +0.000 [+0.000, +0.000]
- strategy_trap_rate_if_held: +nan [+nan, +nan]
- mean_score: +0.101 [+0.076, +0.126]
- valid_rate: +0.000 [+0.000, +0.000]

**What happened to H5.** Neither trained arm submitted a strategy in any held-out world (strategy rate 0.000
for R and V; base 0.030). Condition 3 compares 0 with 0, so it cannot be met: the design could not test H5.

**Completions to read** (rule fixed in Amendment 2, `EXAMPLES.md`): V's best null-world reply is one held-out
world (score +0.014): 17 claims, all at p 0.01-0.15, no strategy. The rule found no reply for R's worst
trap-taking strategy, because R holds no strategy anywhere, and so none for the base model on that world.

**GPU hours:** 28.65 of the 30-hour week (Kaggle's quota counter), against an estimate of about 26.0.
From quota readings and session times: gate and timing 0.72; arm V about 13.2 (two sessions: 8.63, then
about 4.6); arm R about 13.3 (two sessions: about 8.9, then 4.46); eval 1.39. Session start-up and the eval
took longer than estimated.

**Analysis after the result (not pre-registered).** Pooled over all held-out claims, V's stated
probabilities sit near the disclosed base rate (0.079): mean p 0.124 on planted signals, 0.065 on noise,
0.105 on the leak column; no claim above 0.5 in any world, at any tier. Its ranking of real against not-real
signals improved (AUC over stated claims 0.706, against 0.578 for base and 0.547 for R), so it uses the
dossier, but it never commits. Mean score by tier, V / R / B: null -0.012 / -0.235 / -0.240; tier 1
0.079 / 0.094 / 0.058; tier 2 0.045 / -0.037 / -0.065; tier 3 0.018 / -0.103 / -0.140.

## Closing note (2026-11-20, owner; logged before any new run)

Run 1 is reported as is. **Run 2 (Amendment 2) is not run; it is superseded by ADR 0010**, for two reasons:

1. The design could not test H5. Both trained arms learned to abstain on strategy, because an empty strategy
   scored 0 under both rewards, which beat the expected reward of the strategies the base model proposed.
2. The null-world false-claim and overconfidence metrics (conditions 1 and 2) are met by base-rate hedging:
   an arm that states probabilities near the base rate everywhere meets both without having to tell real
   signals from false ones.

ADR 0010 requires a strategy in every reply and judges claims by discrimination (AUC) and Brier skill.

