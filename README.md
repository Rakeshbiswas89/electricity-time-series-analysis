# Time series analysis of hourly electricity consumption

A time series analysis of four years of hourly electricity consumption data (Oct 2020 – Dec 2024) from a WattiVahti export, written as a Jupyter notebook with Python, pandas and statsmodels.

The data file is not included. The notebook expects a `WattiVahti*.xlsx` export with the date, start hour, consumption (kWh), spot price (cents/kWh) and outdoor temperature (°C).

## What the notebook does

1. **Data preparation.** Builds a proper hourly index, handles daylight saving time (5 duplicated hours in October, 4 missing hours in March) and creates hourly, daily and monthly series.
2. **Exploration.** Moving averages, seasonal plot by month and year, hour-of-day and weekday profiles, and unusual days.
3. **Relationships across time.** Lag plots, ACF and PACF at hourly, daily and monthly level, compared with simulated white noise.
4. **Decomposition.** STL on monthly data (period 12) and MSTL on daily data (periods 7 and 365), with seasonal and trend strength measures. The yearly pattern is held fixed because only four years of data are available.
5. **Residual check.** Tests whether the remainder is white noise and compares it with the temperature anomaly.

## Main results

- The **yearly seasonal component is strong** (strength 0.79); the weekly component (0.14) and the trend (0.15) are weak.
- After decomposition, the remainder is still **negatively correlated with the temperature anomaly** (about -0.6): colder-than-usual days use more electricity than the seasonal pattern predicts.

## Run it

```bash
pip install numpy pandas matplotlib statsmodels openpyxl jupyter
jupyter notebook electricity_time_series_analysis.ipynb
```

Put your WattiVahti export in the same folder or in `~/Downloads`.

Author: Rakesh Biswas, SAMK (Applied AI)
