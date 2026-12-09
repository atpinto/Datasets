# PRISM score and PICU length of stay

**Files:** `UCIP_PRISM.csv`, `UCIP_PRISM.sav`
**Dimensions:** 812 rows × 3–4 columns

## Description

Links the PRISM (Pediatric Risk of Mortality) severity score, measured at
admission across three Portuguese PICUs ("UCIP"), to the (log-transformed)
length of ICU stay. Used to teach linear regression with a log-transformed
outcome.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| P1 | PICU centre | 1 = Coimbra, 2 = Lisboa, 3 = Porto |
| PRISM | PRISM severity-of-illness score | numeric, 4–58 |
| Log_tempo_intern | log(length of ICU stay) | numeric |
