# Quantitative Model Validation & Out-Of-Time Stress Test Report

- **Model Type**: LightGBM Quantile (p10/p50/p90)
- **Model Version**: `2d98dfededb6`
- **Training Sample**: 817 historical IPOs (2018+ regime)
- **Features Used**: 34 engineered signals (current `FEATURE_COLUMNS`)
- **Validated At**: 2026-12-17T07:31:21.505580+00:00
- **Model Gate Status**: **⚠️ FAIL (Research Only - Not Validated)**

> **Scope**: this report certifies the **premium model only**. The action
> ladder, relative-score thresholds, and trap rules are validated separately
> in `ACTION_VALIDATION.md`. Passing this gate is necessary but not sufficient
> for trusting a MUST_BUY.

---

## 1. Purged K-Fold Cross-Validation Metrics
Cross-validation evaluated across 5 folds with 5% chronological embargo
(expanding-window walk-forward: train is always strictly before the fold):

| Metric | Measured Value | Benchmark Target | Gate Status |
|---|---|---|---|
| **Mean Absolute Error (MAE)** | **15.39%** | < 20.0% | PASS |
| **Root Mean Squared Error (RMSE)** | **22.66%** | < 30.0% | PASS |
| **Directional Accuracy** | **62.4%** | > 60.0% | PASS |
| **80% Prediction Interval Coverage** | **61.9%** | 70.0% - 90.0% | REVIEW |

---

## 2. Out-Of-Time Bear-Cycle Stress Tests
Trained outside shock windows; evaluated on out-of-time listings during downturns:

| Stress Window | Date Range | N | Measured MAE | RMSE | Dir Acc | Stress Gate |
|---|---|---|---|---|---|---|
| **2020 COVID Crash** | 2020-03-01 to 2020-12-31 | 0 | **999.00%** | 999.00% | 0.0% | FAIL |
| **2022 FII Exodus** | 2022-04-01 to 2022-12-31 | 0 | **999.00%** | 999.00% | 0.0% | FAIL |

---

## 3. Top Feature Importances (Median Model, ranked by split-importance)
| Feature Column | Split Importance Score |
|---|---|
| `debt_equity` | 547 |
| `ebitda_margin` | 505 |
| `total_bid_capital_cr` | 415 |
| `sub_x_roe` | 396 |
| `sector_breadth_50d` | 385 |
| `roe` | 374 |
| `subscription_x` | 370 |
| `lm_avg_gain` | 366 |
| `pat_margin` | 352 |
| `sector_bmom20` | 341 |
| `issue_size_cr` | 305 |
| `lm_pct_negative` | 289 |

**Zero-importance audit:** `is_gmp_missing`, `sub_blockbuster` — 0 split-importance. `is_sme` may be kept for segment stratification; `pe` with zero importance means the ML model does **not** use P/E as a predictor — P/E enters only through the heuristic/rule layer (cascade + trap vetoes), which is a deliberate split but should be understood when reading scores.

## 3b. Live reconciliation (trust this over CV)

Measured on realised listing outcomes joined to latest final predictions:

| Metric | Live value | CV value (above) |
|---|---:|---:|
| **n reconciled** | 199 | — |
| **MAE** | **13.13%** | 15.39% |
| **Directional accuracy** | **69.6%** | 62.4% |
| **\|err\| > 15%** | 56 | — |
| **\|err\| > 30%** | 12 | — |

> CV numbers describe the training regime. **Live numbers describe what you
> actually get.** Where they diverge, live wins. The action layer has its own
> report in `ACTION_VALIDATION.md`.

---

## 4. Model gate checklist (not a trading certification)
- **Purged CV Check**: Passed
- **COVID 2020 Bear Window Check**: Not Validated
- **FII 2022 Bear Window Check**: Not Validated
- **Overall Model Gate**: ⚠️ FAIL (Research Only - Not Validated)

**What this does NOT certify:** action thresholds (10/30/48/60/72), logit
weights, trap-rule precision, or portfolio outcomes. Those require
`ACTION_VALIDATION.md` with adequate sample sizes.
