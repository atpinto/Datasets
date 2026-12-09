# PICU severity score and mortality (score2013)

**Files:** `score2013.csv`, `score2013.sav`
**Dimensions:** 1768 rows × 11 columns

## Description

A paediatric intensive care unit (PICU / "UCIP") dataset (Portuguese labels)
recording early clinical status in the first 12–24 hours of admission
(apnoea, mechanical ventilation, CPAP, pupillary reaction, blood pressure and
temperature extremes, airway management) and discharge outcome. Used to
teach/validate a severity score for predicting PICU mortality via logistic
regression.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| sexo | Sex | 1 = Feminino, 2 = Masculino |
| peso | Weight (kg) | numeric |
| outcome | Clinical status at discharge | 1 = Vivo (alive), 2 = Falecido (died) |
| apneia | Apnoea in first 24h | 0 = Não, 1 = Sim |
| ventil | Mechanical ventilation in first hour | 0 = Não, 1 = Sim |
| hmedica | Prior medical history | 0 = none, 1 = present, 8 = unknown/not assessed |
| CPAP | CPAP in first hour | 0 = Não, 1 = Sim |
| Pupil | Pupillary reaction to light (≤1h) | 1 = fixed & dilated, 2 = other reaction |
| TAS12 | Minimum systolic BP, first 12h (mmHg) | numeric |
| temp12 | Maximum core temperature, first 12h (°C) | numeric |
| entub | Airway intubation status (≤1h) | 1 = none, 2 = ETT, 3 = other |

Sentinel codes (e.g. 3, 8, 9, 99, 999, 9999, 99999) represent "no
information" in the original Portuguese coding scheme — recode to `NA` before
analysis.
