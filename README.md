# Day-Ahead Forecasting of a Steel Plant's Electricity Demand

**Seasonal ARIMA with calendar regressors versus exponential smoothing and naive benchmarks**

Course project for ISM-E1005 Forecasting Methods in Business Analytics, Aalto University School of Business (Autumn 2026).

![Day-ahead forecasts for one test week](figures/fig6_fanchart.png)

## The question

A steel plant that knows tomorrow's hourly electricity demand can plan shifts, buy power at better prices and avoid expensive peaks. This project asks:

1. How accurately can tomorrow's hourly electricity use be forecast from the plant's own past?
2. How much does calendar information (Saturday, Sunday, public holidays) help?
3. Are the prediction intervals honest? Do the 80% and 95% intervals contain the real value that often?

## Data

[UCI Steel Industry Energy Consumption (dataset 851)](https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption): DAEWOO Steel Co. Ltd, Gwangyang, South Korea. It contains 35,040 readings at 15-minute intervals for the whole of 2018. Licence: CC BY 4.0. The notebook downloads the data with `ucimlrepo`; no data file is stored in this repository.

**Data issues found and handled**

- **Timestamp bug.** Each timestamp marks the *end* of its interval, and the last reading of every day is written as "00:00" with the *same* date. A standard parser therefore puts 365 readings 24 hours too early, yet the usual gap and duplicate checks still pass. This was fixed by relabelling every interval by its start time.
- **Leakage.** CO₂ (r = 0.99) and reactive power (r = 0.90) are measured at the same moment as the target, so their future values are unknown when forecasting. Both are excluded from the models.
- **Closed days.** On 62 days the plant was closed. These include most Sundays, the Lunar New Year and Chuseok holidays, and a summer shutdown. The plant also worked on several public holidays and on 17 Sundays.

## Method

| Step | What was done |
|---|---|
| Dependence | ACF/PACF and Ljung–Box tests show strong daily (24 h) and weekly (168 h) patterns |
| Stationarity | ADF + KPSS: seasonal differencing at lag 24 (d = 0, D = 1) |
| Benchmarks | Seasonal naive: same hour yesterday, same hour last week |
| Exponential smoothing | Holt-Winters, additive, with a 24 h or 168 h season |
| Box–Jenkins SARIMA | Orders identified from ACF/PACF; 4 candidates compared by AIC/BIC; selected **(1,0,0)×(1,1,1)₂₄**; residual diagnostics |
| SARIMAX | SARIMA errors + Saturday, Sunday and holiday dummies during working hours |
| Evaluation | Chronological split (train Jan–Sep, validation Oct, test Nov–Dec); rolling-origin day-ahead forecasts; MAE, RMSE, MASE; interval coverage |

## Results (test period, November–December 2018)

| Model | MAE (kWh) | RMSE | MASE | 80% coverage | 95% coverage |
|---|---|---|---|---|---|
| Naive: same hour yesterday | 54.11 | 100.70 | 0.87 | – | – |
| Naive: same hour last week | 48.19 | 91.50 | 0.77 | – | – |
| Holt-Winters, 24 h | 73.60 | 95.84 | 1.18 | – | – |
| Holt-Winters, 168 h | 64.51 | 93.50 | 1.03 | – | – |
| SARIMA (1,0,0)×(1,1,1)₂₄ | 49.45 | 81.52 | 0.79 | 0.84 | 0.94 |
| **SARIMAX + calendar** | **38.61** | **66.30** | **0.62** | 0.85 | 0.93 |

## Key findings

- **SARIMAX with calendar dummies is the most accurate model.** Its MAE is 20% lower and its RMSE 28% lower than the best naive forecast. The model ranking was the same on validation and test.
- **Holt-Winters did not beat the naive benchmarks.** It repeats weekday shapes on weekends and forecasts negative use at night.
- **The remaining errors come from the plant's own calendar.** Unexpected closures and working Sundays cannot be predicted from public information alone. Sharing the production calendar would likely help more than a more complex model.
- **The prediction intervals are only roughly right.** The 80% intervals are well calibrated, but the 95% intervals are slightly too narrow because the errors are heavy-tailed, and at night the intervals go below zero.
- **The error analysis exposed a design flaw.** The weekend dummies also covered the 12:00 lunch stop, which pushed noon forecasts below zero.

![Error by hour of day](figures/fig7_mae_hour.png)

## Repository structure

```
notebook/steel_forecasting.ipynb   full analysis, with outputs
figures/                           figures used in the report
requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebook/steel_forecasting.ipynb
```

Run all cells from the top. The rolling SARIMAX evaluation takes a few minutes.

## Tools

Python · pandas · NumPy · matplotlib · statsmodels (SARIMAX, Holt-Winters, ADF/KPSS, Ljung–Box)

## Reference

Sathishkumar V E, Shin, C. and Cho, Y. (2021). *Building Research & Information*, 49(1), 127–143.
