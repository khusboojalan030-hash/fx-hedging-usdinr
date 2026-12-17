# USD/INR Exchange-Rate Analysis & FX Hedging Model

A Python + Excel project that analyses five years of daily USD/INR rates and compares **hedged vs. unhedged** USD payment costs for an Indian importer using a forward contract.

## What it does

- Loads daily USD/INR data from [FRED series `DEXINUS`](https://fred.stlouisfed.org/series/DEXINUS) (1,250 observations, 6 Dec 2021 – 4 Dec 2026)
- Cleans the data and computes daily returns, 30-day annualised rolling volatility, and 20/50-day moving averages
- Runs a forward-hedging scenario model for a USD 1,000,000 payable
- Provides an interactive Excel version of the model with editable assumptions

## Project structure

```
fx-hedging-usdinr/
├── notebooks/usdinr_fx_hedging_analysis.ipynb   # Full analysis with outputs and charts
├── data/USDINR_Analysis.csv                     # Cleaned data + returns, volatility, moving averages
├── excel/FX_Hedging_Model_Organised.xlsx        # Excel model (see below)
├── excel/FX_Hedging_Scenarios_Output.xlsx       # Scenario table exported by the notebook
├── images/                                      # Charts used in this README
└── requirements.txt
```

## Charts

![USD/INR history](images/usdinr_history.png)
![30-day volatility](images/usdinr_volatility_30d.png)
![Moving averages](images/usdinr_moving_averages.png)

## Key findings

| Statistic (INR per USD) | Value |
|---|---|
| Observations | 1,250 |
| Mean | 84.93 |
| Min / Max | 73.77 / 96.82 |
| Latest (4 Dec 2026) | 92.97 |
| 30-day annualised volatility, range | ~1% (2024) to ~7.8% (2022) |

The rupee depreciated from ~75 to ~93 over the period, with volatility lowest in 2024 and rising again from 2025.

## Hedging scenario (notebook)

Exposure USD 1,000,000, illustrative forward rate ₹85:

| Future spot | Unhedged cost (₹) | Hedged cost (₹) | Hedging benefit (₹) |
|---|---|---|---|
| 82 | 82,000,000 | 85,000,000 | −3,000,000 |
| 85 | 85,000,000 | 85,000,000 | 0 |
| 88 | 88,000,000 | 85,000,000 | 3,000,000 |
| 90 | 90,000,000 | 85,000,000 | 5,000,000 |

`Hedging Benefit = Unhedged Cost − Hedged Cost`. A forward locks in the INR cost: it saves money if the rupee weakens beyond the forward rate and costs money if the rupee strengthens. The spot (84) and forward (85) rates are illustrative inputs, not market quotes.

## Excel model

`FX_Hedging_Model_Organised.xlsx` contains five sheets:

| Sheet | Purpose |
|---|---|
| Assumptions | Editable inputs: exposure, spot rate, forward rate, payment date |
| Market Data | Historical USD/INR data with returns, volatility and moving averages |
| FX Analysis | Formula-driven returns and 30-day volatility (prefilled for up to 5,000 rows) |
| Hedge Scenarios | Hedged vs. unhedged costs per future-spot scenario, with chart |
| Summary | Key metrics that update from the Assumptions sheet |

Edit the yellow cells on the Assumptions sheet and the scenario and summary sheets recalculate.

## How to run

```bash
git clone <your-repo-url>
cd fx-hedging-usdinr
pip install -r requirements.txt
jupyter notebook notebooks/usdinr_fx_hedging_analysis.ipynb
```

The notebook reads the bundled CSV by default, so it works offline. To pull the latest data live from FRED, set `DATA_SOURCE = "fred"` in the first code cell.

## Limitations

- Scenario rates are illustrative; real forward rates depend on the interest-rate differential and the contract tenor.
- The model ignores hedging costs, margin requirements and counterparty terms.
- This is an educational project, not financial advice.

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · openpyxl · Excel
