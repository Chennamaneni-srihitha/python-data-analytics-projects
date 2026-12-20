# India Census 2011 Analysis

**Status:** Complete (EDA)

## Objective
Query district- and state-level population, worker, and religion statistics from the 2011 Census of India, and demonstrate non-destructive `pandas` DataFrame styling and index/column-name transformations.

## Libraries Used
- `pandas` (with standard-library `pathlib.Path` for portable file paths)

## Dataset Requirements & Source
- **File name & local path:** `data/census.csv`
- **Shape:** 640 rows × 25 columns (`35` states and union territories)
- **Columns:** `District_code`, `State_name`, `District_name`, `Population`, `Male`, `Female`, `Literate`, `Workers`, `Male_Workers`, `Female_Workers`, `Cultivator_Workers`, `Agricultural_Workers`, `Household_Workers`, `Hindus`, `Muslims`, `Christians`, `Sikhs`, `Buddhists`, `Jains`, `Secondary_Education`, `Higher_Education`, `Graduate_Education`, `Age_Group_0_29`, `Age_Group_30_49`, `Age_Group_50`
- **Missing values:** 0 | **Duplicates:** 0
- **How to obtain:** Derived from the **2011 Census of India** district-level releases, with popular cleaned 640-row extracts hosted on [Kaggle](https://www.kaggle.com/datasets) (search `"India Census 2011"` district-wise 640 rows) and Hugging Face (`indiaset/census-2011`). Save the CSV as `data/census.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'census.csv'
  census = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. DataFrame styling previews using `style.hide(axis='index')` and `style.set_caption(...)` (limited to `.head(10)` so the notebook stays lightweight on GitHub).
2. Filtering specific districts: `New Delhi`, `Lucknow`, and `Jaipur`.
3. State-wise total population aggregation (`groupby('State_name')['Population'].sum()`).
4. State-wise totals across five selected religion columns (`Hindus`, `Christians`, `Sikhs`, `Buddhists`, `Jains`), sorted by `Hindus`.
5. Filtering and summing `Male_Workers` for `MAHARASHTRA`.
6. Non-destructive previews of `set_index('District_code')`, `add_suffix('_rightone')`, and `add_prefix('leftone_')`.

## Key Findings (Verified From Notebook Outputs)
- **Top 3 states by population:** `UTTAR PRADESH` (`199,812,341`), `MAHARASHTRA` (`112,374,333`), and `BIHAR` (`104,099,452`).
- **Total male workers in Maharashtra:** `32,616,875`.

## Visualizations
Two styled HTML table previews (`pandas.io.formats.style.Styler`, first 10 rows). No charts in this notebook.

## Known Limitations & Suggested Improvements
- The religion breakdown currently omits the `Muslims` column even though it exists in the dataset; add it for completeness.
- Add normalized metrics such as literacy rate (`Literate / Population`), sex ratio (`Female / Male * 1000`), and workforce participation rate.
- Add horizontal bar charts for population, literacy, and education tiers by state.
