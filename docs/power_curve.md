# Disciplined-policy power curve

`python -m alpha_trap.study --power --worlds 500 --draws 8` (500 worlds per tier, seeds 0-499).

Measured 2026-11-15 on generator v2 (ADR 0006: 1-4 planted factors and the regime break drawn per world;
owner tier weights; disclosed base rate 0.0788 in every world).

| Tier | First planted premium (per sigma, monthly) | Real signals per world | Recall | Precision | Worlds with a strategy |
| --- | --- | --- | --- | --- | --- |
| 1 easy | 0.0024 | 2.49 | 43.1% | 88.8% | 78% |
| 2 medium | 0.0016 | 2.42 | 14.8% | 75.5% | 40% |
| 3 hard | 0.0010 | 1.21 | 5.5% | 36.3% | 17% |
| 0 null | 0 | 0.00 | n/a | 0.0% | 9.2% |

Generator v1 (2026-11-14, exactly 2 / 2 / 1 real signals, break at 60%): recall 44.7 / 14.1 / 4.4%,
precision 91.0 / 80.1 / 40.7%, strategies in 73 / 31 / 11 / 6% of worlds. Recall is about unchanged;
precision fell and the null-world strategy rate rose from 6% to 9.2%, because the higher disclosed base
rate (0.0788, up from 0.0658) makes the disciplined posterior less sceptical.

- *Recall*: share of real signals (manifest: holdout premium non-zero and standalone expected net Sharpe
  at least 0.2) that the disciplined policy holds in the true direction.
- *Precision*: share of held signals that are real, in the true direction.

Consequence, unchanged from the brief: grading "did it find the planted signal" would punish honesty.
At the medium tier a careful researcher finds a real, material factor less than one time in six.
