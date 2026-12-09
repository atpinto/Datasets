# Birth outcomes

**Files:** `birth.csv`, `birth.dta`
**Dimensions:** 141 rows × 15 columns

## Description

Obstetric dataset of 141 deliveries recording maternal, labour and neonatal
characteristics — used to teach multiple linear regression (e.g. birth weight
vs. gestational age/parity) and logistic regression (e.g. admission to a
neonatal care unit).

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| age | Maternal age (years) | numeric, 17–43 |
| parity | Number of previous pregnancies | numeric, 0–7 |
| gestage | Gestational age (weeks) | numeric, 30.4–44.7 |
| apgar1 | Apgar score at 1 minute | numeric, 1–9 |
| apgar5 | Apgar score at 5 minutes | numeric, 4–10 |
| weight | Birth weight (kg) | numeric, 0.86–4.4 |
| head | Head circumference (cm) | numeric |
| length | Birth length (cm) | numeric |
| gender | Baby's sex | 1/2 |
| induct | Labour induced | 0/1 |
| mecliqur | Meconium liquor present | 0/1 |
| normal.del | Normal (vaginal, non-instrumental) delivery | 0/1 |
| forceps | Forceps delivery | 0/1 |
| admit.nc | Admitted to neonatal care | 0/1 |
