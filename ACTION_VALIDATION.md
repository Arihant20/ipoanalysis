# Action & Score Layer Validation

Scores the **decision layer** (action ladder + relative_score + trap rules)
against realised listing gains. Companion to `VALIDATION.md`, which
certifies only the LightGBM premium model.

- **Joined outcomes**: 168 IPOs with actual gains + latest final prediction
- **Generated**: 2026-12-07T13:34:29+05:30

## 1. Action hit rates

| Action | n | % positive | avg gain | avg win | avg loss |
|---|---:|---:|---:|---:|---:|
| MUST_BUY | 34 | 91.2% | +43.4% | +47.9% | -10.1% | (n=34; treat as indicative)
| BUY | 19 | 84.2% | +25.1% | +29.9% | -0.8% | ⚠️ **n=19, directional claims are weakly powered**
| IGNORE | 115 | 52.2% | +4.5% | +13.7% | -8.7% | (n=115)

## 2. Baseline comparison (the alpha question)

Our BUY selection must beat naive baselines or the score adds no value.

| Strategy | n | hit rate | avg gain |
|---|---:|---:|---:|
| ours (MUST_BUY|BUY) | 53 | 88.7% | +36.8% |
| baseline: buy all | 168 | 63.7% | +14.7% |
| baseline: GMP >= 15% | 55 | 90.9% | +41.9% |
| baseline: sub_signal >= 10 | 122 | 65.6% | +19.8% |

> If `ours` does not beat `baseline: GMP >= 15%`, the composite score is not adding selection alpha over raw market sentiment.

## 3. Trap-rule precision

| Group | n | % positive | avg gain |
|---|---:|---:|---:|
| TRAP-regime | 40 | 52.5% | +7.2% |
| Other IGNORE | 75 | 52.0% | +3.1% |

> Trap rules are justified only if TRAP-regime IPOs underperform ordinary IGNOREs (lower % positive / lower avg gain).

## 4. Score quartile returns (discrimination check)

| Quartile | n | score range | avg gain | % positive |
|---|---:|---|---:|---:|
| Q1 | 40 | 1-6 | +0.2% | 45.0% |
| Q2 | 40 | 6-45 | +5.5% | 55.0% |
| Q3 | 40 | 46-90 | +7.0% | 65.0% |
| Q4 | 38 | 92-99 | +45.0% | 89.5% |

> A useful score shows monotonically increasing avg gain from Q1->Q4.

## 5. BUY-threshold sensitivity sweep

Select `relative_score >= X` as the buy rule; how does it do?

| threshold | n | hit rate | avg gain |
|---:|---:|---:|---:|
| 40 | 82 | 75.6% | +25.2% |
| 48 | 75 | 77.3% | +26.4% |
| 55 | 69 | 78.3% | +28.8% |
| 60 | 63 | 81.0% | +31.7% |
| 65 | 58 | 79.3% | +33.1% |
| 72 | 53 | 81.1% | +36.3% |
| 80 | 49 | 81.6% | +38.0% |

## 6. Live model metrics (reconciliation)

- **n**: 168
- **MAE**: 13.21%
- **Directional accuracy**: 70.2% (n=168)
- **|err|>15%**: 48 · **|err|>30%**: 11

> These are **live** numbers and will diverge from CV metrics in `VALIDATION.md`. Trust these for operational expectations.

## Known limitations

- Historical GMP is not stored pre-run, so this validates stored predictions (which did include GMP), not a pure fundamental replay.
- Sample sizes on action-level slices are often < 50; hit rates are noisy. Re-run after each reconciliation cycle.
- Baselines use the same `gmp_signal` the model saw; beating 'buy all' is easy, beating 'GMP >= 15%' is the real test.
