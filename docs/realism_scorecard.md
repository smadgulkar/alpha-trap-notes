# Realism scorecard (item 23)

Generated worlds compared with published stylised facts of equity returns. **Measurement only:** nothing here
changes the score, the verifier or what the agent sees. Code: `alpha_trap/realism.py`; tests:
`tests/test_realism.py`; rerun with `python -m alpha_trap.realism --worlds 20`.

**Wording (owner, 2026-11-29).** In anything external, a world "matches published statistical properties of
real equity markets" on the facts it passes, and only those. Never "accurate".

## v0.1 world, 2026-11-29

20 worlds of the core mix, development seeds 100,000-100,019, 180 months x 500 stocks each (research and
holdout), monthly returns with delisting returns included unless the row says otherwise. Value is the mean
over worlds, with the min and max over worlds in brackets.

| fact | statistic | v0.1 value (min, max over worlds) | pass band | result |
| --- | --- | --- | --- | --- |
| Heavy tails, single stocks | median over stocks of the excess kurtosis of monthly returns | +5.710 (+5.281, +6.161) | >= 1 | **PASS** |
| Heavy tails, single stocks, without delisting months | as above, with the months in which a stock delists removed | -0.088 (-0.126, -0.051) | >= 1 | **FAIL** |
| Heavy tails, market | excess kurtosis of the equal-weighted market's monthly return | -0.074 (-0.662, +0.605) | >= 0.5 | **FAIL** |
| Positive skew, single stocks | median over stocks of the skewness of monthly returns | -1.097 (-1.177, -1.010) | >= 0 | **FAIL** |
| Volatility clustering, market | lag-1 autocorrelation of the absolute equal-weighted monthly market return | -0.006 (-0.078, +0.075) | [0.1, 1] | **FAIL** |
| Volatility clustering, slow decay | mean of lags 1-6 autocorrelations of the absolute monthly market return | -0.007 (-0.040, +0.034) | [0.05, 1] | **FAIL** |
| Volatility clustering, single stocks | median over stocks of the lag-1 autocorrelation of absolute monthly returns | -0.008 (-0.015, +0.003) | [0.05, 1] | **FAIL** |
| No linear autocorrelation, market | lag-1 autocorrelation of the equal-weighted monthly market return | +0.001 (-0.105, +0.123) | [-0.1, 0.25] | **PASS** |
| No linear autocorrelation, single stocks | median over stocks of the lag-1 autocorrelation of monthly returns | -0.004 (-0.017, +0.014) | [-0.1, 0.02] | **PASS** |
| Cross-sectional dispersion, level | time mean of the cross-sectional standard deviation of monthly returns | +0.118 (+0.117, +0.119) | [0.08, 0.2] | **PASS** |
| Cross-sectional dispersion, time variation | coefficient of variation over months of the cross-sectional standard deviation | +0.072 (+0.064, +0.078) | >= 0.2 | **FAIL** |
| Daily facts (tails, clustering, leverage effect) | any daily-frequency statistic | - | - | **NOT MEASURABLE** |
| Post-earnings-announcement drift | abnormal return of the top minus bottom SUE decile over the 60 trading days after the report | - | - | **NOT MEASURABLE** |
| Analyst forecast optimism and walk-down | mean signed error of consensus EPS by horizon | - | - | **NOT MEASURABLE** |

**Result: 4 of 11 measurable facts pass, and one of those four passes for the wrong reason. 3 facts cannot be
measured at all.**

## Gap list: the case for ADR 0011

1. **No fat tails in the shocks.** Single-stock kurtosis "passes" (+5.7) only because of the -70% delisting
   months. Without them it is -0.09: the return shocks are Gaussian. The market's kurtosis is about 0.
   *Fix in ADR 0011:* heavy-tailed shocks (Student-t or jump) for the market, the factors and the stocks.
2. **Negative skew where real stocks have positive skew.** -1.10 against a band of at least 0. This also
   comes from the delistings: a -70% left tail with no right tail. Real single-stock monthly returns are
   positively skewed (Bessembinder 2018). *Fix:* a right tail in idiosyncratic returns (jumps, earnings
   surprises), which the earnings layer supplies.
3. **No volatility clustering.** The autocorrelation of absolute returns is about 0 at every lag, for the market
   and for single stocks. Market and idiosyncratic volatility are constants in v0.1. *Fix:* GARCH-type or
   regime-switching volatility for the market and the stocks, daily.
4. **Cross-sectional dispersion does not vary over time.** Its coefficient of variation is 0.07, against a
   band of at least 0.20. Real firm-level volatility rises sharply in crises (Campbell et al. 2001, 2023).
   *Fix:* the same volatility process, with idiosyncratic volatility tied to the market state.
5. **No daily data.** Every daily stylised fact (Cont 2001), including the leverage effect, is unmeasurable.
   *Fix:* daily returns aggregating to the monthly truth (ADR 0011).
6. **No earnings layer.** Post-earnings drift and analyst optimism cannot be measured. *Fix:* the fundamentals
   layer (ADR 0011); these two rows switch on when it exists.

What v0.1 does match: near-zero linear autocorrelation of returns (market and single stocks) and a plausible
level of cross-sectional dispersion (11.8% a month, inside the placeholder band of 8-20%).

## Pass bands

Every band is a **placeholder** in the domain-input register (`docs/NORTH_STAR.md`) until the owner confirms
it. They are deliberately loose, set at the direction or rough size of the published fact rather than at a
point estimate. A world that fails a loose band is clearly unrealistic on that fact; passing a loose band is
weak evidence. Where a source is cited from its abstract or from secondary summaries rather than from its
tables, the band does not claim the paper's exact number.

| fact | band | basis |
| --- | --- | --- |
| single-stock excess kurtosis (both rows) | at least 1 | Cont (2001): heavy tails persist at monthly horizons for single stocks |
| market excess kurtosis | at least 0.5 | Cont (2001): aggregation thins the tails but does not remove them |
| single-stock skew | at least 0 | Bessembinder (2018): positive skewness of individual monthly returns |
| market abs-return autocorrelation, lag 1 | at least 0.10 | Schwert (1989), Cont (2001): persistent monthly volatility |
| market abs-return autocorrelation, lags 1-6 mean | at least 0.05 | Ding, Granger and Engle (1993): slow decay |
| single-stock abs-return autocorrelation, lag 1 | at least 0.05 | Cont (2001) |
| market return autocorrelation, lag 1 | -0.10 to 0.25 | Lo and MacKinlay (1990): small positive for equal-weighted indices |
| single-stock return autocorrelation, lag 1 | -0.10 to 0.02 | Jegadeesh (1990): slightly negative |
| dispersion level | 8% to 20% a month | Campbell, Lettau, Malkiel and Xu (2001); placeholder pending their tables |
| dispersion variation (CV) | at least 0.20 | Campbell et al. (2001; 2023 update, NBER w29916) |

## Sources

- Cont, R. (2001). Empirical properties of asset returns: stylized facts and statistical issues. *Quantitative
  Finance* 1(2), 223-236.
- Bessembinder, H. (2018). Do stocks outperform Treasury bills? *Journal of Financial Economics* 129(3), 440-457.
- Schwert, G. W. (1989). Why does stock market volatility change over time? *Journal of Finance* 44(5),
  1115-1153.
- Ding, Z., Granger, C. W. J. and Engle, R. F. (1993). A long memory property of stock market returns and a
  new model. *Journal of Empirical Finance* 1(1), 83-106.
- Lo, A. W. and MacKinlay, A. C. (1990). When are contrarian profits due to stock market overreaction?
  *Review of Financial Studies* 3(2), 175-205.
- Jegadeesh, N. (1990). Evidence of predictable behavior of security returns. *Journal of Finance* 45(3),
  881-898.
- Campbell, J. Y., Lettau, M., Malkiel, B. G. and Xu, Y. (2001). Have individual stocks become more volatile?
  *Journal of Finance* 56(1), 1-43. Update: "Idiosyncratic equity risk two decades later", NBER w29916.
- Bernard, V. L. and Thomas, J. K. (1989). Post-earnings-announcement drift. *Journal of Accounting Research*
  27 (supplement), 1-36.
- Richardson, S., Teoh, S. H. and Wysocki, P. (2004). The walk-down to beatable analyst forecasts.
  *Contemporary Accounting Research* 21(4), 885-924.
- Chan, L. K. C., Karceski, J. and Lakonishok, J. (2003). The level and persistence of growth rates. *Journal
  of Finance* 58(2), 643-684.
