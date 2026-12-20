# Netflix Content Catalog Analysis

**Status:** Complete (EDA)

## Objective
Explore Netflix's catalog of movies and TV shows (`7,787` unique records after deduplication) to inspect data quality, visualize release-date trends and category splits, filter by country/director/cast/rating, and perform **accurate numeric duration analysis** separately for Movies (minutes) and TV Shows (seasons).

## Libraries Used
- `pandas`
- `seaborn`
- `matplotlib`
- Standard-library `pathlib.Path` for portable file paths

## Dataset Requirements & Source
- **File name & local path:** `data/netflix.csv`
- **Shape:** 7,789 rows × 11 columns (`7,787` rows after `drop_duplicates()`)
- **Columns:** `Show_Id`, `Category`, `Title`, `Director`, `Cast`, `Country`, `Release_Date`, `Rating`, `Duration`, `Type`, `Description`
- **Missing values:** 3,630 total (`Director`: 2,388, `Cast`: 718, `Country`: 507, `Release_Date`: 10, `Rating`: 7) | **Duplicates:** 2
- **How to obtain:** Based on the popular **Netflix Movies and TV Shows** catalog on [Kaggle](https://www.kaggle.com/datasets) (7,787–7,789-row benchmark snapshot; newer Kaggle versions have expanded past 8,800 rows with slightly different column names like `type`, `date_added`, `listed_in`). Save your snapshot as `data/netflix.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'netflix.csv'
  netflix = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Full inspection (`head`, `tail`, `shape`, `size`, `columns`, `dtypes`, `info`), duplicate removal (`2` rows), and missing-value audit + heatmap.
2. Title lookups (`House of Cards`), mixed-format date parsing (`pd.to_datetime(..., format='mixed')`), and chronological release-date year bar chart.
3. Movie vs. TV Show counts and labeled count plot.
4. Filtering by year (`2020` Movies), country (`India` TV Shows), top `10` directors, compound genre/country rules, and non-destructive cast substring matching (`Cast.fillna('').str.contains('Tom Cruise')`).
5. Content rating inventory and conditional queries (`TV-14` movies in Canada, `R`-rated TV shows after `2018`).
6. **Numeric duration analysis:** Splitting `Duration` into numeric `Duration_Value` and `Duration_Unit`, then summarizing Movies (`min`) and TV Shows (`Season`/`Seasons`) separately—avoiding the classic string-sorting bug where `'99'` sorts above `'312'`.
7. Top country for TV Shows, sorting by year, and compound Drama / Kids' TV filtering.

## Key Findings (Verified From Notebook Outputs)
- **Catalog split (deduplicated):** `5,377` Movies and `2,410` TV Shows.
- **Peak release-date years:** `2019` (`2,153`), `2020` (`2,009`), and `2018` (`1,685`).
- **Numeric Movie durations (`5,377` titles):** min **`3` min** (`Silent`), median **`98.0` min**, mean **`99.31` min**, max **`312` min** (`Black Mirror: Bandersnatch`).
- **Numeric TV Show durations (`2,410` titles):** `1,608` single-season shows (`1 Season`); `802` multi-season shows (`2`–`16 Seasons`, median `3.0`, mean `3.33`); longest show is **`Grey's Anatomy` (`16 Seasons`)**.
- **Top country for TV Shows:** `United States` (`705`).
- **Cast & ratings:** `14` distinct non-null ratings; `2` titles feature `Tom Cruise`; `11` `TV-14` movies are listed for `Canada`; `71` TV Shows are listed with `Country == 'India'`.

## Visualizations (3 Embedded Charts)
1. **Missing Values Heatmap** — labeled axes, rotated column labels, clean color map.
2. **Netflix Titles Added by Release-Date Year** — chronologically ordered bar chart with direct count labels and gridlines.
3. **Distribution of Movies vs. TV Shows on Netflix** — labeled count plot with comma-formatted counts.

## Known Limitations & Suggested Improvements
- Multi-value fields (`Country`, `Director`, `Type`) are queried as full strings rather than split/exploded, so co-productions are grouped separately.
- `Release_Date` reflects the date added to the platform rather than the original theatrical release year (not present as a separate column in this extract).
- Using `fillna('')` for `Cast` search preserves rows missing `Director`/`Country`, whereas `dropna()` across all columns can silently drop valid cast matches.
