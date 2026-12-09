# Medical care utilization (office visits)

**Files:** `medcare.csv`, `medcare.dta`
**Dimensions:** 4406 rows × 7 columns

## Description

Health-care utilization counts for elderly individuals, in the style of the
well-known Deb & Trivedi (1997) US National Medical Expenditure Survey
analysis — the classic dataset for teaching Poisson and negative-binomial
regression for count outcomes (number of physician office visits). Note:
`age` here is coded in decades (range 6.6–10.9, i.e. ages ~66–109 /10), so
rescale (`age*10`) if you want age in years.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| PID / pid | Subject ID | numeric |
| ofp | Number of office-based physician visits | numeric, 0–89 (count outcome) |
| healthpoor | Self-reported poor health | 0/1 |
| male | Sex | 0 = female, 1 = male |
| age | Age in decades (age/10) | numeric, 6.6–10.9 |
| married | Married | 0/1 |
| school | Years of education | numeric, 0–18 |
