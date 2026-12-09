# Bone densitometry cohort (Portuguese hospital data)

**Files:** `bmd_drug.sav`, `BMD_weight.sav`, `BMD2.sav`
(see also `RM1/bmd_drug.md` for a cleaned, renamed 1077-row teaching subset)

## Description

Three related extracts from the same bone-density/osteoporosis research
database (Portuguese-language labels), examining hip/spine bone mineral
density (BMD), fracture status, and exposure to glucocorticoid or
anticonvulsant medication. Patients are linked across files by `pat_inde`.

### `bmd_drug.sav` — full scan-level database (10268 rows × 19 columns)

| Variable | Description | Type / values |
|---|---|---|
| d_r | Record ID | numeric |
| pat_inde | Patient ID | numeric |
| fractura | Fracture status | 1 = não fracturado (no fracture), 2 = fracturado (fracture) |
| height11 / weight11 | Height / weight (scaled units) | numeric |
| idade | Age (years) | numeric, 5–97 |
| sctype | Scan site | 1 = Spine, 2 = Left Hip, 3 = Right Hip, 6 = Left Wrist, 7 = Right Wrist |
| bmdtot11 | Total spine BMD, 1st exam | numeric |
| sex | Sex | 1 = F, 2 = M |
| peso / altura | Weight (kg) / height (cm) | numeric |
| bmi | BMI (note: stored in unusual scaled units, check before use) | numeric |
| bmdtot | Total hip BMD, 1st exam | numeric |
| bmd1 / bmd2 / bmd3 / bmd4 | Neck / trochanter / intertrochanteric / Ward's BMD, 1st exam | numeric |
| contr | Case/control status | 1 = Caso (case), 2 = Controlo (control), 3 = Não controlo |
| Medication | Medication exposure | 0 = none, 1 = glucocorticoids, 2 = anticonvulsant |

### `BMD_weight.sav` — reduced patient-level extract (190 rows × 15 columns)

Same variables as above minus `height11`/`weight11`/`bmdtot11`, intended as a
smaller teaching-sized sample with weight/height for regression exercises.

### `BMD2.sav` — trochanter BMD only (2688 rows × 7 columns)

| Variable | Description | Type / values |
|---|---|---|
| pat_inde | Patient ID | numeric |
| fractura | Fracture status | 1 = não fracturado, 2 = fracturado |
| sex | Sex | 1 = F, 2 = M |
| idade | Age at exam (years) | numeric, 30–97 |
| peso | Weight at exam (kg) | numeric |
| altura_m | Height (metres) | numeric |
| bmd | Trochanter bone mineral density | numeric |
