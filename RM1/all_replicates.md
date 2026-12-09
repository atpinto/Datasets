# Bootstrap replicate regression coefficients

**File:** `all_replicates.dta`
**Dimensions:** 1000 rows × 4 columns

## Description

1000 bootstrap-replicate estimates of four regression coefficients (`b0`–`b3`)
from some underlying model fit (variable labels `r(b0)`…`r(b3)` indicate they
were saved from Stata's `bootstrap` command). Intended for teaching
bootstrap standard errors and percentile confidence intervals — students plot
the sampling distribution of each coefficient across replicates.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| b0 | Bootstrap replicate of intercept | numeric, 36.1–58.3 |
| b1 | Bootstrap replicate of coefficient 1 | numeric, -0.58–-0.20 |
| b2 | Bootstrap replicate of coefficient 2 | numeric, 0.07–0.33 |
| b3 | Bootstrap replicate of coefficient 3 | numeric, 2.7–6.3 |
