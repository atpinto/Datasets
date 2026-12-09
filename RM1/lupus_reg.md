# Bone mineral density in lupus patients

**File:** `lupus_reg.csv`
**Dimensions:** 66 rows × 8 columns

## Description

Hip bone mineral density (BMD) in 66 patients with systemic lupus
erythematosus (SLE), together with age, cumulative/ever steroid use, smoking,
and BMI — used to teach multiple linear regression with a mix of continuous
and binary predictors, and the clinical question of whether long-term steroid
therapy for lupus accelerates bone loss.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| patid | Patient ID | numeric |
| hipbmd | Hip bone mineral density | numeric, 716–1149 |
| age | Age (years) | numeric, 17.9–74.4 |
| ster_evr | Ever used steroids | 0/1 |
| durn_sle | Duration of SLE (years) | numeric |
| stertot | Total/cumulative steroid dose | numeric (missing for steroid-naive patients) |
| cigs | Current cigarette smoker | 0/1 |
| bmi | Body mass index | numeric, 16.4–42.4 |
