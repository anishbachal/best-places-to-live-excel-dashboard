# Best U.S. Cities to Live: Excel Dashboard

An Excel dashboard that compares 25 U.S. cities on cost of living, taxes, weather, healthcare and jobs, to help someone weigh where to move. It brings data from several public sources into one view, with PivotTables behind the charts and VBA macros for easier navigation.

## What it compares

| Area | Measures |
| --- | --- |
| Cost of living | Cost of living, rent and groceries indexes |
| Taxes | State income tax (low and high rates), median property tax rate |
| Weather | Average temperature, annual precipitation, annual snowfall |
| Healthcare | Hospitals per 100,000 people, quality index, average insurance premium |
| Jobs and income | Unemployment rate, job growth, median household income |

## What's in the workbook

- **Dashboard** with KPI cards and charts, filtered by city and state slicers
- **PivotTables** behind each chart, with `GETPIVOTDATA` formulas feeding the cards
- **VBA macros** for navigating between sheets and resetting the filters
- **Data** and **Data Sources** sheets

## How to use it

1. Download `Best_Places_to_Live_Dashboard.xlsm` and open it in desktop Excel.
2. Enable macros. Excel may block them in downloaded files until you unblock the file.
3. Open the **Dashboard** sheet and pick a city or state.

## Data sources

- [Numbeo cost of living rankings](https://www.numbeo.com/cost-of-living/rankings_current.jsp) (cost of living and rent)
- [NOAA Climate Data Online](https://www.ncei.noaa.gov/cdo-web/), [NOAA comparative climatic data](https://www.ncei.noaa.gov/products/land-based-station/comparative-climatic-data), [US Climate Data](https://www.usclimatedata.com/) (weather)
- American Hospital Association, *Fast Facts on U.S. Hospitals, 2024*, and Commonwealth Fund scorecards (healthcare)
- [NCES](https://nces.ed.gov/) and [BLS](https://www.bls.gov/) (employment)
- [Tax-Rates.org](https://www.tax-rates.org/taxtables/income-tax-by-state) (taxes)

## Team

Group project at UMass Amherst by Anish Bachal, Asmita Gupta and Amlan Sengupta.
