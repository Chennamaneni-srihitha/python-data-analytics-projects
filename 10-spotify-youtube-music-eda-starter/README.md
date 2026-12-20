# Spotify & YouTube Music Dataset EDA

**Status:** Incomplete — Starter Notebook Only

> **Important:** This project is intentionally marked incomplete. The notebook currently contains only library imports and dataset loading. No data cleaning, exploratory analysis, statistical summaries, or visualizations have been implemented yet.

## Objective (Planned)
Explore cross-platform music track performance and audio characteristics by analyzing Spotify streaming counts, audio features, and corresponding music-video engagement metrics across 20,718 tracks.

## Libraries Imported
- `pandas`
- `seaborn`
- `matplotlib`
- Standard-library `pathlib.Path` for portable file paths

## Dataset Requirements & Source
- **File name & local path:** `data/Spotify_Youtube Dataset.csv`
- **File size:** ~29.4 MB (excluded from Git via `.gitignore`)
- **Shape:** 20,718 rows × 28 columns (`2,079` unique artists)
- **Columns:** `Unnamed: 0`, `Artist`, `Url_spotify`, `Track`, `Album`, `Album_type`, `Uri`, `Danceability`, `Energy`, `Key`, `Loudness`, `Speechiness`, `Acousticness`, `Instrumentalness`, `Liveness`, `Valence`, `Tempo`, `Duration_ms`, `Url_youtube`, `Title`, `Channel`, `Views`, `Likes`, `Comments`, `Description`, `Licensed`, `official_video`, `Stream`
- **Missing values:** 5,404 total | **Duplicates:** 0
- **How to obtain:** Available on [Kaggle](https://www.kaggle.com/datasets) as the **"Spotify and YouTube"** dataset (20,718 rows, 28 columns). Save the CSV as `data/Spotify_Youtube Dataset.csv` and load with:
  ```python
  from pathlib import Path
  import pandas as pd

  DATA_PATH = Path('data') / 'Spotify_Youtube Dataset.csv'
  spotify = pd.read_csv(DATA_PATH)
  ```

## Analysis Currently Implemented
- Import `Path`, `pandas`, `seaborn`, and `matplotlib`.
- Load `data/Spotify_Youtube Dataset.csv` into a DataFrame named `spotify`.

## Findings
None yet — analysis has not been implemented.

## Visualizations
None yet.

## Planned Next Steps to Complete This Project
1. Inspect shape, dtypes, and missing values; drop the redundant `Unnamed: 0` index column.
2. Clean or appropriately handle missing values in `Stream`, `Views`, `Likes`, and `Comments`.
3. Rank top artists and tracks by Spotify `Stream` count and video `Views`.
4. Compare engagement ratios (`Likes / Views`) across `Album_type` (`album`, `single`, `compilation`).
5. Plot a correlation heatmap across audio features (`Danceability`, `Energy`, `Loudness`, `Valence`, `Acousticness`, `Tempo`) and performance metrics.
6. Compare `official_video` vs. non-official uploads and `Licensed` vs. unlicensed entries.
