# Police Traffic Stops Analysis

**Status:** Complete (EDA)

## Objective
Explore 65,535 traffic stop records (2005–2012) to evaluate missing data, compare speeding stops and **within-group search rates** by driver gender and violation type (with sample-size context), estimate mean stop duration, and summarize driver age distributions.

## Libraries Used
- `pandas` (with standard-library `pathlib.Path` for portable file paths)

## Dataset Requirements & Source
- **File name & local path:** `data/police.csv`
- **Shape:** 65,535 rows × 15 columns
- **Date range:** `1/2/2005` to `12/7/2012`
- **Columns:** `stop_date`, `stop_time`, `country_name`, `driver_gender`, `driver_age_raw`, `driver_age`, `driver_race`, `violation_raw`, `violation`, `search_conducted`, `search_type`, `stop_outcome`, `is_arrested`, `stop_duration`, `drugs_related_stop`
- **Missing values:** 165,373 total (including all 65,535 rows of `country_name`) | **Duplicates:** 321
- **How to obtain:** Derived from the **Stanford Open Policing Project** Rhode Island traffic-stop dataset ([openpolicing.stanford.edu](https://openpolicing.stanford.edu/) | [GitHub repository](https://github.com/5harad/openpolicing)). This notebook uses the 65,535-row subset commonly shared on [Kaggle](https://www.kaggle.com/datasets) (search `"Police Traffic Stops"` / `"police.csv"` 2005–2012). Save it as `data/police.csv` and load it with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'police.csv'
  data = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Missing-value audit, exact duplicate count check (`321` rows flagged), and removal of the completely empty `country_name` column.
2. Speeding stop counts by driver gender and total search counts.
3. **Overall search-rate comparison by gender** showing `total_stops`, `searches_conducted`, and `search_rate_pct` side by side.
4. **Violation-stratified search-rate comparison** (`violation` × `driver_gender`) to check whether aggregate differences hold across stop types.
5. Approximate numeric mapping of categorical `stop_duration` brackets (`0-15 Min` → `7.5`, `16-30 Min` → `24`, `30+ Min` → `45`) and mean calculation.
6. Driver age summary statistics (`count`, `mean`, `std`, quartiles, `min`, `max`) by violation type.

## Key Findings (Verified From Notebook Outputs)
- **Overall search rates by gender:**
  - Male drivers: **`2,113` searches out of `45,164` stops (`4.68%`)**
  - Female drivers: **`366` searches out of `16,310` stops (`2.24%`)**
- **Search rates by violation & gender:**
  - `Registration/plates`: M `14.03%` (`226 / 1,611`) vs. F `9.97%` (`63 / 632`)
  - `Equipment`: M `8.93%` (`457 / 5,120`) vs. F `5.87%` (`82 / 1,396`)
  - `Moving violation`: M `6.10%` (`597 / 9,784`) vs. F `4.34%` (`93 / 2,142`)
  - `Speeding`: M `2.72%` (`694 / 25,517`) vs. F `0.87%` (`102 / 11,686`)
  - `Other`: **F `5.73%`** (`26 / 454`) vs. M `4.44%` (`139 / 3,129`) — the overall pattern reverses inside this category.
  - `Seat belt`: M `0.00%` (`0 / 3` stops; no female records) — sample size too small to draw conclusions.
- **Stop duration & age:** Mapped mean stop duration is **`12.19` minutes**. Mean driver age ranges from `31.68` (`Equipment`) and `33.26` (`Speeding`) to `40.36` (`Other`) across well-populated violation categories.

## Visualizations
None in this notebook.

## Context, Limitations & Suggested Improvements
- **Correlation ≠ causation:** Search-rate differences in this table reflect observed associations only; unrecorded factors (time of day, location, prior history, stop circumstances) are not present.
- `4,061` records are missing `driver_gender` and are excluded from gender-grouped rates.
- `321` exact duplicate rows are present in the raw CSV and reported transparently without altering row counts.
- `stop_duration` contains `1` unexpected value (`'2'`) that maps to `NaN`.
- Add bar charts of search rates by violation and driver gender (with error bars or sample-size annotations), plus age box plots and time-of-day analysis.
