# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-28 16:51 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 74 | 191.6 | 12.3% | +17.3% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 74 | 194.8 | 12.5% | +16.5% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 74 | 197.0 | 12.7% | +17.6% |
| 4 | SolarNet-Ponderada | profe (reto 3) | 74 | 199.3 | 12.8% | +14.6% |
| 5 | SolarNet-CNN | profe (reto 4) | 74 | 203.2 | 13.1% | +9.8% |
| 6 | SolarNet-GRU | profe | 74 | 203.4 | 13.1% | +11.8% |
| 7 | SolarNet-Transformer | profe (reto 4) | 74 | 207.7 | 13.4% | +10.3% |
| 8 | Persistencia × radiación | profe | 74 | 215.5 | 13.9% | +16.8% |
| 9 | Persistencia 3 días | profe (reto 1) | 74 | 256.2 | 16.5% | +5.2% |
| 10 | Persistencia | profe | 74 | 300.5 | 19.4% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 30 | 149.8 | 9.8% | +43.5% |
| 🥈 | SolarNet-Cuantiles (q50) | profe (reto 6) | 30 | 154.2 | 10.1% | +42.1% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 30 | 157.2 | 10.3% | +41.5% |
| 4 | SolarNet-Nubes | profe (reto 2) | 30 | 158.3 | 10.4% | +41.2% |
| 5 | SolarNet-Transformer | profe (reto 4) | 30 | 160.1 | 10.5% | +39.9% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 30 | 171.0 | 11.2% | +37.7% |
| 7 | SolarNet-CNN | profe (reto 4) | 30 | 178.4 | 11.7% | +33.3% |
| 8 | Persistencia × radiación | profe | 30 | 217.0 | 14.2% | +22.4% |
| 9 | Persistencia 3 días | profe (reto 1) | 30 | 268.5 | 17.6% | +14.1% |
| 10 | Persistencia | profe | 30 | 319.4 | 20.9% | — |

![backtest](resultados/backtest.png)
