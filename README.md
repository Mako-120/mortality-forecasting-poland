# Mortality Rate forecasting in Poland — Lee-Carter Model (1989–2023)

A university project exploring stochastic mortality modelling in Poland using the Lee-Carter framework. Built as part of my actuarial science studies at Politechnika Wrocławska.

---

## What this project does

This notebook models how mortality rates in Poland have changed across 8 age groups over 35 years (1989–2023), and forecasts them through 2033.

The analysis has four parts:

1. **Descriptive analysis** — age-specific mortality rates on a log scale, showing the dramatic improvement in survivorship after 1989.
2. **Lee-Carter decomposition** — SVD-based extraction of α (log-mean mortality), β (age sensitivity), and κ (mortality index), with identification constraints Σβ = 1, Σκ = 0 enforced explicitly.
3. **ARIMA forecasting of κ** — ADF test confirms I(1) structure, ARIMA(0,1,0) fitted and evaluated with Walk-Forward Validation across 6 splits (2015–2020).
4. **Drift diagnostics** — t-test for drift in Δκ, AIC comparison of three ARIMA variants, and an honest look at how COVID-19 excess mortality in 2021 distorts long-term projections.

---

## Some results

- κ declined monotonically from ~4 (1989) to ~−3.5 (2020) — confirming sustained mortality improvement over the transformation period
- COVID-19 caused a sharp upward spike in κ in 2021, which inflates WFV error for drift models
- Drift in Δκ is statistically significant (t = −4.28, p < 0.001, mean Δκ = −0.20/year)
- Despite lower AIC, the drift model loses in WFV against all 6 test splits — entirely due to the 2021 anomaly
- Age groups 0–2, 3–6, 7–14 account for ~57% of Σβ — most of Poland's post-1989 mortality improvement came from declining infant and child mortality

---

## Limitations & things I'd do differently

- **COVID-19 (2021)** — I diagnosed the problem but didn't fix it; adding a dummy variable via `exog` in statsmodels would be the natural next step
- **Wide age groups** — Lee-Carter works best on single-year age data (available in HMD); the 25–44 and 60+ bands mask a lot of within-group variation
- **No sex split** — the male/female gap in Poland is ~7 years (GUS 2023), which matters a lot in any real actuarial application

---

## Data

| File | Description | Source |
|---|---|---|
| `POLdeath.txt` | Deaths by single year of age and calendar year | [Human Mortality Database (HMD)](https://www.mortality.org/) |
| `population_pl.csv` | Mid-year population by age group | [GUS — Statistics Poland](https://stat.gov.pl/) |

---

## Stack

`Python` · `pandas` · `numpy` · `statsmodels` · `scipy` · `matplotlib` · `scikit-learn`
