# Kidney transplant follow-up (eGFR, graft/patient survival)

**Files:** `egfr.csv`, `EGFR.sav`
**Dimensions:** 15169 rows × 60 columns

## Description

A large kidney-transplant registry extract tracking estimated glomerular
filtration rate (eGFR, and its component serum creatinine) at repeated
post-transplant time points — from 1 month out to 40 years — alongside
recipient demographics, comorbidities, transplant/failure/death dates and
cause of death. Suited to teaching longitudinal data analysis (repeated eGFR
measures) and survival analysis (time to graft failure or death). Dates are
stored as text in the `.csv` and as true `Date` values in the `.sav`.

## Data dictionary (selected — 60 columns total, mostly repeated-measure creatinine/eGFR)

| Variable | Description | Type / values |
|---|---|---|
| id | Patient ID | text |
| sex | Sex | F, M |
| txdate | Transplant date | date |
| faildate | Graft failure date | date |
| sc1m, sc2m, sc3m, sc6m, sc1y, sc2y, sc3y, sc5y, sc7y, sc10y, sc15y, sc20y, sc25y, sc30y, sc35y, sc40y | Serum creatinine at 1 month … 40 years post-transplant | numeric |
| egfr_sc1m … egfr_sc40y | Estimated GFR at the same time points | numeric |
| state | Current state/status code | numeric, 1–9 |
| died | Died | 0/1 |
| causdeth | Cause-of-death code | numeric |
| deathdate | Date of death | date |
| death6cat | Cause of death, 6-category grouping | numeric |
| rrtdate | Date renal replacement therapy started | date |
| race | Race code | numeric |
| age | Age at extract/analysis | numeric, 0–80 |
| cig | Smoking status | N/F/C/U |
| ht | Hypertension | Y/N/U |
| immuno | Immunosuppression flag | Y/N/X |
| lung, coronary, pvd, cvd | Lung / coronary / peripheral vascular / cerebrovascular disease | N/S/Y |
| diabetes | Diabetes status | N/Q/P/O |
| followend | End of follow-up date | date |
| txstart1a / txenddate1a | Transplant episode start / end date | date |
| txstate1a | Transplant state code | numeric |
| txage1 | Age at transplant | numeric |
| disease | Primary renal disease code | numeric |
| disothr | Primary renal disease, free text | text |
| txstop1a | Reason transplant stopped (code) | numeric |

Many `sc*`/`egfr_sc*` columns are sparsely populated at later time points
(fewer patients have 20+ years of follow-up) — check `missing` counts before
modelling.
