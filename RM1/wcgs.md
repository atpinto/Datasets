# WCGS — Western Collaborative Group Study

**Files:** `wcgs.csv`, `wcgs.dta`
**Dimensions:** 3154 rows × 18–19 columns

## Description

Data from the Western Collaborative Group Study, a classic prospective cohort
study of coronary heart disease (CHD) risk factors in healthy middle-aged
working men, famous for establishing the "Type A behaviour pattern" as a risk
factor for CHD. Also used extensively in Vittinghoff et al., *Regression
Methods in Biostatistics*, to teach logistic regression.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Subject ID | numeric |
| age | Age (years) | numeric, 39–59 |
| height | Height (inches) | numeric |
| weight | Weight (lbs) | numeric |
| bmi | Body mass index | numeric |
| sbp | Systolic blood pressure | numeric |
| dbp | Diastolic blood pressure | numeric |
| chol | Cholesterol (mg/dl) | numeric |
| ncigs | Cigarettes smoked per day | numeric |
| smoke | Current smoker | 0/1 |
| arcus | Corneal arcus senilis present | 0/1 |
| behpat / behpat_type | Behaviour pattern (4-level) | A1, A2, B3, B4 |
| dibpat / dibpat_type | Dichotomized behaviour pattern | Type A, Type B |
| agec / agec_type | Age category | bands, e.g. 35-40 … 56-60 |
| chd69 | CHD event by end of follow-up (1969) | 0 = no, 1 = yes |

`behpat`/`dibpat` and `agec` are the numeric codes underlying the `_type` label
columns.
