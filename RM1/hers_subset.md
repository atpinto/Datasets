# HERS — random subsample (n=276)

**Files:** `hers_subset.csv`, `hers_subset.dta`, `hers_subset_old.dta`
**Dimensions:** 276 rows × 37–38 columns

## Description

A random subsample of 276 women drawn from the full HERS trial cohort (see
`hersdata.md`), used in *Regression Methods in Biostatistics* (Vittinghoff et al.)
for exercises where the full 2763-row dataset would be unwieldy. `hers_subset_old.dta`
is an earlier extract with identical variables and values. The `.csv`/`.dta`
versions differ slightly in how a few variables are coded (e.g. `HDL1` is numeric
in the `.dta` but stored as text in the `.csv`; `globrat` has an extra blank/NA
category in the `.csv`), so prefer the `.dta` for clean labelled factors.

## Data dictionary

Same variables and meaning as `hersdata.md` (HT, age, raceth, nonwhite, smoking,
drinkany, exercise, physact, globrat, poorfair, medcond, htnmeds, statins,
diabetes, dmpills, insulin, weight, BMI, waist, WHR, glucose, weight1, BMI1,
waist1, WHR1, glucose1, tchol, LDL, HDL, TG, tchol1, LDL1, HDL1, TG1, SBP, DBP,
age10) — this file is just a 276-row sample of the same HERS cohort.
