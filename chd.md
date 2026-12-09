# CHD vs age (Hosmer & Lemeshow)

**File:** `chd.sav`
**Dimensions:** 100 rows × 4 columns

## Description

The textbook example from Hosmer & Lemeshow, *Applied Logistic Regression*,
relating age to presence/absence of coronary heart disease (CHD) in 100
subjects. Used as the very first introduction to logistic regression and to
the age-grouped empirical-logit plot. (Value labels in this file are in
Portuguese: "sem doenca" = no disease, "com doenca" = has disease.)

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Subject ID | numeric, 1–100 |
| age | Age (years) | numeric, 20–69 |
| chd | Coronary heart disease | 0 = no ("sem doenca"), 1 = yes ("com doenca") |
| age_cat | Age band | 1 = <30 … 8 = ≥60 (8 categories) |
