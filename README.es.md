# Predicción electoral — Segunda vuelta presidencial Perú 2026

Análisis predictivo del resultado de la segunda vuelta (Keiko Fujimori vs. Roberto Sánchez) a partir del
cómputo parcial de la ONPE (95.70 % de actas, 09/06/2026) y de conteos rápidos (Datum, Ipsos).

## Qué hace
- **Proyección del cómputo**: regresión sobre la evolución temporal del conteo nacional, con intervalo de predicción.
- **Voto en el exterior por país**: modelo desagregado (Argentina, Chile, EE. UU., Europa…) con datos ONPE 2021 y parciales 2026, y tres escenarios.
- **Simulación Monte Carlo** de dos componentes (voto doméstico σ = 2 %, exterior σ = 4.5 %) para estimar la probabilidad de victoria.
- **Análisis de sensibilidad** y comparación con los conteos rápidos (back-cálculo del voto exterior implícito).
- **Análisis regional** de los resultados y de las variables asociadas al voto.

## Contenido
| Archivo | Descripción |
|---|---|
| `analisis_electoral_integrado_peru2026.ipynb` | Notebook principal, integra todos los módulos |
| `prediccion_electoral_peru_2026.ipynb` | Primera versión: proyección y Monte Carlo |
| `voto_exterior_peru_2026.ipynb` | Módulo de voto exterior por país |
| `datos_temporales_onpe.csv`, `datos_regionales_onpe.csv` | Datos de entrada (ONPE) |
| `simulaciones_montecarlo.csv` | Resultado de las simulaciones |
| `*.png` | Figuras generadas |

## Ejecutar
```bash
pip install -r requirements.txt
jupyter lab analisis_electoral_integrado_peru2026.ipynb
```

## Limitaciones
El análisis usa datos parciales (solo ~4 % de las mesas del exterior estaban contabilizadas). Es un ejercicio
de modelado de incertidumbre, no un pronóstico oficial. Detalle en la sección *Notas metodológicas* de cada notebook.

**Stack:** Python · pandas · NumPy · SciPy · scikit-learn · matplotlib · seaborn
