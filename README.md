# Air Quality Analysis - Data Extractor

This repository contains a reusable notebook workflow for fetching and analyzing UAE air-quality data from the Open-Meteo API.

## Project Overview

The notebook downloads hourly air-quality readings for representative UAE emirate coordinates, transforms them into daily and monthly summaries, and produces PM10 visualizations for quick comparison across emirates.

The workflow is designed to be easy to rerun and easy to edit manually. The main notebook has been cleaned up into reusable helper functions so you can adjust dates, emirates, or pollutants without rewriting the analysis.

## Files

- `UAE AIR V2_final.ipynb`: cleaned notebook with reusable helper functions, daily/monthly summaries, and Plotly charts.
- `UAE AIR V2.ipynb`: original draft notebook kept here as a reference.
- `README.md`: project setup and usage notes.
- `requirements.txt`: Python dependencies needed for the notebook.
- `.gitignore`: keeps notebook cache and local artifacts out of git.

## What the notebook does

- Downloads hourly pollutant data for representative UAE emirate coordinates
- Builds daily and monthly summary tables
- Visualizes PM10 trends
- Highlights the highest and lowest monthly PM10 observations

## Data Source

- API: Open-Meteo Air Quality API
- Endpoint: `https://air-quality-api.open-meteo.com/v1/air-quality`
- Time zone used in the notebook: `Asia/Dubai`
- Coordinates are city-center approximations for each emirate, so the results are useful for analysis and comparison but are not full geographic boundary averages.

## Pollutants Included

- `pm2_5`
- `pm10`
- `nitrogen_dioxide`
- `ozone`
- `sulphur_dioxide`
- `carbon_monoxide`

## Requirements

Install the Python dependencies listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Dependency List

- `pandas`
- `plotly`
- `requests`

## How to use

1. Open `UAE AIR V2_final.ipynb`.
2. Run the setup cell to load imports and define constants.
3. Run the fetch cell to download air-quality data.
4. Run the summary and chart cells to generate the tables and figures.

If you are using JupyterLab, VS Code, or Google Colab, the notebook should run as-is after the dependencies are installed.

## Manual update notes

- Update `START_DATE` if you want a different analysis range.
- `END_DATE` is set automatically to today's date so the notebook stays reusable.
- Adjust `EMIRATE_COORDS` if you want different reference points.
- Add or remove pollutants in `HOURLY_VARS` if the API configuration changes.
- If you want a fresh notebook run, clear outputs and rerun all cells from top to bottom.
- If the API rate limits or network access changes, increase or decrease the small pause inside the fetch loop.
- If you want to focus on one emirate only, filter `EMIRATE_COORDS` before running the data fetch.

## Output

The notebook creates:

- `hourly_df`
- `daily_df`
- `daily_long_df`
- `monthly_df`
- PM10 summary statistics and comparison charts

## Notebook Structure

The cleaned notebook is organized in this order:

1. Imports and configuration
2. Reusable data-fetching functions
3. Daily aggregation
4. Daily PM10 visualization
5. Monthly aggregation
6. Monthly PM10 visualization
7. PM10 comparison summary and annotated chart

## Troubleshooting

- If a notebook cell fails on the first run, rerun from the top after confirming your internet connection.
- If `requests` or `plotly` are missing, reinstall dependencies with `pip install -r requirements.txt`.
- If the notebook returns no data, the API response may have changed or the date range may be too restrictive.
- If charts do not render in your notebook environment, confirm that Plotly output is enabled in that environment.

## Suggested Manual Edits

These are the most likely places you may want to adjust manually:

- `START_DATE` in the setup cell
- `EMIRATE_COORDS` if you want different sampling locations
- `HOURLY_VARS` if you want a different pollutant set
- Chart titles and annotations if you want a different presentation style

## Notes for Reuse

- `daily_wide_df` is kept as a copy of the daily summary in case you want to reuse the wide table later.
- `daily_long_df` is the best table for plotting and grouped analysis.
- `monthly_df` is the best table for inter-emirate comparisons over time.
- The helper functions are separated so you can reuse them in another notebook or script if needed.
