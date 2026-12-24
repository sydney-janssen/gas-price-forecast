# Forecasting U.S. Gas Prices

Gas prices can change quickly, which makes budgeting hard for delivery companies, ride-share drivers, and anyone else who depends on fuel. This project compares four ways to forecast the monthly U.S. price of regular gas, using crude oil prices as a predictor.

## Results

I used monthly data from January 2005 to August 2026. The models were trained on the first 80% and tested on the last 20% (May 2022 to August 2026).

| Model | RMSE | MAE | MAPE |
|---|---|---|---|
| **Dynamic regression** | **0.203** | **0.156** | **4.28%** |
| XGBoost | 0.270 | 0.199 | 5.32% |
| Average of all three | 0.316 | 0.252 | 6.77% |
| Neural network (NNETAR) | 0.595 | 0.544 | 15.2% |

**The dynamic regression model won on every metric.** It was off by about 16 cents per gallon on average. It was built around a relationship we already know, that gas prices follow oil prices, while the other models had to learn that from about 200 months of data.

## Limitations

- The forecasts used actual oil prices for the test period. In real life, oil prices would have to be forecast too, so the errors would likely be higher.
- XGBoost's 3-month average included the current month's gas price, which gave it an unfair advantage. In a rerun that only used past months, its RMSE went up from 0.270 to 0.331, so dynamic regression still came out ahead.
- XGBoost also used the actual gas price from the month before, while dynamic regression forecast the whole test period at once.

## Files

- `7406 final.Rmd` has the full R code and write-up
- `7406 final presentation.pdf` is the finished paper with all charts and output
- `7406 final poster.pdf` is a one-page summary
- `GASREGW.csv` and `DCOILWTICO.csv` are the gas and oil price data

The paper is also on [RPubs](http://rpubs.com/sydneyjanssen/1452448).

## Data

Both series come from [FRED](https://fred.stlouisfed.org), the Federal Reserve Bank of St. Louis's economic database.

## Tools

R, fpp3, xgboost, ggplot2

*Final project for Predictive Analytics/Forecasting, M.S. in Applied Analytics, Boston College (2026)*
