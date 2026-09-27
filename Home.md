# PL-Capital-Reform-DiD

**Causal quasi-experimental analysis of Poland's 1999 administrative reform, which demoted 31 cities from province capitals.**
377 cities · 6 triangulated estimators · causal baseline of a three-project research programme.

This is the **causal baseline**: Poland's estimated reform cost and MG-VAR dynamics are transferred as structural priors to a parallel [RO-Administrative-Reform](https://github.com/andrm101/ro-administrative-reform) analysis (which cannot observe its own post-treatment data), and its powiat-level suitability scoring links into [EU-MegaCampus-Siting](https://github.com/andrm101/eu-megacampus-siting).

## Abstract

Poland's 1999 territorial reorganisation reduced the country's administrative provinces (voivodeships) from 49 to 16, stripping 31 cities of their capital status while leaving them otherwise economically and geographically unchanged relative to comparable non-capital cities. This project treats that reform as a natural experiment and estimates its causal effect on demoted-city outcomes (population, births/deaths, firm density, wages, unemployment) using a panel of 377 Polish cities, 1995–2024. Because a single difference-in-differences specification can be sensitive to its identifying assumptions, six complementary estimators are triangulated rather than relying on one: two-way fixed effects (TWFE) event study, Synthetic Difference-in-Differences (SDiD), Generalized Synthetic Control (gsynth), Local Projections, Mixed-Group Panel VAR, and ARIMA (as an unemployment cross-check). The central causal estimate — SDiD ATT on ln(population) = **−0.045** (SE=0.017, statistically significant) — indicates demoted cities lost approximately 4.5% population relative to synthetic control. Generalized Synthetic Control corroborates the direction with a smaller average magnitude (ATT=−0.015 across 29 treated cities × 29 years), consistent with SDiD's typically larger point estimates under weighting-based designs. **This is a genuine causal design (quasi-experimental DiD with a policy-assigned treatment), and causal language is used deliberately here — in contrast to the observational, strictly non-causal framing of the companion EU-Innovation-Panel and EU-MegaCampus-Siting studies.**

See [Identification Strategy & Robustness](Identification-Strategy-and-Robustness) for the full 6-estimator triangulation.

## Key findings

- **SDiD ATT on ln(population) = −0.045** (SE=0.017, significant) — demoted cities lost ~4.5% population relative to synthetic control
- **Generalized Synthetic Control: average ATT = −0.015** across 29 treated cities × 29 years — directionally consistent, smaller magnitude
- Triangulated across 6 estimators (TWFE, SDiD, gsynth, Local Projections, MG-VAR, ARIMA) for robustness, not relying on a single identification strategy
- Innovation ROI (Stage 13): per-city Tier-1 multiplier computed for 8 showcase cities using MegaCampus suitability scores — **none currently clear the 0.70 Tier-1 gate**, so the flat baseline rate applies to all 8 (a verified-correct finding, not an unmodelled gap)
- Interactive dashboard live with a JSON data contract export, including an Innovation Hub scenario toggle

## Identification strategy — 6 triangulated estimators

| Estimator | Role | Result |
|---|---|---|
| TWFE event study | Core identification | Stage 05 |
| Synthetic DiD (SDiD) | Primary causal estimate | **ATT = −0.045 (SE=0.017)** |
| Generalized Synthetic Control | Robustness cross-check | **Avg. ATT = −0.015**, 29×29 |
| Local Projections | Dynamic impulse-response functions | Stage 07 |
| Mixed-Group Panel VAR | 372/377 cities fitted, forward forecasts + fan charts | Stage 08 |
| ARIMA | Unemployment forecasting cross-check | Stage 08b |

## Figures

![TWFE event study — ln(population)](images/f04_eventstudy_ln_population.png)
*Two-way fixed-effects event-study coefficients around the 1999 reform.*

![SDiD trend](images/f09_sdid_trend.png)
*Synthetic Difference-in-Differences treated vs. synthetic control trajectory.*

![Synthetic control fit — Radom](images/f05_scm_radom.png)
*Synthetic control match for a representative demoted city.*

![Heterogeneity by city size](images/f06_heterogeneity_size.png)
*Treatment effect heterogeneity across city-size strata.*

![Mixed-group Panel VAR impulse response](images/f08_pvar_irf.png)
*MG-VAR forward forecasts with fan charts, 372/377 cities fitted.*

## Architecture

```mermaid
flowchart TD
    BDL["BDL Polish stats office"] --> Ingest["01_ingest.py"]
    Eurostat["Eurostat"] --> Ingest
    Ingest --> Treatment["02_build_treatment.py — 31 demoted cities"]
    Treatment --> Crosswalk["03_crosswalk_merge.py — 377 units, 1995-2024"]
    Crosswalk --> EDA["04_eda.py"]
    Crosswalk --> DiD["05_did_eventstudy.py — TWFE"]
    DiD --> Robust["06_robustness.py"]
    Crosswalk --> SDiD["10_sdid.R — ATT=-0.045"]
    Crosswalk --> Gsynth["11_gsynth.R — ATT=-0.015"]
    Crosswalk --> NUTS3["11b_nuts3_analysis.R"]
    Crosswalk --> LP["08_local_projections.py"]
    Crosswalk --> PVAR["09_pvar_forecast.py — MG-VAR"]
    Crosswalk --> ARIMA["09b_arima_unemp.py"]
    MegaCampus["EU-MegaCampus-Siting suitability scores"] --> Suitability["build_powiat_suitability.py — 8 showcase cities"]
    Suitability --> ROI["13_innovation_roi.R"]
    DiD --> Export["Data contract export JSON"]
    SDiD --> Export
    Gsynth --> Export
    ROI --> Export
    Export --> Dashboard["dashboard/"]
```

## Pages

- [Identification Strategy & Robustness](Identification-Strategy-and-Robustness)
