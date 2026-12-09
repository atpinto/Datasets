# HERS — Heart and Estrogen/progestin Replacement Study (full cohort)

**Files:** `hersdata.csv`, `hersdata.dta`, `hersdata.xls` (same data, three formats)
**Dimensions:** 2763 rows × 37 columns

## Description

Baseline data from the Heart and Estrogen/progestin Replacement Study (HERS), a
randomized, double-blind, placebo-controlled secondary-prevention trial testing
whether hormone therapy (estrogen + progestin) reduces coronary heart disease
events in postmenopausal women who already had CHD. This is the dataset used
throughout Vittinghoff, Glidden, Shiboski & McCulloch, *Regression Methods in
Biostatistics*, and is one of the most widely used teaching datasets for linear
and logistic regression. See also `hers_subset.md` (a 276-row random subsample)
and `hers_small.md` (a 10-row toy subset).

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| HT | Random assignment to hormone therapy | 0 = placebo, 1 = hormone therapy |
| age | Age in years | numeric, 44–79 |
| raceth | Race/ethnicity | 1 = White, 2 = African American, 3 = Other |
| nonwhite | Non-white race/ethnicity | 0 = no, 1 = yes |
| smoking | Current smoker | 0 = no, 1 = yes |
| drinkany | Any current alcohol consumption | 0 = no, 1 = yes |
| exercise | Exercise ≥3 times/week | 0 = no, 1 = yes |
| physact | Comparative physical activity | 1 = much less active … 5 = much more active |
| globrat | Self-reported overall health | 1 = poor … 5 = excellent |
| poorfair | Poor/fair self-reported health | 0 = no, 1 = yes |
| medcond | Other serious conditions (self-report) | 0/1 |
| htnmeds | Anti-hypertensive medication use | 0 = no, 1 = yes |
| statins | Statin use | 0 = no, 1 = yes |
| diabetes | Diabetes | 0 = no, 1 = yes |
| dmpills | Oral diabetes medication (self-report) | 0 = no, 1 = yes |
| insulin | Insulin use (self-report) | 0 = no, 1 = yes |
| weight | Weight (kg) | numeric, 37.5–132 |
| BMI | Body mass index (kg/m²) | numeric, 15.2–54.1 |
| waist | Waist circumference (cm) | numeric |
| WHR | Waist/hip ratio | numeric |
| glucose | Fasting glucose (mg/dl) | numeric |
| weight1 | Weight at year 1 (kg) | numeric |
| BMI1 | BMI at year 1 | numeric |
| waist1 | Waist at year 1 (cm) | numeric |
| WHR1 | Waist/hip ratio at year 1 | numeric |
| glucose1 | Fasting glucose at year 1 | numeric |
| tchol | Total cholesterol (mg/dl) | numeric |
| LDL | LDL cholesterol (mg/dl) | numeric |
| HDL | HDL cholesterol (mg/dl) | numeric |
| TG | Triglycerides (mg/dl) | numeric |
| tchol1 | Total cholesterol at year 1 | numeric |
| LDL1 | LDL at year 1 | numeric |
| HDL1 | HDL at year 1 | numeric |
| TG1 | Triglycerides at year 1 | numeric |
| SBP | Systolic blood pressure | numeric |
| DBP | Diastolic blood pressure | numeric |
| age10 | Age in decades (age/10) | numeric, 4.4–7.9 |

Variables suffixed `1` are the same measurement repeated at the year-1 follow-up visit.
