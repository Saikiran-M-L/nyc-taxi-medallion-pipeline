# NYC Taxi Weather Databricks Project

## Project Overview

This project uses Databricks and Medallion Architecture to combine NYC Yellow Taxi trip data with historical weather data. The goal is to analyze taxi demand, revenue, and the impact of weather conditions on taxi activity.

The project uses three datasets:

1. NYC Yellow Taxi Trip Records
2. Taxi Zone Lookup Table
3. NYC Historical Weather Data from Open-Meteo

---

## Dataset 1: NYC Yellow Taxi Trip Records

**Dataset source:**

- [NYC Taxi & Limousine Commission Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

**Files used:**

| Use | File |
| --- | --- |
| Initial load | `yellow_tripdata_2024-01.parquet` |
| Initial load | `yellow_tripdata_2024-02.parquet` |
| Testing file | `yellow_tripdata_2024-03.parquet` |

The January and February files are used for the initial pipeline load. The March file is kept separately and used later to test whether the pipeline and dashboard update correctly when new data is added.

---

## Dataset 2: Taxi Zone Lookup Table

**Dataset source:**

- [Taxi Zone Lookup CSV](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv)

**File used:**

```text
taxi_zone_lookup.csv
```

This lookup table is used to map taxi pickup and dropoff location IDs to borough and zone names.

---

## Dataset 3: NYC Historical Weather Data

**Source:**

- Open-Meteo Historical Weather API

**File used:**

```text
open_meteo_nyc_2024_q1.json
```

The API response should be saved as:

```text
open_meteo_nyc_2024_q1.json
```

**API URL:**

```text
https://archive-api.open-meteo.com/v1/archive?latitude=40.7128&longitude=-74.0060&start_date=2024-01-01&end_date=2024-03-31&hourly=temperature_2m,relative_humidity_2m,precipitation,rain,snowfall,weather_code,wind_speed_10m&timezone=America%2FNew_York&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch
```

This weather dataset covers New York City weather from January 1, 2024 to March 31, 2024.

---

## Databricks File Architecture

The uploaded source files are stored in the Databricks Unity Catalog volume below:

```text
/Volumes/workspace/taxi_weather/landing/
│
├── taxi/
│   └── yellow/
│       ├── yellow_tripdata_2024-01.parquet
│       └── yellow_tripdata_2024-02.parquet
│
├── taxi_zones/
│   └── taxi_zone_lookup.csv
│
└── weather/
    └── open_meteo_nyc_2024_q1.json
```

The March taxi file is not uploaded during the initial load. It is added later for testing:

```text
/Volumes/workspace/taxi_weather/landing/taxi/yellow/yellow_tripdata_2024-03.parquet
```

---

## Pipeline Testing Approach

Initial load files:

```text
yellow_tripdata_2024-01.parquet
yellow_tripdata_2024-02.parquet
taxi_zone_lookup.csv
open_meteo_nyc_2024_q1.json
```

Testing file:

```text
yellow_tripdata_2024-03.parquet
```

After the March file is uploaded and the pipeline is rerun, the Gold tables and dashboard should update to include March 2024 taxi demand, revenue, and weather impact metrics.
