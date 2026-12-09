# Serious bacterial infection in febrile children

**File:** `SBI.csv`
**Dimensions:** 2348 rows × 10 columns

## Description

Paediatric diagnostic dataset of young children (0–5 years) presenting with
fever, with duration of fever, white cell count, CRP and procalcitonin (PCT)
biomarkers, prior antibiotic use, and the final classification of serious
bacterial infection (SBI). Used to teach logistic/multinomial regression and
diagnostic-test evaluation (e.g. ROC curves for PCT/CRP as predictors of SBI).

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Subject ID | numeric |
| fever_hours | Duration of fever (hours) | numeric, 0–3360 |
| age | Age (years) | numeric, 0.01–5.0 |
| sex | Sex | M, F |
| wcc | White cell count | numeric, 0.24–58.7 |
| prevAB | Prior antibiotic use | No, Yes |
| sbi | Serious bacterial infection type | UTI, Pneu(monia), Bact(eraemia), NotApplicable |
| pct | Procalcitonin | numeric, 0.01–156.5 |
| crp | C-reactive protein | numeric, 0–429.9 |
