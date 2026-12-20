# Udemy Courses Catalog Analysis

**Status:** Complete (EDA)

## Objective
Explore a catalog of 3,682 Udemy courses across four subject areas to examine free vs. paid distributions, top and bottom courses by subscribers, numeric price filtering, keyword matching, 2015 publication counts, and maximum subscribers per course level.

## Libraries Used
- `pandas` (with standard-library `pathlib.Path` for portable file paths)

## Dataset Requirements & Source
- **File name & local path:** `data/udemy.csv`
- **Shape:** 3,682 rows × 11 columns
- **Columns:** `course_id`, `course_title`, `is_paid`, `price`, `num_subscribers`, `num_reviews`, `num_lectures`, `level`, `content_duration`, `published_timestamp`, `subject`
- **Missing values:** 0 | **Duplicates:** 6
- **How to obtain:** Widely available on [Kaggle](https://www.kaggle.com/datasets) under `"Udemy Courses"` (3,682 rows across `Web Development`, `Business Finance`, `Musical Instruments`, and `Graphic Design`). Note: some Kaggle copies include an extra `url` column (12 columns). Save as `data/udemy.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'udemy.csv'
  udemy = pd.read_csv(DATA_PATH)
  ```

## Analysis Performed
1. Subject exploration (`unique`, `value_counts`).
2. Splitting free (`is_paid == False`) vs. paid (`is_paid == True`) courses.
3. Sorting by `num_subscribers` (descending and ascending).
4. Cleaning `price` by replacing `'Free'` with `'0'` and converting with `pd.to_numeric()`, then filtering `Graphic Design` courses priced `< 100`.
5. Case-sensitive substring count for `'Python'` in `course_title`.
6. Parsing `published_timestamp` to datetime, extracting `year`, and filtering courses published in `2015`.
7. Grouped maximum subscribers by `level`.

## Key Findings (Verified From Notebook Outputs)
- **Subjects:** `Web Development` (`1,200`), `Business Finance` (`1,199`), `Musical Instruments` (`680`), `Graphic Design` (`603`).
- **Pricing split:** `310` free courses and `3,372` paid courses.
- **Graphic Design `< 100` (numeric price):** `485` courses.
- **Title keyword `'Python'`:** `29` courses (identical under case-insensitive search).
- **Published in `2015`:** `1,014` courses.
- **Max subscribers by level:** `All Levels` (`268,923`), `Beginner Level` (`161,029`), `Intermediate Level` (`29,167`), `Expert Level` (`5,172`).

## Visualizations
None in this notebook.

## Known Limitations & Suggested Improvements
- Check and remove the `6` duplicate rows in the raw CSV before computing aggregates.
- Parse `content_duration` into numeric hours to study course length vs. subscribers/reviews.
- Add charts comparing subject counts, price distributions, and annual publishing volume.
