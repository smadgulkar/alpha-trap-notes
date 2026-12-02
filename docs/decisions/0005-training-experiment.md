# 0005: Training experiment, pre-registered

- Date: 2026-11-15
- Status: **pre-registered; paused by the owner 2026-11-15; superseded as the active plan by ADR 0009.** The rules below are fixed before any training run. Changes after the first
  training run go in the deviations log at the end, dated and with the reason, never silently.
- CLAUDE.md item 22 (training evidence). Touches no scoring, generation or agent-view rule. Adds the
  `core_no_regime` training mix (same base rate as core, measured) and `alpha_trap/train/`.

## Question

Does fine-tuning a small open model on its own best Alpha Trap attempts make it a better researcher on
worlds it has never seen, including worlds with a trap type it never saw in training, and is the gain
caused by the reward rather than by practice with the task's format?

## Design

**Model.** Gemma 4 E4B instruct (`google/gemma-4-E4B-it`), served in bf16 by vLLM on one GPU for every
graded run. The same model is on the local server as a 4-bit GGUF; local runs are for development and the
go/no-go gate only, never for the reported numbers, because quantisation changes behaviour.

**Episode settings for every arm.** 20 tool calls, tool output cut to 2,000 characters, 32,768-token
context with the 80% warning, temperature 0.8 for training attempts and 0.7 for evaluation, brief
version as in `brief.py` at the time of the base evaluation (recorded in every result).

**Method: expert iteration (rejection-sampling fine-tuning).**

1. Round r draws 200 training worlds, seeds 200,000 + 1,000r to 200,199 + 1,000r, from the
   `core_no_regime` mix. Each model attempts each world 8 times.
2. Treatment set: per world, the best attempt, if it scored above 0 and above that world's mean
   (`alpha_trap/train/data.py`).
3. Control set: per kept world, one attempt drawn uniformly at random from the same world: same worlds,
   same count, same format.
4. LoRA fine-tune (rank 16, all linear layers, lr 1e-4, 2 epochs, loss on the model's own turns only),
   treatment and control each continuing from their own previous round.
5. Two rounds. Round 1's attempts come from the base model and are shared by both arms.

**Seeds.** Training: as above, mix `core_no_regime`. Check worlds (progress between rounds, never trained
on): 201,000 to 201,099, mix `core`. Final test: 202,000 to 202,199, mix `core`, run **once**, after
training is complete. The final-test worlds contain the regime trap, which no training world has.

## Verdict (encoded in `alpha_trap/train/compare.py`)

Paired by seed on the 200 final-test worlds; 95% intervals by paired bootstrap (10,000 resamples, seed 0).
The result is **success** only if all hold:

- **S1** treatment minus base mean score: interval above 0.
- **S2** treatment minus control mean score: interval above 0. (Rules out "it just learned the format".)
- **S3** confident false claims per episode (p > 0.5 and wrong): treatment not above base.
- **G1** guardrail against learning to say nothing: empty-report rate not up by more than 10 points.

Reported in every case, not part of the verdict: every score component, the trap-by-model matrix with
`took_regime` and `claimed_regime` (the held-out trap), calibration table, Sharpe overstatement, tool calls,
and the check-world curve by round.

## Go/no-go gate, before renting a GPU

On 10 check worlds with the local model (4-bit, 8,192-token context), 4 attempts each:

- at least half the attempts submit a valid report, and
- at least half the worlds have attempts with different scores (there is something to select).

If the gate fails, the model is too weak for expert iteration to have anything to learn from: try a
larger model (same family, then a 7–8B model with tool calling) before spending on training.

## What is published

The verdict file, the full comparison table, the training logs (loss by step, examples kept per round,
mean score of kept versus control examples), the seeds, the code commit, and this record with its
deviations log. A failed or null result is published the same way.

## Known limits

- Two rounds of expert iteration is a small dose. A null result means "not with this method and dose",
  not "the environment cannot train".
- Selection on a noisy reward also selects luck; that is what the control is for, and why S2 is required.
- The final-test seeds are in this repository, so this is an internal evidence report, not a sealed
  benchmark result (ADR 0002 keeps published evaluation seeds private).

## Deviations log

- 2026-11-15: **paused by the owner** after the local go/no-go gate finishes. No training run is started.
  The generator changes in ADR 0006 (planted count and regime break drawn per world) were found while
  reviewing this experiment's main risk (a model learning "claim exactly two"); they land before any
  training, so the rules above are unaffected. The `core_no_regime` mix inherits the new core mix.
