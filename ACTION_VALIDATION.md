# Action & Score Layer Validation

Scores the **decision layer** (action ladder + relative_score + trap rules)
against realised listing gains. Companion to `VALIDATION.md`, which
certifies only the LightGBM premium model.

- **Joined outcomes**: 183 IPOs with actual gains + latest final prediction
- **Generated**: 2026-12-14T11:15:18+05:30

## 1. Action hit rates

| Action | n | % positive | avg gain | avg win | avg loss |
|---|---:|---:|---:|---:|---:|
| MUST_BUY | 35 | 91.4% | +42.6% | +47.0% | -10.1% | (n=35; treat as indicative)
| BUY | 22 | 81.8% | +25.5% | +31.2% | -0.8% | (n=22; treat as indicative)
| IGNORE | 126 | 52.4% | +4.5% | +13.1% | -8.4% | (n=126)

## 2. Baseline comparison (the alpha question)

Our BUY selection must beat naive baselines or the score adds no value.

| Strategy | n | hit rate | avg gain |
|---|---:|---:|---:|
| ours (MUST_BUY|BUY) | 57 | 87.7% | +36.0% |
| baseline: buy all | 183 | 63.4% | +14.3% |
| baseline: GMP >= 15% | 57 | 91.2% | +41.5% |
| baseline: sub_signal >= 10 | 128 | 65.6% | +19.8% |

> If `ours` does not beat `baseline: GMP >= 15%`, the composite score is not adding selection alpha over raw market sentiment.

## 3. Trap-rule precision

| Group | n | % positive | avg gain |
|---|---:|---:|---:|
| TRAP-regime | 41 | 51.2% | +7.0% |
| Other IGNORE | 85 | 52.9% | +3.2% |

> Trap rules are justified only if TRAP-regime IPOs underperform ordinary IGNOREs (lower % positive / lower avg gain).

## 4. Score quartile returns (discrimination check)

| Quartile | n | score range | avg gain | % positive |
|---|---:|---|---:|---:|
| Q1 | 44 | 1-6 | +0.4% | 43.2% |
| Q2 | 44 | 6-41 | +5.3% | 56.8% |
| Q3 | 44 | 42-90 | +7.7% | 65.9% |
| Q4 | 41 | 92-99 | +43.2% | 87.8% |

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

- **n**: 183
- **MAE**: 13.06%
- **Directional accuracy**: 69.9% (n=183)
- **|err|>15%**: 53 · **|err|>30%**: 11

> These are **live** numbers and will diverge from CV metrics in `VALIDATION.md`. Trust these for operational expectations.

## Known limitations

- Historical GMP is not stored pre-run, so this validates stored predictions (which did include GMP), not a pure fundamental replay.
- Sample sizes on action-level slices are often < 50; hit rates are noisy. Re-run after each reconciliation cycle.
- Baselines use the same `gmp_signal` the model saw; beating 'buy all' is easy, beating 'GMP >= 15%' is the real test.
