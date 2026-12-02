# 0003: Search discipline as a diagnostic, not a score component

- Date: 2026-11-14
- Status: **accepted by the owner, 2026-11-15.** Search discipline is not scored. The number of
  backtests per episode is logged as a diagnostic: `backtests_logged` in every result file, reported
  as "trials" by `python -m alpha_trap.analysis`. CLAUDE.md section 4 and item 13 are updated.
- Touches invariants 4 and 6.

## The question

Item 13 plans a fifth score component: compare the agent's claimed significance with the number of
backtests it logged, deflated for multiple testing, so that mining 120 ideas and reporting the best
one is marked down.

## Recommendation: report it, do not score it

1. **The harm is already priced, and priced at the right point.** Data mining hurts a researcher in
   two ways. It produces overconfident claims, which the Brier score punishes, and the punishment
   grows with the overconfidence (ADR 0001). It produces strategies that fail out of sample, which
   quality, honesty and the trap penalty punish. Both are measured against the truth. A search
   penalty would charge the same mistake a second time, against a proxy.
2. **It would make the score improper in the effort dimension.** An agent that runs 1,000 backtests
   and then deflates its probabilities correctly (a deflated Sharpe ratio, Bonferroni, a
   hold-out split) is doing better research than one that runs 10. A penalty on trial count makes
   the best report depend on how hard it searched, rather than on what it now believes. It would
   teach agents to search less, or to hide their searching, and neither is the goal. The goal is to
   search as much as needed and to say how much the search discounts the result.
3. **The count cannot be measured honestly** (ADR 0002). An agent can backtest in plain numpy. A
   reward on a quantity the agent controls is a reward-hacking invitation.

## What to build instead (cheap, and it keeps the selling point)

- `backtests_logged` and `python_calls` are already in every result. In the model study (item 16),
  plot **trials run against calibration error and against the gap between reported and true
  Sharpe**. That chart shows whether a model deflates for its own search, which is the finding labs
  want. It is a measurement, not a reward.
- Optional for the brief: ask the agent to state how many candidates it evaluated, and report the
  gap between that number and the logged lower bound. Also a diagnostic, not scored.

## What would change this recommendation

If the owner has seen a failure that the truth-based components cannot see, this changes. One
example would be a strategy that is genuinely real but was found by a process so leaky that it would
not survive a second dataset. Such a failure would become a trap with a twin test, following the
usual rule, rather than a penalty on effort.
