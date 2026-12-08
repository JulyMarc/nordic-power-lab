# Known Limits & Failed Experiments

What this project **cannot** claim, where the open data and current models fall short, and what was tried and failed.

---

## 1. Market & Data Limits

- **No open SIDC continuous intraday order book.** Continuous intraday prices, bid-ask spreads, and order-book depth are not openly licensed (Nord Pool's website is never scraped). The wind close-out value study (`v2 / v2.1`) uses the target quarter's **day-ahead price as a close-out proxy** — introducing a bias of unknown sign for selective policies and policy differences. No annual EUR P&L or break-even claim is made.
- **High preliminary revision rate in eSett imbalance prices.** Live polling over 14.75 days (~1,416 quarters per area) measured that **96.7–96.8%** of DK1/DK2 eSett imbalance prices are revised after initial publication: only **50.4%** are final by `L = 75 min` (99.1% by `L = 150 min`). In Finland, 42.9% revise (56.2% final at `L = 150 min`). Forward evaluation therefore scores targets only once they are ≥ 7 days old (latest settled price), while live features respect measured Energinet publication lags (`75 min` for prices, `15 min` for real-time telemetry).
- **No fetch timestamps before 7 Nov 2026.** Historical backtests (Mar–Oct 2026) use final values shifted by measured availability lags rather than true historical snapshots. Consequently, intraday forecast revisions (`ForecastCurrent − ForecastDayAhead`) are **not** backtested on pre-November history (where columns contain overwritten final values); they require accumulating live vintages first.
- **Nordic balance-responsibility rules.** Deliberately leaving a known imbalance open may conflict with BRP balance obligations under Energinet's rules. The wind close-out study is a stylized economic benchmark, not a live trading strategy.
- **Short post-regime history.** 15-minute SDAC day-ahead trading began 1 Oct 2025, and Energinet's dominant-direction imbalance rule changed 4 Mar 2026. Training data cover less than one full annual cycle under current market rules; winter volatility and extreme cold snaps may behave differently from the Mar–Oct 2026 backtest window.

## 2. Statistical Power & Live Horizon

- **28-day checkpoint vs 90-day live decision.** Backtest day-block bootstrap minimum detectable effects (MDE, 80% power) for CRPS are **2.2–4.1%** at 28 days and **1.2–2.3%** at 90 days.
- **Margins against the strongest baseline (`C3` linear quantile regression).** At 1 h and 3 h horizons, `V3`'s backtest edge over `C3` is **0.2–0.7%** — below even the 90-day MDE. A `"not shown"` live outcome in those cells is expected and stated in advance.
- **Economic value variance.** In the corrected wind close-out backtest, roughly half of total value came from the top 5 days (54% DK1, 48% DK2). The 90-day MDE for policy differences is ~5–8 EUR/MWh; the live v2.1 value test is registered to prevent post-hoc money claims, not because statistical separation over simple rules is likely in 90 days.
- **Single-seed noise.** Single-seed refits of `V3` move CRPS by ±0.1–0.3%; backtest differences of that magnitude are noise.

## 3. Model & Evaluation Weak Spots

- **Upper-tail (`q99`) weakness in frozen `V3`.** `V3` loses **0–11%** on `pinball_q99` compared with simple rules (and underperforms linear `V1` on `q99`). Root cause diagnosed in audit: fitting a positive-shape GPD (`xi > 0`) to standardized `log|gap|` residuals generates a super-heavy log-Pareto tail, and evaluating scale predictions in-sample skews interval calibration (~89% empirical coverage on typical days for an 80% band). Frozen `V3` remains untouched during its live test; the fix is queued for the next-generation candidate (`V4`).
- **Horizon-specific overfitting at 3 h.** On `h = 180 min`, `V3` (32 features) slightly underperforms a 19-feature version (`V2`) because 15-minute real-time wind/flow errors decay within an hour and act as noise 3 hours ahead.
- **REMIT UMM gold-set caveat.** The 150-message UMM evaluation used dual-LLM gold labels (`Sonnet` + `Opus`) and an LLM extractor (`Haiku`); a manual human audit of 30 agreed labels is pending ([ai-umm-brief.md](ai-umm-brief.md)).

## 4. What Failed (Kept in the Record)

| Experiment | Result | Lesson |
|---|---|---|
| **Round 1 linear model (`M1`) on MAE** | Worse than predicting `gap = 0` in all 4 cells by **0.35–0.60 EUR/MWh**. | Point mass at zero (24% DK1, 35% DK2) rewards zero predictions under MAE; value lives in the full predictive distribution (CRPS). |
| **GRU sequence neural net (`V4`, GPU)** | **−3.9%** worse CRPS than `V3` on average (3 seeds), despite a better 99% tail. | On < 1 year of 15-min tabular/real-time power data, sequence nets overfit relative to gradient-boosted trees. |
| **NGBoost (Student-t)** | Numerical blow-up (`df < 1`, infinite tails up to `\|q\| ~ 1e27` in 13 of 48 month-cells), sinking both pre-registered combiners that included it. | Parametric tail heads without strict stability guards fail catastrophically on power imbalance distributions (tail index 1.8–2.5). |
| **7 other model families & residual post-processing** | Markov regime, persistence distribution, aFRR-volume route, Student-t regression, kNN analogues, quantile random forest (−1.1%), and residual recalibration/error-stacking (−0.4% to −2.2%) all failed to beat `V3`. | `V3`'s error autocorrelation at the 75-min price lag is only **0.04**; little predictable signal remains in residuals. |
| **Naive external-factor screen (`F7`)** | Unfiltered REMIT UMM counts / Hawkes intensity (no area, MW, or active event-window filter), weather-model disagreement, wind ramps, storms, neighbour imbalances, lightning, holidays/DST, geomagnetic Kp, and World Cup matches all showed **no gain** on `P(\|gap\| > 100)`. | Raw message counts dilute genuine large outages; further gains require fresher physical feeds (like `mFRR` activations) or structured active-MW outage features. |

---

*Source: Energinet (Energi Data Service), CC BY 4.0; ENTSO-E Transparency Platform; Nord Pool REMIT UMM (aggregated metrics only; no raw messages redistributed).*
