# Predicting ERAL Financial Statement Using Holt-Winters Model

Forecasting ERAL's quarterly revenue with the **Holt-Winters seasonal method** (triple exponential smoothing), tuned and validated out-of-sample.

---

## Overview

ERAL's quarterly revenue shows a clear seasonal pattern (Q4 peaks, Q2 troughs) on top of an upward trend. This report documents the final Holt-Winters model used to forecast it: a **multiplicative seasonal model with out-of-sample-tuned smoothing parameters**, achieving a **6.0% out-of-sample MAPE** on revenue.

---

## Data

- **Series:** ERAL quarterly revenue (IDR million).
- **Window used:** Q1 2023 - Q1 2026 (13 consecutive quarters).
- **Seasonality:** 4 (quarterly).
- Earlier quarters were excluded because of gaps and anomalies that would corrupt the 4-quarter seasonal initialization.

---

## The Model: Holt-Winters (Triple Exponential Smoothing)

Holt-Winters decomposes the series into three components, each updated recursively with its own smoothing parameter:

| Component | Parameter | Role |
|-----------|-----------|------|
| Level     | alpha     | Baseline value of the series |
| Trend     | beta      | Slope / direction |
| Season    | gamma     | Repeating quarterly pattern (period = 4) |

Each new observation nudges these components; the forecast recombines them.

**Multiplicative seasonality** was chosen: seasonal swings are modelled as a *percentage* of the level (`(level + trend) x season`) rather than a fixed amount. Because ERAL's seasonal swings grow as revenue grows, the multiplicative form fits better than additive.

### Final parameters (tuned out-of-sample)

| Parameter | Value |
|-----------|-------|
| alpha (level)  | 0.05 |
| beta (trend)   | 0.20 |
| gamma (season) | 0.70 |
| phi (damping)  | 1.0 (undamped) |

These were selected by grid-searching against out-of-sample error (not in-sample fit). A low alpha keeps the level from over-reacting to quarterly noise; a high gamma tracks the strong seasonality.

---

## Validation & Accuracy

The model was validated with an **expanding-window, one-step-ahead backtest**: train on the first *k* quarters, forecast quarter *k + 1*, compare to actual, roll forward. This measures genuine forecasting skill rather than in-sample fit.

**Out-of-sample accuracy (Revenue):**

| Metric | Value |
|--------|-------|
| MAPE   | 6.0% |
| Interpretation | typical one-step-ahead forecast is within ~6% of actual |

For context, the untuned multiplicative model scored 7.6% MAPE; tuning the smoothing parameters was the key improvement.

---

## Forecast: Q2 2026 - Q1 2027 (IDR million)

| Quarter | Forecast |
|---------|----------|
| Q2 2026 | ~1,669k |
| Q3 2026 | ~2,066k |
| Q4 2026 | ~2,358k |
| Q1 2027 | ~2,093k |

The forecast reproduces the strong Q4 seasonal peak and Q2 trough.

---

## Key Takeaways

1. **Multiplicative seasonality fits ERAL best** — swings scale with the revenue level.
2. **Parameter tuning materially improved accuracy** — OOS MAPE fell from 7.6% to 6.0% by optimizing alpha/beta/gamma against out-of-sample error.
3. **Expect roughly 5-6% typical error** on a one-quarter-ahead forecast, but the model will lag genuine one-off spikes (e.g. the anomalous Q4 2025 quarter).

---

## Limitations

- **Small sample.** 13 quarters is the binding constraint; the model reduces how badly the data is used, not the data's fundamental thinness.
- **5 out-of-sample points is a small test.** Treat the 6.0% as indicative, not a guaranteed forward error rate.
- **Tuned parameters risk mild over-optimization** to the specific validation quarters.

---

## Reproducing / Tuning in the Workbook

The model is implemented with live, auditable spreadsheet formulas on the `Holt-Winters` sheet:

- **alpha / beta / gamma** and the **damping phi** are editable input cells — change them and every downstream forecast recomputes.
- **Level / Trend / Season / Fit** columns show each recurrence step.
- A **4-quarter forecast** and an **actual-vs-fitted-vs-forecast chart** are included.

---

*Methodology reference: Hyndman & Athanasopoulos, "Forecasting: Principles and Practice" — Holt-Winters seasonal method.*
<img width="854" height="2061" alt="image" src="https://github.com/user-attachments/assets/b9afe842-801a-4a87-9e4c-6fe2b592dd18" />
