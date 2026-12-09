# Datasets

Teaching datasets used across my courses and repositories, hosted here so students
can load them directly from R by URL — no downloading files, no local-path issues.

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

## Contents

### RM1/

| File | Format |
|---|---|
| all_replicates.dta | Stata |
| assumptions.csv | CSV |
| birth.csv / birth.dta | CSV / Stata |
| bmd_drug.csv | CSV |
| brain_all.dta | Stata |
| hers_small.dta | Stata |
| hers_subset.csv / hers_subset.dta | CSV / Stata |
| hers_subset_old.dta | Stata |
| hersdata.csv / hersdata.dta / hersdata.xls | CSV / Stata / Excel |
| het.csv / het.dta | CSV / Stata |
| infarct.csv / infarct.dta | CSV / Stata |
| lowbwt.csv | CSV |
| lung.csv | CSV |
| lungfun.csv / lungfun.dta | CSV / Stata |
| lupus_reg.csv | CSV |
| medcare.csv / medcare.dta | CSV / Stata |
| SBI.csv | CSV |
| test_data.dta | Stata |
| triceps.csv / triceps.dta | CSV / Stata |
| wcgs.csv / wcgs.dta | CSV / Stata |

### Root

| File | Format |
|---|---|
| alcohol.sav | SPSS |
| bmd_drug.sav / BMD_weight.sav / BMD2.sav | SPSS |
| chd.sav | SPSS |
| Dev3yr.sav | SPSS |
| egfr.csv / EGFR.sav | CSV / SPSS |
| fat.csv / fat.sav | CSV / SPSS |
| hers_subset.sav | SPSS |
| lowbwt.sav | SPSS |
| score2013.csv / score2013.sav | CSV / SPSS |
| tas_child.sav / tas_child2.sav | SPSS |
| tas_tad.csv / tas_tad.sav | CSV / SPSS |
| UCIP_PRISM.csv / UCIP_PRISM.sav | CSV / SPSS |
| UIS.csv / UIS.sav | CSV / SPSS |
