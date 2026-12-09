# HERS — random 10% subsample (n=276)

**Files:** `hers_subset.csv`, `hers_subset.dta`, `hers_subset_old.csv`, `hers_subset_old.dta`
**Dimensions:** 276 rows × 37 variables (the `.csv` also has an unnamed first column holding the row number 1–276)

## Description

This is a 10% random sample of HERS: 276 of the 2,763 women in the Heart and
Estrogen/progestin Replacement Study. HERS was a randomised, double-blind, placebo-controlled
trial of hormone therapy (estrogen plus progestin) for preventing further
coronary heart disease events in postmenopausal women with established coronary
disease. The full cohort is described in `hersdata.md`. The sample was drawn in
Stata from `hersdata.dta` with `set seed 90896` followed by `sample 10`, so the
same 276 women can be reproduced from the full data. It is used in
*Regression Methods in Biostatistics* (Vittinghoff et al.) and in RM1 for
examples where the full dataset would be unwieldy.

`hers_subset_old` is an earlier extract with the same women and values.

In the `.csv`, categorical variables are stored as text labels (for example
`HT` is `"placebo"` or `"hormone therapy"`, not 0/1), so compare against the
label in R: `hers_subset$HT == "hormone therapy"`. The `.dta` stores the same
variables as numeric codes with value labels attached. Missing values are `NA`
in the `.csv`.

## Data dictionary

Values below are as stored in `hers_subset.csv`. Ranges are the observed
minimum and maximum in this sample.

| Variable | Description | Type / values (in the .csv) |
|---|---|---|
| HT | Random assignment to hormone therapy | "placebo", "hormone therapy" |
| age | Age (years) | numeric, 45–79 |
| raceth | Race/ethnicity | "White", "African American", "Other" |
| nonwhite | Non-white race/ethnicity | "no", "yes" |
| smoking | Current smoker | "no", "yes" |
| drinkany | Any current alcohol consumption | "no", "yes" |
| exercise | Exercises at least 3 times a week | "no", "yes" |
| physact | Physical activity compared with women the same age | "much less active", "somewhat less active", "about as active", "somewhat more active", "much more active" |
| globrat | Self-reported overall health | "poor", "fair", "good", "very good", "excellent" (1 missing) |
| poorfair | Poor or fair self-reported health | "no", "yes" (1 missing) |
| medcond | Other serious medical conditions (self-report) | 0 = no, 1 = yes |
| htnmeds | Takes antihypertensive medication | "no", "yes" |
| statins | Takes a statin | "no", "yes" |
| diabetes | Diabetes | "no", "yes" |
| dmpills | Takes oral diabetes medication | "no", "yes" |
| insulin | Takes insulin | "no", "yes" |
| weight | Weight (kg) | numeric, 43–127 |
| BMI | Body mass index (kg/m²) | numeric, 18.0–46.5 |
| waist | Waist circumference (cm) | numeric, 59–139.7 |
| WHR | Waist-to-hip ratio | numeric, 0.63–1.14 |
| glucose | Fasting glucose (mg/dL) | numeric, 62–264 |
| weight1 | Weight at year 1 (kg) | numeric, 43.1–116 (13 missing) |
| BMI1 | BMI at year 1 (kg/m²) | numeric, 18.1–45.0 (13 missing) |
| waist1 | Waist circumference at year 1 (cm) | numeric, 62–135.8 (13 missing) |
| WHR1 | Waist-to-hip ratio at year 1 | numeric, 0.70–1.11 (13 missing) |
| glucose1 | Fasting glucose at year 1 (mg/dL) | numeric, 42–409 (13 missing) |
| tchol | Total cholesterol (mg/dL) | numeric, 110–437 |
| LDL | LDL cholesterol (mg/dL) | numeric, 49.8–365.2 (1 missing) |
| HDL | HDL cholesterol (mg/dL) | numeric, 26–119 (1 missing) |
| TG | Triglycerides (mg/dL) | numeric, 40–332 |
| tchol1 | Total cholesterol at year 1 (mg/dL) | numeric, 92–411 (13 missing) |
| LDL1 | LDL cholesterol at year 1 (mg/dL) | numeric, 34.6–237.6 (14 missing) |
| HDL1 | HDL cholesterol at year 1 (mg/dL) | numeric, 22–88 (14 missing) |
| TG1 | Triglycerides at year 1 (mg/dL) | numeric, 45–675 (13 missing) |
| SBP | Systolic blood pressure (mmHg) | numeric, 87–198 |
| DBP | Diastolic blood pressure (mmHg) | numeric, 51–100 |
| age10 | Age in decades (age / 10) | numeric, 4.5–7.9 |

Variables ending in `1` are the same measurement repeated at the year-1
follow-up visit; the 13–14 missing values are women without a year-1
measurement.
