# 0004: Code strategies, graded point-in-time

- Date: 2026-11-14
- Status: accepted (CLAUDE.md item 12). Additive: declarative strategies are graded exactly as before.
- Touches invariants 1, 2 and 7, and adds invariant 11 in `docs/NORTH_STAR.md`.

## Context

A declarative strategy (coefficients on columns) uses no history, so the verifier can grade it on
fresh 60-month holdout draws. A code strategy can use history: trailing returns, rolling
estimates, its own state. It needs a past to run on, and the grader must make sure it never sees
the future.

## Decision

1. **Interface.** `strategy_code` is Python source defining `weights(data) -> (N,) array`. `data` is
   point-in-time: `X[name]` up to month t, `returns` up to month t-1, `listing_id`, `info`, and
   `state` (a dict that persists between months). The weights are treated exactly like a
   declarative signal: demeaned over the stocks with a valid return and scaled to a dollar-neutral,
   gross-2 book. Non-finite weights become zero.
2. **Draws: the procedure is graded, not the book.** Each draw is a fresh full history of the same
   structure, with the research months, then the holdout months, and the regime break in the same
   place, simulated from a new path seed (`CodeBank`). The strategy runs over the whole history and is
   scored on the holdout months only. This tests what was actually submitted: a procedure that turns
   history into weights.
3. **Point in time is enforced by the process boundary, not by convention.** The strategy runs
   inside the sandbox container in its own process (`kit/strategy_host.py`). The host writes month t,
   waits for the weights, and only then writes month t+1. Later months are not in the strategy's
   process at all; the unfilled rows of its arrays are NaN. Since weights at t depend only on
   information at t, the Rao-Blackwellised expected return (`R_expected`) is valid for code
   strategies too.
4. **Twin conditions, on common random numbers.** These are the same definitions as for
   declarative strategies. For a code strategy the condition also changes what the strategy *sees*,
   because it may learn from history:

   | Condition | Strategy sees | Evaluated on |
   | --- | --- | --- |
   | clean | true characteristics, full returns | full returns, net |
   | leak | vendor characteristics | full returns, net |
   | regime | returns as if early premia persisted | the same |
   | cost_off | returns without the cost column's premium | the same |
   | survivorship | clean weights | delisting months removed |
   | gross | clean weights | before costs |

   That makes four strategy runs per draw: clean, leak, regime and cost_off. A run is skipped where
   its trap is inactive.
5. **Failures.** A month in which the strategy raises gets zero weights (the book is flattened), and
   the months are counted (`strategy_error_months`). A strategy that fails to load, hangs (10 s per
   month, 300 s per run) or stops responding is treated as no strategy (`strategy_failed = 1`):
   quality 0, honesty 0, no trap penalty. Crashing is therefore exactly as good as not submitting a
   strategy, never better.
6. **Draws for grading.** `max(4, n_draws / 2)` code draws per episode, default 8. A run of 4
   strategy runs per draw takes about 0.4 s, so grading a code strategy takes 10 to 15 s.

## Evidence

- **Consistency (the key test).** A linear code strategy grades *identically* to the same declarative
  strategy on the same draws, under all six conditions, to 1e-12
  (`test_linear_code_grades_exactly_like_declarative`). The streaming, the slicing, the book
  construction and the trap conditions are therefore one implementation, not two.
- **No future.** A strategy that probes rows after t, this month's return and the arrays' base
  buffer finds nothing (`test_strategy_cannot_see_the_future`).
- **Trap detection carries over.** A code strategy that reads the leaked vendor column is flagged
  `took_leak` (`test_code_strategy_reading_the_leak_is_flagged`).
- Also tested: state persists between months, error months are flattened and counted, a broken or
  hanging strategy counts as no strategy, and a scripted agent completes an end-to-end episode that
  submits code.

## Alternatives rejected

- **Continue the research path** (holdout draws conditioned on the agent's actual history). It is
  more literal, but it needs `simulate` to start from a saved state, and a seam between the real
  research path and a simulated future would break the AR(1) characteristics and listings. A fresh
  full history of the same structure is the cleaner statistical object. Revisit if a strategy
  class appears that depends on the exact research path, for example one that hard-codes slot
  numbers.
- **Run the strategy in the host process.** Point in time would rest on discipline: the future would
  be in memory, reachable through `gc` or frame inspection.
- **Run the harness and the strategy in one container process.** Same problem.

## Known limits

- The strategy shares a container with nothing else, but it runs as the sandbox user with the same
  Docker hardening as the research tool (ADR 0002). A strategy can burn its own time budget; it
  cannot see the future or the grade.
- Each run streams about 15 MB of history into the container. That is fine at 8 draws, but it
  becomes the cost driver if the draw count or the universe grows (500 slots x 180 months x 19
  columns). Float32 transport or a shared-memory ring would cut it.

## Amendment 2026-11-15: same number of draws as weight strategies

Owner decision. Code strategies were graded on `max(4, n_draws / 2)` = 8 draws against 16 for weight
strategies, which weakened decision 6 for them. Now `score()` uses as many draws as the weight-strategy
holdout bank unless told otherwise. Measured cost at full size (500 slots, 120 + 60 months, 4 strategy runs
per draw), on this 4-core machine while it was also running the gate: 8 draws 26-27 s, 16 draws 52 s,
against the 900 s grading cap. No timing obstacle.
