# Weather ETL Pipeline Project

## Project Overview

This project demonstrates a simple ETL (Extract, Transform, Load) pipeline using Python and the OpenWeather API. Real-time weather data was collected for three Nigerian cities, cleaned, transformed into a structured dataset, and saved for future analysis.

---

## Data Source

- OpenWeather API
- Data collected for:
  - Lagos
  - Abuja
  - Enugu

---

## ETL Process

### Extract
- Connected to the OpenWeather API using an API key.
- Retrieved weather information for three cities.

### Transform
- Converted the extracted JSON data into a Pandas DataFrame.
- Organized and cleaned the dataset.
- Verified data types and column structure.

### Load
- Saved the processed dataset as `weather_data.csv`.

---

## Tools Used

- Python
- Pandas
- Requests
- Jupyter Notebook (VS Code)
- OpenWeather API

---

## Steps Taken

1. Created an OpenWeather account.
2. Generated an API key.
3. Connected to the API.
4. Retrieved weather data.
5. Cleaned and transformed the data.
6. Saved the dataset as a CSV file.
7. Performed basic weather analysis.

---

## Key Findings

- Weather data was successfully collected for Lagos, Abuja, and Enugu.
- The analysis identified the city with the highest temperature and humidity.
- Weather conditions differed across the selected cities.
- The ETL pipeline successfully automated the collection and preparation of weather data.

---

## Project Files

- `weather_etl.ipynb`
- `weather_data.csv`
- `README.md`

---

## Author

**Faith Attah**

Data Analyst | Excel | SQL | Power BI | Python
