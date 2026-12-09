# UIS — drug-treatment follow-up (Hosmer & Lemeshow)

**Files:** `UIS.csv`, `UIS.sav`
**Dimensions:** 575 rows × 11–12 columns

## Description

The UIS (University of Illinois at Chicago drug treatment) dataset from
Hosmer, Lemeshow & May, *Applied Survival Analysis* — a classic dataset
relating demographic and drug-history characteristics to remaining
drug-free, used to teach logistic regression and (with the time-to-relapse
version) survival analysis.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Subject ID | numeric |
| age | Age at enrollment (years) | numeric, 20–56 |
| beck | Beck Depression Inventory score at admission | numeric, 0–54 |
| ivhx | IV drug use history at admission | 1 = never, 2 = previous, 3 = recent |
| ndrgtx | Number of prior drug treatments | numeric, 0–40 |
| race | Race | 0 = white, 1 = other |
| treat | Treatment randomization arm | 0 = short, 1 = long |
| site | Treatment site | 0 = site A, 1 = site B |
| dfree | Remained drug-free for 12 months | 0 = otherwise, 1 = remained drug free (outcome) |
| ndrgtx_cat | Prior treatments, dichotomized | 1 = ≤3, 2 = >3 |
| age_cat | Age, dichotomized | 1 = ≤30, 2 = >30 |
