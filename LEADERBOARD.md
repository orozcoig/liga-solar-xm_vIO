# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-22 13:33 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 66 | 201.7 | 13.2% | +16.0% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 66 | 205.1 | 13.4% | +14.9% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 66 | 207.0 | 13.5% | +16.1% |
| 4 | SolarNet-Ponderada | profe (reto 3) | 66 | 207.7 | 13.6% | +14.3% |
| 5 | SolarNet-GRU | profe | 66 | 213.3 | 13.9% | +10.5% |
| 6 | SolarNet-CNN | profe (reto 4) | 66 | 214.9 | 14.0% | +7.3% |
| 7 | SolarNet-Transformer | profe (reto 4) | 66 | 217.9 | 14.2% | +9.1% |
| 8 | Persistencia × radiación | profe | 66 | 225.7 | 14.7% | +16.1% |
| 9 | Persistencia 3 días | profe (reto 1) | 66 | 272.4 | 17.8% | +2.5% |
| 10 | Persistencia | profe | 66 | 315.8 | 20.6% | — |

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
