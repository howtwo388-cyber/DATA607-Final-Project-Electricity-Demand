# DATA 607 Final Project

## The Relationship Between Temperature and Electricity Demand in New York City

**Author:** Patricio Romero  
**Course:** CUNY SPS DATA 607 – Fall 2026  
**Instructor:** Darwhin Gomez

## Project Overview

This project investigates the relationship between hourly outdoor temperature and electricity demand in New York City during 2025.

## Research Question

How much does hourly electricity demand (MW — megawatts) change with a 1°F (one-degree Fahrenheit) change in outdoor temperature in NYC during 2025?

## Data Sources

- U.S. Energy Information Administration (EIA)
- National Oceanic and Atmospheric Administration (NOAA)
- New York Independent System Operator (NYISO)

## Methodology

- Data acquisition through APIs and CSV files.
- Data cleaning, validation, and transformation.
- Hourly data integration.
- Exploratory data analysis.
- Statistical hypothesis testing.
- Linear, quadratic, multiple quadratic, and piecewise regression.
- Chronological training and testing model evaluation.

## Key Findings

- 8,740 matched hourly observations.
- 99.77% data coverage.
- Evidence of a nonlinear relationship between outdoor temperature and electricity demand.
- Below 64.4°F, a 1°F decrease in temperature was associated with an increase of 10.7 MW in hourly electricity demand.
- Above 64.4°F, a 1°F increase in temperature was associated with an increase of 109.2 MW in hourly electricity demand.
- Temperature sensitivity was approximately 10 times greater on the hot side than on the cold side.
- Multiple Quadratic Regression achieved the lowest test RMSE of 377.95 MW.
- The best model achieved a test R² of 0.743 and reduced RMSE by 58.3% compared with simple linear regression.

These findings demonstrate statistical associations, not causation.

## Reproducibility

Install R, RStudio, and Quarto.

Install the following R packages:

`install.packages(c("tidyverse", "lubridate", "knitr", "broom", "sandwich", "lmtest", "httr2", "jsonlite"))`

Clone or download this repository, open the RStudio project, open DATA607_Final_Project.qmd, and select Render.

The necessary datasets are included in the data directory. API credentials are not required when rendering the report using the included datasets.

## Repository Structure

- `DATA607_Final_Project.qmd` — Reproducible source document.
- `DATA607_Final_Project.html` — Final report.
- `styles.css` — Document formatting.
- `data/api/` — Data acquired through APIs.
- `data/raw/` — Original datasets.
- `data/processed/` — Cleaned and transformed data.

## Artificial Intelligence Disclosure

ChatGPT and Posit Assistant were used to support code development, documentation, visualization, and project review. The author is responsible for validating the results and interpreting the findings.

## Published Report

[View the complete final project on RPubs](https://rpubs.com/howtwo3/DATA607-Final-Project-Electricity-Demand)

## Final Project Presentation

[Watch the final presentation slides on RPubs](https://rpubs.com/howtwo3/data607-presentation-2026)

## Recorded Video Presentation

The recorded presentation explains the research question, data sources, methodology, statistical analysis, model comparison, challenges, and final conclusions.

[Watch the Final Project Presentation on YouTube](https://youtu.be/GkP-Jajckuk)

