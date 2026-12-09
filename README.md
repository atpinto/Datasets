# Datasets

Teaching datasets used across my courses and repositories, hosted here so students
can load them directly from R by URL — no downloading files, no local-path issues.

Every dataset is now available as `.csv` — if the original file was Stata
(`.dta`), SPSS (`.sav`) or Excel (`.xls`), a plain CSV version sits next to it
with the same name. Categorical variables keep their text labels (e.g.
`"placebo"`/`"hormone therapy"`) where the original coding was truly
categorical; continuous variables stay numeric even if the source file had a
stray "missing" value label attached. So for teaching, `read.csv()` alone is
enough for every dataset — the other formats are kept for completeness.

## How to use in R

Every file in this repo has a permanent "raw" URL of the form:

```
https://raw.githubusercontent.com/atpinto/Datasets/main/<path-to-file>
```

For example, `RM1/hersdata.csv` lives at:
`https://raw.githubusercontent.com/atpinto/Datasets/main/RM1/hersdata.csv`

### CSV files

```r
df <- read.csv("https://raw.githubusercontent.com/atpinto/Datasets/main/RM1/hersdata.csv")
```

### Stata files (.dta)

```r
library(haven)
df <- read_dta("https://raw.githubusercontent.com/atpinto/Datasets/main/RM1/hersdata.dta")
```

### SPSS files (.sav)

```r
library(haven)
df <- read_sav("https://raw.githubusercontent.com/atpinto/Datasets/main/BMD2.sav")
```

### Excel files (.xls / .xlsx)

`readxl` cannot read directly from a URL, so download to a temp file first:

```r
library(readxl)
tmp <- tempfile(fileext = ".xls")
download.file("https://raw.githubusercontent.com/atpinto/Datasets/main/RM1/hersdata.xls",
              tmp, mode = "wb")
df <- read_excel(tmp)
```

## Structure

- `RM1/` — datasets for *Regression Modelling for Biostatistics 1*
- Root-level files — shared/general teaching datasets (SPSS/CSV)

Every dataset below has a matching `.md` file (same name, next to the data)
with a short description and a full variable-by-variable data dictionary —
follow the link in the table.

## Contents

### RM1/

| Dataset | File(s) | Format | Dictionary |
|---|---|---|---|
| HERS (full cohort) | hersdata.csv / .dta / .xls | CSV / Stata / Excel | [hersdata.md](RM1/hersdata.md) |
| HERS (276-row subsample) | hers_subset.csv / .dta, hers_subset_old.csv / .dta | CSV / Stata | [hers_subset.md](RM1/hers_subset.md) |
| HERS (10-row toy subset) | hers_small.csv / .dta | CSV / Stata | [hers_small.md](RM1/hers_small.md) |
| WCGS | wcgs.csv / .dta | CSV / Stata | [wcgs.md](RM1/wcgs.md) |
| Birth outcomes | birth.csv / .dta | CSV / Stata | [birth.md](RM1/birth.md) |
| Triceps skinfold vs age | triceps.csv / .dta | CSV / Stata | [triceps.md](RM1/triceps.md) |
| Lung function (children) | lungfun.csv / .dta | CSV / Stata | [lungfun.md](RM1/lungfun.md) |
| FEV, age & smoking | lung.csv | CSV | [lung.md](RM1/lung.md) |
| Medical care utilization | medcare.csv / .dta | CSV / Stata | [medcare.md](RM1/medcare.md) |
| Oral contraceptives & MI | infarct.csv / .dta | CSV / Stata | [infarct.md](RM1/infarct.md) |
| Simulated heteroscedasticity | het.csv / .dta | CSV / Stata | [het.md](RM1/het.md) |
| Simulated assumptions exercise | assumptions.csv | CSV | [assumptions.md](RM1/assumptions.md) |
| Bootstrap replicate coefficients | all_replicates.csv / .dta | CSV / Stata | [all_replicates.md](RM1/all_replicates.md) |
| Brain vs body weight (62 species) | brain_all.csv / .dta | CSV / Stata | [brain_all.md](RM1/brain_all.md) |
| Bone density in lupus | lupus_reg.csv | CSV | [lupus_reg.md](RM1/lupus_reg.md) |
| Serious bacterial infection | SBI.csv | CSV | [SBI.md](RM1/SBI.md) |
| Bone density & medication (teaching subset) | bmd_drug.csv | CSV | [bmd_drug.md](RM1/bmd_drug.md) |
| Tiny toy regression | test_data.csv / .dta | CSV / Stata | [test_data.md](RM1/test_data.md) |

### Root

| Dataset | File(s) | Format | Dictionary |
|---|---|---|---|
| Low birth weight (Hosmer & Lemeshow) | lowbwt.csv / .sav (+ RM1/lowbwt.csv) | CSV / SPSS | [lowbwt.md](lowbwt.md) |
| UIS drug treatment (Hosmer & Lemeshow) | UIS.csv / .sav | CSV / SPSS | [UIS.md](UIS.md) |
| CHD vs age (Hosmer & Lemeshow) | chd.csv / .sav | CSV / SPSS | [chd.md](chd.md) |
| Body fat % (Johnson 1996) | fat.csv / .sav | CSV / SPSS | [fat.md](fat.md) |
| Maternal alcohol & pregnancy outcome | alcohol.csv / .sav | CSV / SPSS | [alcohol.md](alcohol.md) |
| Bone densitometry cohort | bmd_drug.csv/.sav, BMD_weight.csv/.sav, BMD2.csv/.sav | CSV / SPSS | [bmd_study.md](bmd_study.md) |
| Child development at 3 years | Dev3yr.csv / .sav | CSV / SPSS | [Dev3yr.md](Dev3yr.md) |
| Kidney transplant eGFR follow-up | egfr.csv / EGFR.sav | CSV / SPSS | [egfr.md](egfr.md) |
| PICU severity score (score2013) | score2013.csv / .sav | CSV / SPSS | [score2013.md](score2013.md) |
| School children BP & body composition | tas_child.csv/.sav, tas_child2.csv/.sav | CSV / SPSS | [tas_child.md](tas_child.md) |
| Blood pressure vs age/weight | tas_tad.csv / .sav | CSV / SPSS | [tas_tad.md](tas_tad.md) |
| PRISM score & PICU length of stay | UCIP_PRISM.csv / .sav | CSV / SPSS | [UCIP_PRISM.md](UCIP_PRISM.md) |

Also present: `hers_subset.csv` / `.sav` at the repository root — a duplicate of
the HERS 276-row subsample described in [RM1/hers_subset.md](RM1/hers_subset.md).
