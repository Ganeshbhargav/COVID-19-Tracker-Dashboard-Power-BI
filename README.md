# COVID-19 Tracker Dashboard – Power BI

An interactive Power BI dashboard analyzing COVID-19 case data across Indian states and union territories, built to visualize total cases, deaths, recoveries, and trends over time.

![Dashboard Preview](images/covid-19-dashboard-image.png)

## Overview

This project tracks the spread and impact of COVID-19 across India using state-level daily data. It highlights key metrics, trends over time, and the most affected regions through a clean, dark-themed dashboard.

## Features

- **KPI Cards** – Total Cases, Total Deaths, Total Recovered, New Cases, New Recovered
- **Line Chart** – Total confirmed cases trend over time
- **Area Chart** – Cumulative cases vs. recoveries comparison
- **Bar Chart** – Top 10 most affected states by confirmed cases
- **Table** – State-wise breakdown of cases, deaths, and recoveries
- **Slicers** – Filter by state and custom date range

## Dataset

| Column | Description |
|---|---|
| Date | Date of record |
| Name of State / UT | Indian state or union territory |
| Latitude / Longitude | Geographic coordinates |
| Total Confirmed cases | Cumulative confirmed cases |
| Death | Cumulative deaths |
| Cured/Discharged/Migrated | Cumulative recoveries |
| New cases | Daily new confirmed cases |
| New deaths | Daily new deaths |
| New recovered | Daily new recoveries |

Source: Public COVID-19 case data for India.

## Tools Used

- **Power BI Desktop** – data modeling and visualization
- **Power Query** – data shaping

## Design

A custom dark theme was applied for a clean, premium look:

| Metric | Color |
|---|---|
| Cases | Gold `#F2B134` |
| Deaths | Red `#E84855` |
| Recovered | Green `#3DDC97` |


## How to Use

1. Clone or download this repository
2. Open `Covid19_Tracker.pbix` in Power BI Desktop
4. Use the slicers to filter by state or date range

## Files in this Repo

```
├── covid19-dashborad.pbix        # Main Power BI report
├── covid19Dataset.xlsx           # Source dataset
└── images/                       # Dashboard screenshots
```

## Key Insights

- Maharashtra, Tamil Nadu, and Delhi recorded the highest confirmed case counts among all states.
- Total confirmed cases show a sharp exponential rise starting around mid-2020.
- The gap between cumulative cases and recoveries narrows over time as recovery rates improve.

## Author

Built as a self-learning project to practice Power BI fundamentals: cards, line/area/bar charts, tables, matrices, and slicers.

## License

This project is for educational purposes. Dataset belongs to its original public source.
