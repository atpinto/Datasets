# Brain weight vs body weight across species

**File:** `brain_all.dta`
**Dimensions:** 62 rows × 3 columns

## Description

Average body weight and brain weight for 62 mammal species — a classic
cross-species allometric-scaling dataset (the same data appear in Allison &
Cicchetti 1976 and in Hand et al., *A Handbook of Small Data Sets*). Widely
used to teach why both variables need a log-transformation before fitting a
linear regression (body/brain weight span several orders of magnitude, from
shrews to elephants), and to illustrate the effect of influential points
(e.g. elephants, dinosaurs if included).

## Data dictionary

| Variable | Description | Type / values |
|---|---|---|
| animal | Species name | text, 62 unique species |
| bodywgt | Body weight (kg) | numeric, 0.005–6654 |
| brainwgt | Brain weight (g) | numeric, 0.14–5712 |
