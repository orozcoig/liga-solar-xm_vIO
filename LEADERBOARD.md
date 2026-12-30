# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2026-12-30 18:30 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-Cuantiles (q50) | profe (reto 6) | 76 | 189.6 | 12.2% | +16.3% |
| 🥈 | SolarNet-Ensamble×5 | profe (reto 5) | 76 | 192.6 | 12.4% | +15.6% |
| 🥉 | SolarNet-Nubes | profe (reto 2) | 76 | 196.1 | 12.6% | +15.3% |
| 4 | SolarNet-Ponderada | profe (reto 3) | 76 | 197.3 | 12.7% | +13.4% |
| 5 | SolarNet-GRU | profe | 76 | 200.1 | 12.9% | +11.9% |
| 6 | SolarNet-CNN | profe (reto 4) | 76 | 200.6 | 12.9% | +9.1% |
| 7 | SolarNet-Transformer | profe (reto 4) | 76 | 204.3 | 13.2% | +10.1% |
| 8 | Persistencia × radiación | profe | 76 | 212.6 | 13.7% | +16.5% |
| 9 | Persistencia 3 días | profe (reto 1) | 76 | 251.7 | 16.2% | +5.1% |
| 10 | Persistencia | profe | 76 | 295.5 | 19.0% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 30 | 149.7 | 9.8% | +43.6% |
| 🥈 | SolarNet-Cuantiles (q50) | profe (reto 6) | 30 | 154.0 | 10.1% | +42.2% |
| 🥉 | SolarNet-Ensamble×5 | profe (reto 5) | 30 | 157.1 | 10.3% | +41.6% |
| 4 | SolarNet-Nubes | profe (reto 2) | 30 | 158.1 | 10.3% | +41.4% |
| 5 | SolarNet-Transformer | profe (reto 4) | 30 | 160.1 | 10.5% | +40.0% |
| 6 | SolarNet-Ponderada | profe (reto 3) | 30 | 170.9 | 11.2% | +37.8% |
| 7 | SolarNet-CNN | profe (reto 4) | 30 | 178.3 | 11.7% | +33.4% |
| 8 | Persistencia × radiación | profe | 30 | 217.0 | 14.2% | +22.5% |
| 9 | Persistencia 3 días | profe (reto 1) | 30 | 268.7 | 17.6% | +14.1% |
| 10 | Persistencia | profe | 30 | 319.8 | 20.9% | — |

![backtest](resultados/backtest.png)
