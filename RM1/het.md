# Simulated heteroscedasticity example

**Files:** `het.csv`, `het.dta`
**Dimensions:** 400 rows × 3–4 columns

## Description

A simulated dataset (n=400) designed so that the error variance of `y`
increases with the predictor `x1`, used to teach how to detect heteroscedasticity
(e.g. via a residuals-vs-fitted plot or Breusch-Pagan test) and how a binary
covariate `x2` interacts with that pattern.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| y | Simulated continuous outcome | numeric, -9.7–14.1 |
| x1 | Continuous predictor | numeric, -3.0–3.0 |
| x2 | Binary predictor | 0/1 |
