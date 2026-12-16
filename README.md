# SpaceX Falcon 9 First Stage Landing Prediction

Capstone project focused on collecting, cleaning, and preparing SpaceX Falcon 9 historical launch data to predict first-stage landing success.

## Project Structure & Deliverables

* **Data Collection via API (`jupyter-labs-spacex-data-collection-api.ipynb` & `dataset_part_1.csv`):**
  * Retrieves and normalizes SpaceX launch records and metadata (`rockets`, `launchpads`, `payloads`, and `cores`).
  * Filters launches up to the lab cutoff date (`2020-11-13`) and isolates Falcon 9 flights (`data_falcon9`).
  * Handles missing values by imputing `PayloadMass` with its mean and exports the cleaned dataset to `dataset_part_1.csv`.
* **Web Scraping from Wikipedia (`jupyter-labs-webscraping.ipynb` & `spacex_web_scraped.csv`):**
  * Scrapes historical Falcon 9 and Falcon Heavy launch tables from the June 9, 2021 Wikipedia snapshot using `requests` and `BeautifulSoup`.
  * Parses table headers and launch attributes (`Flight No.`, `Date`, `Time`, `Version Booster`, `Launch site`, `Payload`, `Payload mass`, `Orbit`, `Customer`, `Launch outcome`, and `Booster landing`).
  * Builds a structured pandas `DataFrame` and exports it to `spacex_web_scraped.csv`.

## Next Steps

* Exploratory Data Analysis (EDA) with SQL and visualization libraries
* Interactive visual analytics and dashboarding
* Machine learning classification models for first-stage landing prediction
