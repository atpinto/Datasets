# Low birth weight

**Files:** `lowbwt.csv`, `lowbwt.dta`
**Dimensions:** 189 rows × 11 columns

## Description

Births at Baystate Medical Center, Springfield, Massachusetts, in 1986, from a
study of risk factors for giving birth to a low birth weight baby (less than
2500 g). Published in Hosmer, Lemeshow and Sturdivant, *Applied Logistic
Regression*. Used in RM1 for linear regression of birth weight (`bwt`) and for
logistic regression of low birth weight (`low`).

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Identification code | numeric |
| low | Low birth weight (bwt < 2500 g) | 0 = no, 1 = yes |
| age | Mother's age (years) | numeric, 14–45 |
| lwt | Mother's weight at last menstrual period (pounds) | numeric, 80–250 |
| race | Mother's race | 1 = white, 2 = black, 3 = other |
| smoke | Smoked during pregnancy | 0 = no, 1 = yes |
| ptl | Number of previous premature labours | numeric, 0–3 |
| ht | History of hypertension | 0 = no, 1 = yes |
| ui | Uterine irritability | 0 = no, 1 = yes |
| ftv | Number of physician visits in the first trimester | numeric, 0–6 |
| bwt | Birth weight (grams) | numeric, 709–4990 |
