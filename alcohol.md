# Maternal alcohol consumption and pregnancy outcome

**File:** `alcohol.sav`
**Dimensions:** 454 rows × 57 columns

## Description

A detailed obstetric survey of maternal alcohol and tobacco consumption
before and during pregnancy, together with pregnancy/delivery/newborn
outcomes including fetal alcohol syndrome (FAS). Rich enough to support
logistic regression on several outcomes (stillbirth, prematurity, FAS,
congenital abnormality) with alcohol/smoking dose-response predictors.

## Data dictionary (selected key variables — see file for all 57)

| Variable | Description | Type / values |
|---|---|---|
| sernum | Serial number | numeric |
| hospital | Recruiting hospital | 1/2/3 = Hospital A/B/C |
| mage | Mother's age band | 1 = 13-20y … 4 = 36-55y |
| everdrnk | Ever drunk alcohol | 1 = no, 2 = yes |
| tbalc / tealc | Total alcohol/week before / in early pregnancy | numeric (units/week) |
| maxalc | Maximum "binge" amount during pregnancy | numeric |
| ncignow / ncigpreg / ncigb4 | Cigarettes/day now / in early pregnancy / before pregnancy | banded: 0, 1-9, >10 |
| ageduc | Age finished full-time education | banded |
| mht / mwt0 / mwtadm | Maternal height / pre-pregnancy weight / admission weight | numeric |
| pht | Paternal height | numeric |
| prevpreg | Previous pregnancies | 1 = primipara, 2 = multipara |
| gestlmp | Gestational age (from LMP) | numeric (weeks) |
| delivery | Mode of delivery | coded |
| abortion | Pregnancy aborted | 1 = no, 2 = yes |
| sex | Sex of baby | 0 = female, 1 = male |
| stillbth | Stillbirth | 1 = no, 2 = yes |
| birthwt | Birth weight | numeric |
| chl | Crown-heel length | numeric |
| ofc | Head (occipito-frontal) circumference | numeric |
| apgar1 / apgar5 | Apgar scores at 1 / 5 minutes | numeric |
| fabnorm | Any abnormality at birth | 1 = no, 2 = yes |
| outcome | Pregnancy outcome | 1 = newborn analysed, 2 = abortion, 3 = stillbirth |
| prem | Premature birth | 0 = no, 1 = yes |
| cignow / cigpreg / cigb4 | Current / in-pregnancy / pre-pregnancy smoking | 1 = no, 2 = yes |
| fas | Fetal alcohol syndrome | 1 = no, 2 = yes |
| alcd / alcb | Banded alcohol/week during / before pregnancy | 1 = 0, 2 = 1-70, 3 = 71-140, 4 = >141 |

Most variables use a sentinel "missing" code (e.g. 9, 99, 999, 9999) which
`haven::read_sav()` will *not* automatically convert to `NA` — check the value
labels for each variable before analysis. Many other detailed fields
(education type, residence, last-menstrual-period date parts, etc.) are also
present; inspect with `View()`/`str()` after loading.
