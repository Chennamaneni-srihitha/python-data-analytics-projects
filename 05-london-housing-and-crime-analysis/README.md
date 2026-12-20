# London Housing and Crime Analysis (1995–2020)

**Status:** Complete (EDA)

## Objective
Examine monthly average house prices, sales volumes, and reported crime counts across London boroughs and English regions from 1995 to early 2020, focusing on missing data, datetime feature extraction, annual price bounds for England, and area-level crime/price queries.

## Libraries Used
- `pandas`
- `seaborn`
- `matplotlib`
- Standard-library `pathlib.Path` for portable file paths

## Dataset Requirements & Source
- **File name & local path:** `data/london.csv`
- **Shape:** 13,549 rows × 6 columns (`45` unique areas)
- **Date range:** `1995-01-01` to `2020-01-01`
- **Columns:** `date`, `area`, `average_price`, `code`, `houses_sold`, `no_of_crimes`
- **Missing values:** 94 in `houses_sold`, 6,110 in `no_of_crimes` | **Duplicates:** 0
- **How to obtain:** Derived from the **Housing in London** monthly variables dataset on [Kaggle](https://www.kaggle.com/datasets) (search `"Housing in London"` monthly variables 1995–2020), compiled from HM Land Registry and London Datastore public releases. Save the CSV as `data/london.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'london.csv'
  london = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Completeness audit (`count`, `value_counts`, `isnull().sum()`) and missing-value heatmap.
2. Datetime conversion (`pd.to_datetime`) and extraction of `year` and `month` columns.
3. Count of records with `no_of_crimes == 0`.
4. Annual min/max average house price series for `area == 'england'`.
5. Maximum and minimum monthly crime counts per `area`.
6. Count of months per area where `average_price < 100000`.

## Key Findings (Verified From Notebook Outputs)
- **`104` records** report `no_of_crimes == 0` (occurring in `city of london`).
- **England average price growth:** Annual maximum rose from `53,901` (`1995`) to `250,410` (`2019`), dipping briefly after 2007 (`194,764` max in 2007 → `174,136` in 2009).
- **Highest single-month crime count:** `westminster` (`7,461`).
- **Most months with average price `< 100,000`:** `north east` (`112`), `north west` (`111`), and `yorks and the humber` (`110`).

## Visualizations
- Missing-value heatmap (`sns.heatmap`) with explicit title, axis labels, and rotated column ticks.

## Known Limitations & Suggested Improvements
- Aggregate regions (`england`, `london`, `inner london`, `outer london`, etc.) appear alongside individual boroughs; separating them makes comparisons cleaner.
- `no_of_crimes` is missing for `6,110` rows (earlier years and non-borough regions).
- Add line plots of average house price trends over time and bar charts of borough crime ranges.
