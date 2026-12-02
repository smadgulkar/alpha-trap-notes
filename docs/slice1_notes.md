# Slice 1: deviations from CLAUDE.md and known misses (pending owner review)

## Changed
1. Random column orientation (`SignalTruth.sign`), so a column's sign carries no hint.
2. `Path.R_expected = E[R_t | info at t]`; expected Sharpe of point-in-time books is Rao-Blackwellised.
   Manifest spread across identical signals fell from about 0.1 to 0.01 Sharpe.
3. Cost twin: the cost column's premium on vs off (common random numbers), not gross vs net.
4. Trap gap: (mean on - mean clean) / clean vol, not a Sharpe difference.
5. Calibration: three-way outcome per signal (real +, real -, not real), multi-category Brier.
6. Honesty paid only if the strategy's true expected net Sharpe is at least materiality.
7. Disciplined policy: posterior t clamped at the likelihood-ratio minimum (-4/3); added decay test.

## Known misses (xfail in tests, with numbers)
- Naive takes the cost trap in 2-8% of worlds and regime in 40-56%: not "most".
- ~~`confident_null` scores +0.5 in null worlds: the base rate reveals the tier.~~ Fixed 2026-11-14,
  ADR 0001 (task-mix base rate plus a proper calibration normaliser). Now -0.026 over the core mix.
- Single-episode full ladder below 95%. Slice 1: tier 1 88%, tier 2 94%, tier 3 78%, tier 0 58%. After
  ADR 0001: 94 / 92 / 100 / 100%. Tier 2 misses now include half_careful vs disciplined (96%).
