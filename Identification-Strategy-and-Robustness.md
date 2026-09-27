# Identification Strategy & Robustness

## Why 6 estimators, not 1

A single difference-in-differences specification is sensitive to its identifying assumptions (parallel trends, staggered-adoption bias, weighting). Rather than reporting one causal estimate, this project **triangulates across six complementary estimators**, cross-checking direction, magnitude, and significance:

| Stage | Estimator | Purpose | Headline result |
|---|---|---|---|
| 05 | TWFE event study | Core identification / pre-trends check | Event-study coefficients around 1999 |
| 06 | Robustness checks | Sensitivity of TWFE to specification choices | — |
| 10 | Synthetic Difference-in-Differences (SDiD) | Primary causal estimate | **ATT(ln population) = −0.045, SE=0.017, significant** |
| 11 | Generalized Synthetic Control (gsynth) | Robustness cross-check with different weighting logic | Avg. ATT = −0.015, 29 treated cities × 29 years, r*=2 |
| 08 | Local Projections (Jordà) | Dynamic impulse-response, horizon-by-horizon | 29 rows (2 treated cities missing base year) |
| 09 | Mixed-Group Panel VAR | Forward forecasting, 3 scenario paths | 372/377 cities fitted, 8 fan charts |
| 09b | ARIMA | Independent unemployment cross-check | Annual frequency (monthly source data was at the wrong geographic level) |

## Primary causal estimate: SDiD

**Design:** Synthetic Difference-in-Differences (Arkhangelsky et al. 2021) on ln(population), 31 treated (demoted) cities vs. 377-city panel, 1995–2024.

**Result:** ATT = **−0.045** (SE=0.017, statistically significant at conventional levels). Interpretation: demoted cities lost approximately **4.5% of population** relative to their synthetic control, attributable to the loss of capital-city status.

## Robustness cross-check: Generalized Synthetic Control

**Design:** gsynth interactive fixed-effects model, factor rank r*=2 (selected by cross-validation), 29 treated cities × 29 years (29/31 treated cities have sufficient pre-period data).

**Result:** Average ATT = **−0.015** across all 29×29 city-year cells. Directionally consistent with SDiD (both negative), smaller in magnitude — expected, since SDiD's synthetic-weighting design and gsynth's factor-model design make different bias-variance tradeoffs, and SDiD point estimates are typically larger under this kind of weighting-based design.

**Why two estimators pointing the same direction matters more than either alone:** SDiD and gsynth make different identifying assumptions (weighted-donor matching vs. latent factor structure). Agreement in sign and rough order of magnitude across both substantially strengthens confidence in the finding relative to either estimator in isolation.

## Dynamic structure: Local Projections and Panel VAR

- **Local Projections (Stage 08):** Jordà-style horizon-by-horizon impulse responses trace how the effect evolves over time rather than assuming a constant post-treatment ATT.
- **Mixed-Group Panel VAR (Stage 09):** fitted on 372 of 377 cities, used for forward forecasting (not just historical inference) across 3 scenario paths, with fan charts communicating forecast uncertainty for 8 showcase cities.

## A verified null, reported honestly: Innovation ROI (Stage 13)

The Innovation ROI extension computes a per-city Tier-1 multiplier for 8 showcase cities using [EU-MegaCampus-Siting](https://github.com/andrm101/eu-megacampus-siting) suitability scores, falling back to a flat baseline rate where no disruptor type clears the 0.70 Tier-1 threshold. **Result: none of the 8 showcase cities currently clear the Tier-1 gate**, so the flat baseline rate applies uniformly. This was confirmed as an accurate reflection of the underlying MegaCampus scores — not an unmodelled gap or a bug — and is reported as such rather than adjusted to produce a more "interesting" result.

## Causal framing — why this project uses causal language

Unlike the companion [EU-Innovation-Panel](https://github.com/andrm101/eu-innovation-panel) and [EU-MegaCampus-Siting](https://github.com/andrm101/eu-megacampus-siting) studies (strictly non-causal, observational cross-sectional designs), this project's 1999 administrative reform constitutes a **policy-assigned quasi-experiment**: treatment (loss of capital status) was determined by a national reorganisation decision, not by the cities' own economic trajectories, satisfying the as-if-random assignment condition that DiD/SDiD/gsynth identification strategies require. Causal language ("the reform caused a population decline of ~4.5%") is therefore used deliberately, consistent with the project's own causal-inference contract — in explicit contrast to the sister projects' strict non-causal framing.

---

**Software:** Python (ingestion, TWFE, LP, ARIMA), R (`synthdid`, `gsynth`, `panelvar` / `pvar_forecast.py`). Full stage-by-stage log: `PROGRESS.md`.
