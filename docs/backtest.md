# Backtest

Periodo: 2022-10-06 → 2027-01-01 · capitale iniziale 3000 € · ribilanciamento ogni 21 giorni · costi 10 bps sul turnover · valori in EUR.

| Strategia | Rend. totale | CAGR | Volatilità | Sharpe | Sortino | Max DD | Calmar |
|---|---:|---:|---:|---:|---:|---:|---:|
| equal_weight | +169.3% | +25.5% | 12.9% | 1.83 | 2.72 | -17.2% | 1.48 |
| momentum | +153.5% | +23.7% | 14.7% | 1.52 | 2.17 | -17.9% | 1.32 |
| trend_momentum | +144.1% | +22.7% | 14.0% | 1.53 | 2.17 | -17.6% | 1.29 |
| inverse_volatility | +138.5% | +22.0% | 11.3% | 1.81 | 2.65 | -15.7% | 1.40 |
| momentum_risk | +151.6% | +23.5% | 14.6% | 1.52 | 2.16 | -18.1% | 1.30 |
| benchmark:SPY | +92.4% | +16.2% | 17.3% | 0.95 | 1.41 | -23.0% | 0.70 |
| benchmark:FTSEMIB.MI | +144.5% | +22.7% | 16.1% | 1.35 | 1.92 | -17.6% | 1.29 |

## Stabilità per sottoperiodo

| Strategia | 2022-10-06 → 2024-11-15 | 2024-11-15 → 2027-01-01 |
|---|---:|---:|
| equal_weight | +74.4% · Sharpe 2.05 | +54.4% · Sharpe 1.61 |
| momentum | +69.9% · Sharpe 1.71 | +49.2% · Sharpe 1.33 |
| trend_momentum | +68.0% · Sharpe 1.79 | +45.3% · Sharpe 1.27 |
| inverse_volatility | +54.5% · Sharpe 1.84 | +54.3% · Sharpe 1.79 |
| momentum_risk | +67.6% · Sharpe 1.69 | +50.1% · Sharpe 1.35 |
| benchmark:SPY | +52.1% · Sharpe 1.28 | +26.5% · Sharpe 0.67 |
| benchmark:FTSEMIB.MI | +61.7% · Sharpe 1.54 | +51.2% · Sharpe 1.19 |


Le strategie `fundamental` e `sentiment` non sono incluse: non esiste uno storico point-in-time gratuito dei loro segnali e il backtest avrebbe look-ahead bias. I risultati passati non garantiscono quelli futuri.
