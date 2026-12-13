# DATA 607 Final Project

## The Relationship Between Temperature and Electricity Demand in New York City

**Author:** Patricio Romero  
**Course:** CUNY SPS DATA 607 – Fall 2026  
**Instructor:** Darwhin Gomez

## Project Overview

This project investigates the relationship between hourly outdoor temperature and electricity demand in New York City during 2025.

## Research Question

How does hourly outdoor temperature relate to electricity demand in New York City during 2025?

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
- Greater electricity demand sensitivity during hot weather.
- Multiple Quadratic Regression achieved the lowest test RMSE of 377.95 MW.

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
