# Quantitative Model Validation & Out-Of-Time Stress Test Report

- **Model Type**: LightGBM Quantile (p10/p50/p90)
- **Model Version**: `1c76f089a5c1`
- **Training Sample**: 804 historical IPOs (2018+ regime)
- **Features Used**: 34 engineered signals (current `FEATURE_COLUMNS`)
- **Validated At**: 2026-12-11T07:39:14.565053+00:00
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
| **Mean Absolute Error (MAE)** | **15.86%** | < 20.0% | PASS |
| **Root Mean Squared Error (RMSE)** | **23.00%** | < 30.0% | PASS |
| **Directional Accuracy** | **61.2%** | > 60.0% | PASS |
| **80% Prediction Interval Coverage** | **58.8%** | 70.0% - 90.0% | REVIEW |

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
| `debt_equity` | 824 |
| `roe` | 699 |
| `ebitda_margin` | 667 |
| `sub_x_roe` | 623 |
| `pat_margin` | 587 |
| `issue_size_cr` | 532 |
| `total_bid_capital_cr` | 529 |
| `subscription_x` | 514 |
| `issue_price` | 470 |
| `sub_per_crore` | 443 |
| `pe` | 323 |
| `log_sub` | 196 |

**Zero-importance audit:** `is_sme`, `lm_avg_gain`, `lm_pct_negative`, `lm_pct_positive`, `lm_total_ipos`, `sector_bmom20`, `sector_breadth_200d`, `sector_breadth_50d`, `sector_rs20`, `sector_trendscore` — 0 split-importance. `is_sme` may be kept for segment stratification; `pe` with zero importance means the ML model does **not** use P/E as a predictor — P/E enters only through the heuristic/rule layer (cascade + trap vetoes), which is a deliberate split but should be understood when reading scores.

## 3b. Live reconciliation (trust this over CV)

Measured on realised listing outcomes joined to latest final predictions:

| Metric | Live value | CV value (above) |
|---|---:|---:|
| **n reconciled** | 187 | — |
| **MAE** | **13.40%** | 15.86% |
| **Directional accuracy** | **69.8%** | 61.2% |
| **\|err\| > 15%** | 55 | — |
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
