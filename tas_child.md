# School-children blood pressure and body composition

**Files:** `tas_child.sav`, `tas_child2.sav`
**Dimensions:** 1752 rows; `tas_child.sav` has 10 columns, `tas_child2.sav` (a superset) has 19

## Description

A school-based survey (Portuguese labels) of children's growth, blood
pressure and body composition. `tas_child.sav` covers basic anthropometry and
blood pressure; `tas_child2.sav` adds skinfold thickness, lipid profile, and
derived body-composition estimates (% fat, fat mass, lean mass via the
Slaughter equations). Students are linked across both files by `cod`.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| cod | Student code | numeric |
| datan | Date of birth | date |
| datact | Date of testing | date |
| idade | Age at testing | numeric |
| sexo | Sex | 1 = masc. (male), 2 = fem. (female) |
| peso1 | Weight, 1st measurement | numeric |
| altura1 | Height, 1st measurement | numeric |
| tas1 | Systolic blood pressure | numeric |
| tad1 | Diastolic blood pressure | numeric |
| tam1 | Mean arterial pressure | numeric (`tas_child.sav` only) |
| triskf1 | Triceps skinfold, 1st measurement | numeric (`tas_child2.sav` only) |
| bicskf1 | Biceps skinfold, 1st measurement | numeric |
| silskf1 / silskf2 | Suprailiac skinfold, measurements 1 & 2 | numeric |
| ctmg1 | Total cholesterol (mg/dL) | numeric |
| ctmm1 | Total cholesterol (mmol/L) | numeric |
| tg1 | Triglycerides (mmol/L) | numeric |
| pg1 | % body fat (Slaughter equation) | numeric |
| mg1 | Fat mass (kg) | numeric |
| mm1 | Lean mass (kg) | numeric |

The sentinel code `9999999` denotes missing/"Sem Informação" throughout.
