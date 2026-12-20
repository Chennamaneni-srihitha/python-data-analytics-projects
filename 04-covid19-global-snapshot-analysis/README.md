# COVID-19 Global Snapshot Analysis

**Status:** Complete (EDA)

## Objective
Inspect a single-day global COVID-19 summary (`4/29/2020`), visualize missing values, aggregate confirmed, death, and recovered totals by region, filter out low-case entries, and inspect regional rankings including India's snapshot.

## Libraries Used
- `pandas`
- `seaborn`
- `matplotlib`
- Standard-library `pathlib.Path` for portable file paths

## Dataset Requirements & Source
- **File name & local path:** `data/covid.csv`
- **Shape:** 321 rows × 6 columns (`304` rows after filtering `Confirmed < 10`)
- **Snapshot date:** `4/29/2020` (single day, not a time series)
- **Columns:** `Date`, `State`, `Region`, `Confirmed`, `Deaths`, `Recovered`
- **Missing values:** 181 (all in `State`, representing country-level rows without sub-national breakdown) | **Duplicates:** 0
- **How to obtain:** Based on the **Johns Hopkins University CSSE COVID-19 Data Repository** daily reports ([JHU CSSE daily reports on GitHub](https://github.com/CSSEGISandData/COVID-19/tree/master/csse_covid_19_data/csse_covid_19_daily_reports), specifically the `04-29-2020` snapshot). Note that the compact 6-column CSV format (`Date`, `State`, `Region`, `Confirmed`, `Deaths`, `Recovered`) used here is a simplified extract widely hosted on [Kaggle](https://www.kaggle.com/datasets). Place it at `data/covid.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'covid.csv'
  covid = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Completeness checks (`count`, `value_counts`, `isnull().sum()`) and missing-value heatmap.
2. Pre-filter region totals using `groupby('Region').sum(numeric_only=True)`.
3. Filtering out rows with `Confirmed < 10` (`17` rows removed → `304` remaining).
4. Post-filter rankings: top 20 regions by confirmed cases, 50 regions with fewest deaths, India snapshot lookup, and full-table sorting by confirmed (ascending) and recovered (descending).

## Key Findings (Verified From Notebook Outputs)
- **Top 5 regions by confirmed cases (as of `4/29/2020`):** `US` (`1,039,909`), `Spain` (`236,899`), `Italy` (`203,591`), `France` (`166,543`), and `UK` (`166,441`).
- **India snapshot (`4/29/2020`):** `33,062` confirmed, `1,079` deaths, `8,437` recovered.
- **Filter side effect:** Dropping `Confirmed < 10` also removes two `State == 'Recovered'` rows (for `US` and `Canada`) that report `Confirmed == 0` alongside large recovered totals (`120,720` and `20,327`), so post-filter recovered totals are lower for those countries.

## Visualizations
- Missing-value heatmap (`sns.heatmap`) with explicit title, axis labels, and rotated column ticks.

## Known Limitations & Suggested Improvements
- Single-day snapshot only; no trend or growth-rate analysis is possible without multi-day files.
- Keep or separately handle `State == 'Recovered'` rows before filtering on `Confirmed < 10`.
- Add horizontal bar charts for top regions by confirmed cases, deaths, and recoveries, plus case-fatality ratios where reporting is complete.
