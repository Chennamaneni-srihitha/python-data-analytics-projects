# Python Data Analytics Projects

A portfolio of 10 Python Jupyter Notebook projects covering exploratory data analysis (EDA), data cleaning, filtering, grouping, statistical summaries, and visualization with `pandas`, `matplotlib`, and `seaborn`.

> **Honesty & Data Note:** Every title, description, and reported figure in this repository reflects what the corresponding notebook code actually implements and outputs. Projects 01–09 are completed EDA notebooks; Project 10 is intentionally marked as an incomplete starter notebook. Raw datasets are excluded from version control via `.gitignore`—each project README documents legitimate dataset source information and exact instructions for downloading and loading the file locally.

## Projects Overview

| # | Folder | Title | Libraries | Charts | Status |
|---|--------|-------|-----------|--------|--------|
| 01 | [`01-weather-data-analysis`](./01-weather-data-analysis/) | Weather Data Analysis (2012 Hourly Records) | `pandas` | 0 | Complete (EDA) |
| 02 | [`02-car-dataset-cleaning-and-filtering`](./02-car-dataset-cleaning-and-filtering/) | Car Dataset Cleaning and Filtering | `pandas` | 0 | Complete (EDA) |
| 03 | [`03-police-traffic-stops-analysis`](./03-police-traffic-stops-analysis/) | Police Traffic Stops Analysis | `pandas` | 0 | Complete (EDA) |
| 04 | [`04-covid19-global-snapshot-analysis`](./04-covid19-global-snapshot-analysis/) | COVID-19 Global Snapshot Analysis | `pandas`, `seaborn`, `matplotlib` | 1 | Complete (EDA) |
| 05 | [`05-london-housing-and-crime-analysis`](./05-london-housing-and-crime-analysis/) | London Housing and Crime Analysis (1995–2020) | `pandas`, `seaborn`, `matplotlib` | 1 | Complete (EDA) |
| 06 | [`06-india-census-2011-analysis`](./06-india-census-2011-analysis/) | India Census 2011 Analysis | `pandas` | 0 (2 styled tables) | Complete (EDA) |
| 07 | [`07-udemy-courses-catalog-analysis`](./07-udemy-courses-catalog-analysis/) | Udemy Courses Catalog Analysis | `pandas` | 0 | Complete (EDA) |
| 08 | [`08-netflix-content-catalog-analysis`](./08-netflix-content-catalog-analysis/) | Netflix Content Catalog Analysis | `pandas`, `seaborn`, `matplotlib` | 3 | Complete (EDA) |
| 09 | [`09-restaurant-sales-analysis`](./09-restaurant-sales-analysis/) | Restaurant Sales Analysis (Nov–Dec 2022) | `pandas`, `seaborn`, `matplotlib`, `openpyxl` | 4 | Complete (EDA) |
| 10 | [`10-spotify-youtube-music-eda-starter`](./10-spotify-youtube-music-eda-starter/) | Spotify & YouTube Music Dataset EDA | `pandas`, `seaborn`, `matplotlib` | 0 | Incomplete (Starter) |

## Repository Structure

```text
python-data-analytics-projects/
├── README.md
├── .gitignore
├── requirements.txt
├── 01-weather-data-analysis/
├── 02-car-dataset-cleaning-and-filtering/
├── 03-police-traffic-stops-analysis/
├── 04-covid19-global-snapshot-analysis/
├── 05-london-housing-and-crime-analysis/
├── 06-india-census-2011-analysis/
├── 07-udemy-courses-catalog-analysis/
├── 08-netflix-content-catalog-analysis/
├── 09-restaurant-sales-analysis/
└── 10-spotify-youtube-music-eda-starter/
```

Each folder contains:
- `README.md` — objective, libraries, dataset requirements & source instructions, analysis overview, verified findings, and limitations/next steps.
- `<project>.ipynb` — clean, formatted Jupyter Notebook using cross-platform relative paths (`Path('data') / '<filename>'`).
- `data/.gitkeep` — target directory for placing the dataset file locally.

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Chennamaneni-srihitha/python-data-analytics-projects.git
   cd python-data-analytics-projects
   ```
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Obtain the dataset for any project you want to re-run (see that project's `README.md` for source details and exact filename) and place it inside `<project-folder>/data/`.
4. Launch Jupyter and open the notebook from inside its project folder (or ensure the working directory is the project folder so `Path('data') / ...` resolves properly):
   ```bash
   jupyter notebook
   ```

## Core Analytics Skills Demonstrated

- **Data Inspection:** `head()`, `tail()`, `shape`, `size`, `index`, `columns`, `dtypes`, `info()`, `nunique()`, `count()`, `describe()`
- **Data Cleaning:** Missing-value audits & imputation, duplicate detection/removal, dropping empty columns, header promotion from Excel, regex whitespace normalization across text columns, `pd.to_numeric()`, `pd.to_datetime()`, `map()`
- **Filtering & Querying:** Single and compound boolean conditions, `isin()`, `str.contains()`, negation `~`, `sort_values()`
- **Aggregation & Rates:** `value_counts(normalize=True)`, `groupby()` with counts, sums, means, medians, std/var, `describe()`, `agg()`, and within-group rate comparisons with sample-size context
- **Feature Engineering:** Extracting `year`/`month` from dates, splitting mixed duration strings into numeric value + unit, computing order revenue (`Price * Quantity`)
- **Visualization:** Clean, labeled `seaborn` heatmaps and count plots, `matplotlib` bar charts with direct data labels and comma formatting, and aggregated daily time-series line plots

## Planned Next Steps

- Complete Project 10 with genuine cleaning, EDA, and visualizations on the Spotify & YouTube dataset.
- Add visualizations to Projects 01, 02, 03, 06, and 07.
