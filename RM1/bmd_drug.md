# Bone mineral density and medication use (teaching subset)

**File:** `bmd_drug.csv`
**Dimensions:** 1077 rows × 16 columns

## Description

A cleaned, patient-level teaching extract from a bone densitometry cohort
examining whether glucocorticoid or anticonvulsant medication use is
associated with lower bone mineral density (BMD) and fracture risk at
multiple skeletal sites. This is a recoded subset of the larger Portuguese
osteoporosis database found at the repository root (`bmd_drug.sav`,
`BMD_weight.sav`, `BMD2.sav` — see `../bmd_study.md`), renamed to English
variable names for teaching.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Scan/record ID | numeric |
| pat_inde | Patient ID | numeric |
| age | Age (years) | numeric, 36–89 |
| sex | Sex | M, F |
| sctype | Scan site | "Spine" (single level in this extract) |
| fracture | Fracture status | "no fracture", "fracture" |
| weight_kg | Weight (kg) | numeric |
| height_cm | Height (cm) | numeric |
| bmdtot_hip | Total hip BMD | numeric |
| bmd_neck | Femoral neck BMD | numeric |
| bmd_troch | Trochanter BMD | numeric |
| bmd_inter | Intertrochanteric BMD | numeric |
| bmd_wards | Ward's triangle BMD | numeric |
| bmdtot_spine | Total spine BMD | numeric |
| medication | Medication exposure | "No medication", "Anticonvulsant", "Glucocorticoids" |
| waiting_time | Waiting time (days, scan scheduling) | numeric, 3–107 |
