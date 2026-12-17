# Action & Score Layer Validation

Scores the **decision layer** (action ladder + relative_score + trap rules)
against realised listing gains. Companion to `VALIDATION.md`, which
certifies only the LightGBM premium model.

- **Joined outcomes**: 191 IPOs with actual gains + latest final prediction
- **Generated**: 2026-12-17T13:06:55+05:30

## 1. Action hit rates

| Action | n | % positive | avg gain | avg win | avg loss |
|---|---:|---:|---:|---:|---:|
| MUST_BUY | 35 | 91.4% | +42.6% | +47.0% | -10.1% | (n=35; treat as indicative)
| BUY | 22 | 81.8% | +25.5% | +31.2% | -0.8% | (n=22; treat as indicative)
| IGNORE | 134 | 51.5% | +4.4% | +13.0% | -7.6% | (n=134)

## 2. Baseline comparison (the alpha question)

Our BUY selection must beat naive baselines or the score adds no value.

| Strategy | n | hit rate | avg gain |
|---|---:|---:|---:|
| ours (MUST_BUY|BUY) | 57 | 87.7% | +36.0% |
| baseline: buy all | 191 | 62.3% | +13.8% |
| baseline: GMP >= 15% | 58 | 91.4% | +41.3% |
| baseline: sub_signal >= 10 | 129 | 65.9% | +19.8% |

> If `ours` does not beat `baseline: GMP >= 15%`, the composite score is not adding selection alpha over raw market sentiment.

## 3. Trap-rule precision

| Group | n | % positive | avg gain |
|---|---:|---:|---:|
| TRAP-regime | 42 | 52.4% | +7.5% |
| Other IGNORE | 92 | 51.1% | +2.9% |

> Trap rules are justified only if TRAP-regime IPOs underperform ordinary IGNOREs (lower % positive / lower avg gain).

## 4. Score quartile returns (discrimination check)

| Quartile | n | score range | avg gain | % positive |
|---|---:|---|---:|---:|
| Q1 | 46 | 1-6 | +0.7% | 43.5% |
| Q2 | 46 | 6-38 | +3.4% | 52.2% |
| Q3 | 46 | 39-89 | +7.3% | 65.2% |
| Q4 | 43 | 90-99 | +43.2% | 88.4% |

> A useful score shows monotonically increasing avg gain from Q1->Q4.

## 5. BUY-threshold sensitivity sweep

Select `relative_score >= X` as the buy rule; how does it do?

| threshold | n | hit rate | avg gain |
|---:|---:|---:|---:|
| 40 | 88 | 76.1% | +24.9% |
| 48 | 80 | 77.5% | +26.2% |
| 55 | 73 | 78.1% | +28.6% |
| 60 | 67 | 80.6% | +31.3% |
| 65 | 62 | 79.0% | +32.6% |
| 72 | 57 | 80.7% | +35.6% |
| 80 | 53 | 81.1% | +37.1% |

## 6. Live model metrics (reconciliation)

- **n**: 191
- **MAE**: 12.96%
- **Directional accuracy**: 70.2% (n=191)
- **|err|>15%**: 54 · **|err|>30%**: 11

> These are **live** numbers and will diverge from CV metrics in `VALIDATION.md`. Trust these for operational expectations.

## Known limitations

- Historical GMP is not stored pre-run, so this validates stored predictions (which did include GMP), not a pure fundamental replay.
- Sample sizes on action-level slices are often < 50; hit rates are noisy. Re-run after each reconciliation cycle.
- Baselines use the same `gmp_signal` the model saw; beating 'buy all' is easy, beating 'GMP >= 15%' is the real test.
