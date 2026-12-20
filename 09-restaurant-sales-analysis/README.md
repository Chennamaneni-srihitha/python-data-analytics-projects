# Restaurant Sales Analysis (Nov–Dec 2022)

**Status:** Complete (EDA)

## Objective
Clean and analyze 254 restaurant order records across five European cities (`London`, `Madrid`, `Lisbon`, `Berlin`, `Paris`) covering November–December 2022—normalizing inconsistent category whitespace, computing revenue, visualizing sales patterns, and summarizing monthly and dispersion statistics.

## Libraries Used
- `pandas`
- `seaborn`
- `matplotlib`
- `openpyxl` (required by `pandas.read_excel` for `.xlsx` files)
- Standard-library `pathlib.Path` for portable file paths

## Dataset Requirements & Source
- **File name & local path:** `data/Restaurant.xlsx`
- **Raw shape:** 255 rows × 10 columns (includes empty `Unnamed: 0` column and header labels inside row index `0`)
- **Cleaned shape:** 254 rows × 9 columns
- **Date range:** `2022-11-07` to `2022-12-29`
- **Columns:** `Order ID`, `Date`, `Product`, `Price`, `Quantity`, `Purchase Type`, `Payment Method`, `Manager`, `City`
- **Missing values:** 0 (after cleanup) | **Duplicates:** 0
- **How to obtain:** This is the European fast-food / restaurant sales dataset (254 orders, late 2022, cities Lisbon/London/Madrid/Berlin/Paris) commonly shared on [Kaggle](https://www.kaggle.com/datasets) (search `"Restaurant Sales Data"` 254 rows `Tom Jackson` `Joao Silva`). Place the Excel file at `data/Restaurant.xlsx` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'Restaurant.xlsx'
  sales = pd.read_excel(DATA_PATH)
  ```

## Analysis Performed
1. Excel cleanup: dropping blank `Unnamed: 0`, promoting row `0` to column headers, resetting index (`reset_index(drop=True)`).
2. **Whitespace normalization across all 5 categorical text columns** (`Product`, `Purchase Type`, `Payment Method`, `Manager`, `City`) using `.str.strip().str.replace(r'\s+', ' ', regex=True)`, printing unique values before and after cleaning.
3. Duplicate check, descriptive overview, and type conversions (`Quantity` → rounded `int`, `Order ID` → `int`, `Price` → `float`, `Date` → `datetime64`).
4. Payment method counts, percentage shares, and labeled bar chart.
5. Product rankings by total quantity and total revenue (`Revenue = Price * Quantity`) with readable bar charts.
6. Revenue breakdowns by `City`, `Manager`, `Purchase Type`, and **daily aggregated revenue line plot** (`groupby('Date')['Revenue'].sum()`).
7. Monthly comparison (November vs. December), dispersion statistics (`std`, `var`), and mean quantity/revenue per product.

## Key Findings (Verified From Notebook Outputs)
- **Category cleaning verified:** `Manager` collapsed from `14` whitespace-polluted strings down to `5` clean names; leading spaces removed from `Payment Method` (`'Gift Card'`, `'Credit Card'`, `'Cash'`); trailing spaces removed from `Purchase Type` (`'Online'`, `'In-store'`, `'Drive-thru'`).
- **Total revenue (dataset currency units):** `769,299.44` overall — **November:** `332,015.12` (`113` orders, mean `2,938.19`); **December:** `437,284.32` (`141` orders, mean `3,101.31`).
- **Payment methods:** `Credit Card` (`120` orders, `47.24%`), `Cash` (`76`, `29.92%`), `Gift Card` (`58`, `22.83%`).
- **Purchase types:** `Online` (`107` orders, `305,133.34`), `In-store` (`86`, `285,603.24`), `Drive-thru` (`61`, `178,562.86`).
- **Top product by quantity:** `Beverages` (`34,988` units), followed by `Fries` (`32,023`) and `Burgers` (`29,018`).
- **Top product by revenue:** `Burgers` (`376,943.82`), followed by `Fries` (`125,626.57`) and `Chicken Sandwiches` (`114,612.45`).
- **Top city / manager:** `Lisbon` / `Joao Silva` (`241,635.49`), followed by `London` / `Tom Jackson` (`211,160.04`).
- **Dispersion:** Revenue std `2,419.93` (var `5,856,073.53`); Quantity std `214.98` (var `46,216.16`).

## Visualizations (4 Embedded Charts)
1. **Orders by Payment Method (Nov–Dec 2022)** — bar chart with direct order counts.
2. **Total Units Sold by Product (Nov–Dec 2022)** — comma-formatted bar chart with direct labels.
3. **Total Revenue by Product (Nov–Dec 2022)** — comma-formatted bar chart with direct labels.
4. **Daily Total Revenue (Nov–Dec 2022)** — aggregated daily line plot with markers (avoids multi-order vertical spikes).

## Known Limitations & Suggested Improvements
- The source spreadsheet does not specify a currency unit, so revenue is reported in dataset currency units rather than assuming USD or EUR.
- Raw `Quantity` values contain decimals (e.g., `573.065903`), likely resulting from rounded revenue divided by unit price in the source sheet; they are rounded to whole numbers here.
- Notice each manager maps 1-to-1 to a single city, so city and manager revenue rankings are identical.
