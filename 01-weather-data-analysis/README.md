# Weather Data Analysis (2012 Hourly Records)

**Status:** Complete (EDA)

## Objective
Inspect a full year of hourly weather observations from 2012 to assess data completeness, compute descriptive weather statistics, and answer targeted filtering and grouping questions about weather conditions, wind speed, visibility, pressure, and humidity.

## Libraries Used
- `pandas` (with standard-library `pathlib.Path` for portable file paths)

## Dataset Requirements & Source
- **File name & local path:** `data/Weather dataset.csv`
- **Shape:** 8,784 rows × 8 columns (366 days × 24 hours; 2012 was a leap year)
- **Date range:** `1/1/2012 0:00` to `12/31/2012 23:00`
- **Columns:** `Date/Time`, `Temp_C`, `Dew Point Temp_C`, `Rel Hum_%`, `Wind Speed_km/h`, `Visibility_km`, `Press_kPa`, `Weather`
- **Missing values:** 0 | **Duplicates:** 0
- **How to obtain:** This is the widely circulated 2012 hourly weather CSV (commonly listed on [Kaggle](https://www.kaggle.com/datasets) under `"Weather Dataset"` with 8,784 rows and columns `Date/Time`, `Temp_C`, `Dew Point Temp_C`, `Rel Hum_%`, `Wind Speed_km/h`, `Visibility_km`, `Press_kPa`, and `Weather`). Download the CSV, save it as `data/Weather dataset.csv`, and run the notebook from inside this project folder:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'Weather dataset.csv'
  data = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Schema and completeness inspection (`head`, `shape`, `index`, `columns`, `dtypes`, `info`, `nunique`, `count`, `isnull`, `notnull`).
2. Column renaming (`Weather` → `Weather Condition`).
3. Single-condition filtering (`Clear`, `Snow`, `Fog`, `Wind Speed_km/h == 4`) and substring matching (`str.contains('Snow')`).
4. Compound boolean queries combining wind speed, visibility, relative humidity, and weather condition.
5. Summary statistics (`mean`, `std`, `var`) and `groupby('Weather Condition')` aggregations (`mean`, `min`, `max`).

## Key Findings (Verified From Notebook Outputs)
- **50 unique weather labels;** most frequent: `Mainly Clear` (`2,106`), `Mostly Cloudy` (`2,069`), `Cloudy` (`1,728`), and `Clear` (`1,326`).
- **Wind speed:** `34` unique values; `4 km/h` occurs in `474` hourly observations.
- **Snow & Fog:** Exact `'Snow'` appears `390` times; conditions containing `'Snow'` appear `583` times; exact `'Fog'` appears `150` times.
- **Compound filters:** `Wind Speed_km/h > 24` & `Visibility_km == 25` matches `308` records; `Clear` & `Visibility_km > 40` matches `313` records; `(Clear & Rel Hum_% > 50) | (Visibility_km > 40)` matches `2,921` records.
- **Summary metrics:** Mean visibility `27.66 km`; pressure standard deviation `0.844 kPa`; relative humidity variance `286.25`.

## Visualizations
None in this notebook.

## Known Limitations & Suggested Improvements
- `.min()` / `.max()` grouped calls compare `Date/Time` alphabetically as strings; parsing `Date/Time` with `pd.to_datetime()` and passing `numeric_only=True` fixes that.
- Add monthly temperature, humidity, and weather-frequency charts using `matplotlib` or `seaborn`.
- Consolidate duplicate exploration calls (e.g., repeated `nunique()` and `value_counts()`).
