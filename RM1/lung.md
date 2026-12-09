# FEV — lung function, age and smoking in children

**File:** `lung.csv`
**Dimensions:** 615 rows × 7 columns

## Description

A well-known teaching dataset (often called the "fev" dataset, after Tager et
al.'s East Boston childhood respiratory study, as reproduced in Rosner's
*Fundamentals of Biostatistics*) relating forced expiratory volume (FEV) to
age, height, sex and smoking status in children and adolescents. Used to show
that current smokers appear to have *higher* average FEV than non-smokers
until age and height are controlled for — a teaching example of confounding.

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| id | Subject ID | numeric |
| age | Age (years) | numeric, 6–19 |
| fev | Forced expiratory volume (litres) | numeric |
| height | Height (cm) | numeric |
| sex | Sex | female, male |
| smoke | Smoking status | "non-current smoker", "current smoker" |
| logfev | log(fev) | numeric |
