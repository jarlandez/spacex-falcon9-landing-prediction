# SpaceX Falcon 9 First Stage Landing Prediction

Capstone project focused on collecting, cleaning, exploring, and preparing SpaceX Falcon 9 historical launch data to predict first-stage landing success.

## Project Structure & Deliverables

- **Data Collection via API (`jupyter-labs-spacex-data-collection-api.ipynb` & `dataset_part_1.csv`):**
  - Retrieves and normalizes SpaceX launch records and metadata (`rockets`, `launchpads`, `payloads`, and `cores`).
  - Filters launches up to the lab cutoff date (`2020-11-13`) and isolates Falcon 9 flights (`data_falcon9`).
  - Handles missing values by imputing `PayloadMass` with its mean and exports the cleaned dataset to `dataset_part_1.csv`.
- **Web Scraping from Wikipedia (`jupyter-labs-webscraping.ipynb` & `spacex_web_scraped.csv`):**
  - Scrapes historical Falcon 9 and Falcon Heavy launch tables from the June 9, 2021 Wikipedia snapshot using `requests` and `BeautifulSoup`.
  - Parses table headers and launch attributes (`Flight No.`, `Date`, `Time`, `Version Booster`, `Launch site`, `Payload`, `Payload mass`, `Orbit`, `Customer`, `Launch outcome`, and `Booster landing`).
  - Builds a structured pandas `DataFrame` and exports it to `spacex_web_scraped.csv`.
- **Data Wrangling (`labs-jupyter-spacex-Data wrangling.ipynb` & `dataset_part_2.csv`):**
  - Inspects missing value percentages and column data types across `dataset_part_1.csv`.
  - Summarizes launch counts by `LaunchSite`, `Orbit`, and `Outcome`, mapping unsuccessful/unattempted landings (`bad_outcomes`) to `0` and successful landings to `1` in the `Class` target column (~66.67% success rate).
  - Exports the labeled dataset to `dataset_part_2.csv`.
- **Exploratory Data Analysis with SQL (`jupyter-labs-eda-sql-coursera_sqllite.ipynb`):**
  - Loads `Spacex.csv` into SQLite (`SPACEXTBL` and `SPACEXTABLE`) and queries data via `%sql` magic commands.
  - Evaluates unique launch sites, `CCA%` records, total payload mass for `NASA (CRS)` (`45,596 kg`), average payload mass for `F9 v1.1` (`2,928.4 kg`), first ground pad landing success (`2015-12-22`), drone ship successes between `4,000` and `6,000 kg`, mission outcomes, max payload boosters, 2015 drone ship failures, and landing outcome counts between `2010-06-04` and `2017-03-20`.
- **Exploratory Data Analysis & Feature Engineering (`DS0203EN_module_2_edadataviz.ipynb` & `dataset_part_3.csv`):**
  - Visualizes landing outcomes across `FlightNumber`, `PayloadMass`, `LaunchSite`, `Orbit`, and yearly trends using `seaborn` and `matplotlib`.
  - Applies one-hot encoding (`pd.get_dummies`) to `Orbit`, `LaunchSite`, `LandingPad`, and `Serial` (`features_one_hot`, 80 columns), casts all features to `float64`, and exports `dataset_part_3.csv`.
- **Interactive Launch Site Geospatial Analysis (`DS0203EN_module_3_lab_jupyter_launch_site_location.ipynb`):**
  - Maps SpaceX launch sites using `folium` markers, marker clusters, and proximity/distance circles relative to nearby coastlines, railways, highways, and populated areas.
- **Interactive Visual Analytics Dashboard (`spacex-dash-app.py`, `spacex_launch_dash.csv` & Dashboard Screenshots):**
  - Builds a `Plotly Dash` application with a launch site dropdown (`All Sites` and individual launch sites), a dynamic success pie chart (`success-pie-chart`), a payload mass range slider (`payload-slider` in kg), and a payload vs. launch outcome scatter plot (`success-payload-scatter-chart`) colored by `Booster Version Category`.
  - Includes dashboard captures (`spacex_dash_pie_all_sites_1.png`–`4.png` and `SpaceX Launch Records Dashboard_0.png`) showing all-site views, site-specific success vs. failure breakdowns, and payload mass filtering.

## Next Steps

- Machine learning classification models for first-stage landing prediction
