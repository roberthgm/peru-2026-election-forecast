# Peru 2026 Presidential Runoff — Election Forecast

Forecast of the 2026 runoff (Keiko Fujimori vs. Roberto Sánchez) from the **partial official count (ONPE, 95.70% of tally sheets)**
and quick counts (Datum, Ipsos).

## Methods
- **Count projection:** regression on the time evolution of the national count, with prediction intervals.
- **Overseas vote by country:** disaggregated model (Argentina, Chile, USA, Europe…) using 2021 results and partial 2026 data, under three scenarios.
- **Two-component Monte Carlo simulation** (domestic σ = 2%, overseas σ = 4.5%) to estimate the probability of winning.
- **Sensitivity analysis** and back-calculation of the overseas vote implied by the quick counts.
- **Regional analysis** of results and associated variables.

## Contents
| File | Description |
|---|---|
| `analisis_electoral_integrado_peru2026.ipynb` | Main notebook (all modules) |
| `prediccion_electoral_peru_2026.ipynb` | First version: projection + Monte Carlo |
| `voto_exterior_peru_2026.ipynb` | Overseas vote module |
| `*.csv` | ONPE input data and simulation output |
| `*.png` | Charts |

## Limitations
Built on partial data (only ~4% of overseas tables were counted at the time). It is an exercise in uncertainty modeling, not an official forecast.

## Stack
Python · pandas · NumPy · SciPy · scikit-learn · matplotlib · seaborn

---
*Code comments, notebooks and reports are in Spanish. Spanish documentation: [README.es.md](README.es.md).*
