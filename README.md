# PRAICP-1004: Rainfall Time Series Forecasting

## Business case
Use past data to predict rainfall for the next one year, and forecast the highest rainfall in a single day for each month.

## Project goals
1. Data understanding and preprocessing
2. Machine learning model to forecast

## Dataset
Monthly records from the Changi Climate Station, Singapore (National Environment Agency), January 1982 to June 2020: 462 months, with no missing or duplicate months.

Data files (CSV):
- `rainfall-monthly-total.csv`: total rainfall in the month (mm)
- `rainfall-monthly-highest-daily-total.csv`: highest one-day rainfall in the month (mm)
- `rainfall-monthly-number-of-rain-days.csv`: number of days with 0.2 mm of rain or more

The three `metadata-*.txt` files describe these CSV files.

## Project files
- `PRAICP-1004-RainfallTS.ipynb`: analysis, models and forecast
- `PRAICP-1004-RainfallTS.zip`: dataset
- `rainfall_forecast_2020_2021.csv`: forecast output, created by running the notebook

## How to run
1. Install the libraries:

   ```
   pip install notebook pandas numpy matplotlib scikit-learn statsmodels
   ```

2. Keep the notebook and `PRAICP-1004-RainfallTS.zip` (or the extracted `Data` folder) in the same folder.
3. Start Jupyter with `jupyter notebook`, open the notebook and choose *Run All*.

## Approach
1. Loaded and combined the three CSV files.
2. Checked for missing values, duplicate months, consistency and outliers. Outliers were kept as real weather events.
3. Explored trends, seasonality, stationarity (ADF test) and autocorrelation.
4. Applied `log(1 + x)` to the two rainfall amounts before modelling.
5. Compared six methods: seasonal naive, monthly average, Holt-Winters, SARIMA, Random Forest and Gradient Boosting.
6. Chose a model for each target using ten 12-month periods (July 2008 to June 2018), by lowest mean absolute error (MAE).
7. Tested the chosen models on July 2018 to June 2020.
8. Retrained on all the data and forecast July 2020 to June 2021.

## Data summary
- **Total rainfall:** average 176.2 mm per month, range 0.2 to 765.9 mm
- **Highest one-day rainfall:** average 52.4 mm, range 0.2 to 216.2 mm
- **Rain days:** average 14 per month, range 1 to 27
- **Wettest months on average:** December (317.6 mm), November (255.6 mm), January (226.0 mm)
- **Driest month on average:** February (104.7 mm, 8.3 rain days)
- **Wettest and driest complete years:** 2007 (2,886.2 mm) and 1997 (1,118.9 mm)

## Results
Test MAE, where lower is better. "Seasonal naive" means repeating last year's values.

- **Total rainfall:** monthly average, 72.03 mm (seasonal naive: 85.05 mm)
- **Highest one-day rainfall:** monthly average, 17.52 mm (seasonal naive: 20.06 mm)
- **Rain days:** Holt-Winters, 4.65 days (seasonal naive: 4.50 days)

## Forecast: July 2020 to June 2021
Each line shows total rainfall, highest one-day rainfall and rain days.

- **Jul 2020:** 124.1 mm, 34.3 mm, 12.1 days
- **Aug 2020:** 126.7 mm, 39.6 mm, 12.4 days
- **Sep 2020:** 118.5 mm, 37.5 mm, 11.9 days
- **Oct 2020:** 134.2 mm, 36.9 mm, 13.7 days
- **Nov 2020:** 234.3 mm, 62.6 mm, 17.7 days
- **Dec 2020:** 283.7 mm, 69.9 mm, 17.5 days
- **Jan 2021:** 174.5 mm, 60.3 mm, 12.2 days
- **Feb 2021:** 60.0 mm, 26.1 mm, 7.1 days
- **Mar 2021:** 122.0 mm, 40.6 mm, 11.1 days
- **Apr 2021:** 136.8 mm, 40.6 mm, 13.2 days
- **May 2021:** 149.2 mm, 43.1 mm, 12.8 days
- **Jun 2021:** 117.4 mm, 38.1 mm, 11.7 days

The sum of the monthly total rainfall forecasts is about 1,781 mm. The notebook and output CSV also give an 80% range for every value, based on past forecast errors.

## Limitations
- Errors are large: the total rainfall test error is about 40% of an average month's rainfall.
- The forecasts show typical seasonal values and cannot predict a particular storm.
- Only past rainfall data is used.
- The complex models did not improve meaningfully on simple seasonal methods.

## Future improvements
Add climate factors such as El Niño (ENSO) indices, sea surface temperature, humidity and monsoon indicators, or use daily data.
