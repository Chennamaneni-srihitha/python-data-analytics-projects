# Car Dataset Cleaning and Filtering

**Status:** Complete (EDA)

## Objective
Practice fundamental `pandas` data preparation tasks—inspecting schema, imputing missing values, counting categories, applying filters, and transforming numeric columns—on a classic multi-manufacturer vehicle dataset.

## Libraries Used
- `pandas` (with standard-library `pathlib.Path` for portable file paths)

## Dataset Requirements & Source
- **File name & local path:** `data/car.csv`
- **Shape:** 428 rows × 15 columns
- **Columns:** `Make`, `Model`, `Type`, `Origin`, `DriveTrain`, `MSRP`, `Invoice`, `EngineSize`, `Cylinders`, `Horsepower`, `MPG_City`, `MPG_Highway`, `Weight`, `Wheelbase`, `Length`
- **Missing values:** 2 (`Cylinders`) | **Duplicates:** 0
- **How to obtain:** This is the classic `sashelp.cars` dataset (428 rows, 15 columns), documented in the [SAS documentation](https://documentation.sas.com/) and widely available as CSV exports on [Kaggle](https://www.kaggle.com/datasets) (search `"SAS Help Cars"` or `"Cars dataset 428 rows MSRP"`). Save the CSV as `data/car.csv` and load it with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'car.csv'
  car = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Initial inspection (`head`, `shape`, `isnull().sum()`).
2. Mean imputation for the 2 missing values in `Cylinders` (using non-mutating assignment instead of deprecated chained `inplace=True`).
3. Manufacturer frequency count (`Make.value_counts()`).
4. Categorical filtering (`Origin` in `['Asia', 'Europe']`) and numeric negation filtering (`~(Weight > 4000)` preview).
5. Column transformation adding `+3` to `MPG_Highway`.

## Key Findings (Verified From Notebook Outputs)
- **38 unique makes;** top represented brands: `Toyota` (`28`), `Chevrolet` (`27`), `Mercedes-Benz` (`26`), `Ford` (`23`), and `BMW` (`20`).
- **281** of the 428 vehicles originate from `Asia` or `Europe`.
- **325** vehicles weigh `4,000` lbs or less.
- Imputing missing `Cylinders` values with the column mean leaves `0` missing values across the DataFrame.

## Visualizations
None in this notebook.

## Known Limitations & Suggested Improvements
- `MSRP` and `Invoice` remain formatted currency strings (e.g., `$36,945`); stripping `$` and `,` and casting to numeric unlocks pricing analysis.
- Replace `apply(lambda x: x + 3)` with vectorized arithmetic (`car['MPG_Highway'] + 3`).
- Clarify whether the `Weight <= 4000` filter should overwrite `car` or remain a preview.
- Add charts comparing fuel economy, horsepower, and price across `Origin`, `Type`, and `DriveTrain`.
