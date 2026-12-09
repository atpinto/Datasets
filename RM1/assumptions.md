# Simulated regression-assumptions exercise

**File:** `assumptions.csv`
**Dimensions:** 100 rows × 6 columns

## Description

A simulated dataset (n=100) with one set of predictors (`x1` continuous,
`x2` binary) and four alternative outcomes `y1`–`y4`, each apparently
generated to satisfy or violate a different classical linear-regression
assumption (linearity, constant variance, normality of errors,
independence). Intended for an in-class exercise where students regress each
`y` on `x1`/`x2` and diagnose which assumption breaks down from the residual
plots.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| y1 | Outcome variant 1 | numeric, 0.9–4.9 |
| y2 | Outcome variant 2 | numeric, -0.35–1.9 |
| y3 | Outcome variant 3 | numeric, -0.47–1.6 |
| y4 | Outcome variant 4 | numeric, -0.04–1.8 |
| x1 | Continuous predictor | numeric, 0–1 |
| x2 | Binary predictor | 0/1 |
