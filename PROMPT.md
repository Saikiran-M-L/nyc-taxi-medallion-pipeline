# Project Prompt: NYC Taxi Demand, Revenue & Weather Impact Dashboard

---

## Prompt

Act as a Senior Data Engineer and build a Databricks Free Edition data engineering project using PySpark, SQL, Delta tables, Medallion Architecture, and a Databricks dashboard.

The project is:

**NYC Taxi Demand, Revenue & Weather Impact Dashboard**

The goal is to combine NYC Yellow Taxi trip data with NYC historical weather data and create a dashboard that reports:

1. Taxi demand and revenue performance
2. Weather impact on taxi activity

---

## Data Sources

### Source 1: NYC Yellow Taxi Trip Records

Source:

```text
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
```

Files:

```text
yellow_tripdata_2024-01.parquet
yellow_tripdata_2024-02.parquet
yellow_tripdata_2024-03.parquet
```

Use January and February for the initial load. Use March later as the testing file.

---

### Source 2: Taxi Zone Lookup

Source:

```text
https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv
```

File:

```text
taxi_zone_lookup.csv
```

This file maps taxi location IDs to borough and zone names.

---

### Source 3: NYC Historical Weather Data

Source:

```text
Open-Meteo Historical Weather API
```

File:

```text
open_meteo_nyc_2024_q1.json
```

API URL:

```text
https://archive-api.open-meteo.com/v1/archive?latitude=40.7128&longitude=-74.0060&start_date=2024-01-01&end_date=2024-03-31&hourly=temperature_2m,relative_humidity_2m,precipitation,rain,snowfall,weather_code,wind_speed_10m&timezone=America%2FNew_York&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch
```

---

## GitHub Repository Structure

Create this structure:

```text
nyc-taxi-weather-databricks/
│
├── scripts/
│   ├── 00_run_full_pipeline.py
│   ├── 01_bronze_ingestion.py
│   ├── 02_silver_cleaning.py
│   ├── 03_gold_business_tables.py
│   └── 04_data_quality_checks.py
│
├── dashboard/
│   └── dashboard screenshots or exported dashboard files
│
├── sql/
│   ├── create_schema.sql
│   └── 05_dashboard_queries.sql
│
├── README.md
└── prompt.md
```

---

## SQL Setup

Create `sql/create_schema.sql`:

```sql
USE CATALOG workspace;

CREATE SCHEMA IF NOT EXISTS taxi_weather;

USE SCHEMA taxi_weather;

CREATE VOLUME IF NOT EXISTS landing;
CREATE VOLUME IF NOT EXISTS checkpoints;
```

---

## Pipeline Requirements

Build a Medallion Architecture pipeline with Bronze, Silver, and Gold layers.

---

## 00_run_full_pipeline.py

Create an orchestration script that runs these notebooks/scripts in order:

```text
01_bronze_ingestion
02_silver_cleaning
03_gold_business_tables
04_data_quality_checks
```

Use `dbutils.notebook.run()` and print the status, start time, end time, and duration of each stage.

---

## 01_bronze_ingestion.py

Read the raw source files from the landing volume and create these Bronze Delta tables:

```text
workspace.taxi_weather.bronze_yellow_taxi
workspace.taxi_weather.bronze_taxi_zones
workspace.taxi_weather.bronze_weather_raw
```

Input paths:

```text
/Volumes/workspace/taxi_weather/landing/taxi/yellow/*.parquet
/Volumes/workspace/taxi_weather/landing/taxi_zones/taxi_zone_lookup.csv
/Volumes/workspace/taxi_weather/landing/weather/*.json
```

Important: Unity Catalog does not support `input_file_name()`. Use:

```python
col("_metadata.file_path").alias("_source_file")
```

Add these metadata columns:

```text
_source_file
_ingestion_ts
```

---

## 02_silver_cleaning.py

Create these Silver tables:

```text
workspace.taxi_weather.silver_yellow_taxi_trips
workspace.taxi_weather.silver_taxi_zones
workspace.taxi_weather.silver_weather_hourly
```

### Taxi Cleaning Rules

Apply these cleaning and standardization rules:

- Convert pickup timestamp to `pickup_ts`.
- Convert dropoff timestamp to `dropoff_ts`.
- Cast numeric fields to correct types.
- Create `pickup_date`.
- Create `pickup_hour_ts`.
- Create `pickup_hour`.
- Create `pickup_day_of_week`.
- Calculate `trip_duration_minutes`.
- Calculate `avg_speed_mph`.
- Remove records where `pickup_ts` is null.
- Remove records where `dropoff_ts` is null.
- Remove records where `dropoff_ts <= pickup_ts`.
- Remove records where `trip_distance_miles <= 0`.
- Remove records where `trip_distance_miles >= 100`.
- Remove records where `total_amount <= 0`.
- Remove records where `total_amount >= 500`.
- Remove records where `trip_duration_minutes <= 0`.
- Remove records where `trip_duration_minutes >= 240`.

### Important Month-Matching Rule

Some raw taxi files contain bad pickup dates such as old years or out-of-month records. Add a rule to keep only records where the pickup month matches the month in the source file name.

Example:

```text
yellow_tripdata_2024-01.parquet → keep only 2024-01 pickup records
yellow_tripdata_2024-02.parquet → keep only 2024-02 pickup records
yellow_tripdata_2024-03.parquet → keep only 2024-03 pickup records
```

Implementation idea:

```python
source_year_month = regexp_extract(_source_file, r"yellow_tripdata_(\d{4}-\d{2})", 1)
pickup_year_month = date_format(pickup_ts, "yyyy-MM")
keep records where pickup_year_month == source_year_month
```

### Weather Cleaning Rules

Flatten the Open-Meteo JSON hourly arrays into one row per hour.

Include:

```text
weather_ts
weather_date
weather_hour_ts
temperature_f
relative_humidity_pct
precipitation_in
rain_in
snowfall_in
weather_code
wind_speed_mph
weather_condition
```

Create a readable `weather_condition` column:

```text
snowfall > 0        → Snow
rain > 0            → Rain
precipitation > 0   → Precipitation
wind_speed >= 20    → Windy
otherwise           → Clear/Cloudy
```

---

## 03_gold_business_tables.py

Create these dashboard-ready Gold tables:

```text
workspace.taxi_weather.gold_daily_borough_weather_kpis
workspace.taxi_weather.gold_hourly_weather_impact
workspace.taxi_weather.gold_zone_performance
workspace.taxi_weather.gold_weather_condition_summary
```
---

## README Requirement

Create a detailed `README.md` that explains:

```text
Project overview
Business objectives
Data sources
Repository structure
Databricks file structure
Medallion architecture
Script descriptions
SQL files
Dashboard pages
How to run the project
How to test by adding March data
Data quality rules
Output tables
Future improvements
```

---

## Testing Requirement

The project must pass this test:

1. Upload January and February taxi files, taxi zone lookup, and weather JSON.
2. Run the full pipeline.
3. Build or refresh the dashboard.
4. Upload `yellow_tripdata_2024-03.parquet`.
5. Rerun the full pipeline.
6. Refresh the dashboard.

Expected result:

```text
Dashboard includes March 2024 data.
Total trips increase.
Total revenue increases.
Date range extends to 2024-03-31.
Weather impact metrics update.
Zone performance metrics update.
```

---

## Final Deliverables

Create:

```text
scripts/00_run_full_pipeline.py
scripts/01_bronze_ingestion.py
scripts/02_silver_cleaning.py
scripts/03_gold_business_tables.py
scripts/04_data_quality_checks.py
sql/create_schema.sql
sql/05_dashboard_queries.sql
README.md
```
