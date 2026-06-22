# NYC Taxi Demand, Revenue & Weather Impact Dashboard

## Project Overview

This project is a Databricks-based Data Engineering project that combines NYC Yellow Taxi trip data with historical NYC weather data to analyze taxi demand, revenue performance, and the impact of weather conditions on taxi activity.

The project follows the Medallion Architecture pattern using Bronze, Silver, and Gold layers. Raw data is ingested into Bronze tables, cleaned and standardized in Silver tables, and aggregated into dashboard-ready Gold tables.

The final output is a Databricks dashboard that reports two main business objectives:

1. **Taxi Demand and Revenue Performance**
   - Analyze taxi trips, revenue, average fare, average speed, and demand patterns by date, hour, borough, and pickup zone.

2. **Weather Impact on Taxi Activity**
   - Analyze how weather conditions such as rain, snow, precipitation, temperature, and wind affect taxi demand and revenue.

---

## Business Objectives

### Objective 1: Taxi Demand and Revenue Analysis

This objective answers questions such as:

- How many taxi trips occurred during the analysis period?
- Which boroughs generated the most trips and revenue?
- What are the peak taxi demand hours?
- Which pickup zones are the busiest?
- How does daily revenue change over time?

### Objective 2: Weather Impact Analysis

This objective answers questions such as:

- How does taxi demand change under different weather conditions?
- Does rain or snow impact trip volume?
- How does average taxi speed change during bad weather?
- Which weather conditions generate the most revenue?

---

## Technology Stack

| Tool / Platform | Purpose |
| --- | --- |
| Databricks Free Edition | Data engineering platform |
| Apache Spark / PySpark | Data processing and transformations |
| Delta Lake | Storage format for Bronze, Silver, and Gold tables |
| Unity Catalog Volumes | File storage for uploaded raw datasets |
| Databricks SQL | SQL queries and validation |
| Databricks Dashboard | Final reporting dashboard |
| GitHub | Project version control and submission |

---

## Data Sources

### Dataset 1: NYC Yellow Taxi Trip Records

**Source:**  
[NYC Taxi & Limousine Commission Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

**Files used:**

| Use | File |
| --- | --- |
| Initial load | `yellow_tripdata_2024-01.parquet` |
| Initial load | `yellow_tripdata_2024-02.parquet` |
| Testing file | `yellow_tripdata_2024-03.parquet` |

The January and February 2024 files are used for the initial load. The March 2024 file is kept separately and added later to test whether the pipeline and dashboard update correctly when new data is introduced.

### Dataset 2: Taxi Zone Lookup Table

**Source:**  
[Taxi Zone Lookup CSV](https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv)

**File used:**

```text
taxi_zone_lookup.csv
```

This lookup table maps taxi location IDs to boroughs and taxi zones. It is used to enrich taxi trip records with pickup borough and pickup zone information.

### Dataset 3: NYC Historical Weather Data

**Source:**  
Open-Meteo Historical Weather API

**File used:**

```text
open_meteo_nyc_2024_q1.json
```

The API response is saved as a JSON file and uploaded into Databricks.

**API URL:**

```text
https://archive-api.open-meteo.com/v1/archive?latitude=40.7128&longitude=-74.0060&start_date=2024-01-01&end_date=2024-03-31&hourly=temperature_2m,relative_humidity_2m,precipitation,rain,snowfall,weather_code,wind_speed_10m&timezone=America%2FNew_York&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch
```

The weather dataset contains hourly weather observations for New York City from January 1, 2024 through March 31, 2024.

---

## Repository Structure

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
│   └── NYC_Taxi_Demand_Revenue_Weather_Impact_Dashboard
│
├── sql/
│   ├── create_schema.sql
│   └── 05_dashboard_queries.sql
│
└── README.md
```

---

## Databricks File Architecture

Raw source files are uploaded into a Unity Catalog volume.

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

The March taxi file is not uploaded during the initial load. It is uploaded later for testing:

```text
/Volumes/workspace/taxi_weather/landing/taxi/yellow/yellow_tripdata_2024-03.parquet
```

---

## Databricks Schema and Volume Setup

The following schema and volumes are created in Databricks:

```sql
USE CATALOG workspace;

CREATE SCHEMA IF NOT EXISTS taxi_weather;

USE SCHEMA taxi_weather;

CREATE VOLUME IF NOT EXISTS landing;
CREATE VOLUME IF NOT EXISTS checkpoints;
```

The `landing` volume stores the uploaded raw files. The `checkpoints` volume is reserved for future streaming or incremental processing enhancements.

---

## Medallion Architecture

This project uses the Bronze, Silver, and Gold data lakehouse architecture.

```text
Raw Data Sources
│
├── NYC Yellow Taxi Parquet files
├── Taxi Zone Lookup CSV
└── Open-Meteo Weather JSON
        │
        ▼
Bronze Layer
│
├── bronze_yellow_taxi
├── bronze_taxi_zones
└── bronze_weather_raw
        │
        ▼
Silver Layer
│
├── silver_yellow_taxi_trips
├── silver_taxi_zones
└── silver_weather_hourly
        │
        ▼
Gold Layer
│
├── gold_daily_borough_weather_kpis
├── gold_hourly_weather_impact
├── gold_zone_performance
└── gold_weather_condition_summary
        │
        ▼
Databricks Dashboard
```

---

## Pipeline Scripts

### `00_run_full_pipeline.py`

This script runs the full pipeline from start to finish.

It executes the following scripts in order:

1. `01_bronze_ingestion.py`
2. `02_silver_cleaning.py`
3. `03_gold_business_tables.py`
4. `04_data_quality_checks.py`

This is useful for rerunning the entire project after new source data is added.

### `01_bronze_ingestion.py`

Loads raw files from the Databricks landing volume into Bronze Delta tables.

Bronze tables:

| Table | Description |
| --- | --- |
| `bronze_yellow_taxi` | Raw NYC Yellow Taxi trip records |
| `bronze_taxi_zones` | Raw taxi zone lookup table |
| `bronze_weather_raw` | Raw Open-Meteo weather JSON data |

The Bronze layer keeps the data close to its original form while adding ingestion metadata such as source file path and ingestion timestamp.

### `02_silver_cleaning.py`

Cleans, standardizes, and validates raw Bronze data.

Silver tables:

| Table | Description |
| --- | --- |
| `silver_yellow_taxi_trips` | Cleaned taxi trip records |
| `silver_taxi_zones` | Cleaned taxi zone reference data |
| `silver_weather_hourly` | Flattened hourly weather records |

Key cleaning rules include:

- Remove trips with invalid pickup or dropoff timestamps.
- Remove trips where dropoff time is before pickup time.
- Remove trips with invalid trip distances.
- Remove trips with invalid total amount values.
- Remove trips with unrealistic trip durations.
- Keep only taxi records where the pickup month matches the month in the source file name.
- Standardize weather fields into hourly records.

The month-matching rule is important because some raw taxi records contain incorrect pickup dates outside the expected file month.

Example:

```text
yellow_tripdata_2024-01.parquet should only contain January 2024 pickup dates.
yellow_tripdata_2024-02.parquet should only contain February 2024 pickup dates.
yellow_tripdata_2024-03.parquet should only contain March 2024 pickup dates.
```

### `03_gold_business_tables.py`

Creates business-ready Gold tables used by the dashboard.

Gold tables:

| Table | Description |
| --- | --- |
| `gold_daily_borough_weather_kpis` | Daily taxi demand, revenue, and weather KPIs by borough |
| `gold_hourly_weather_impact` | Hourly taxi demand and weather impact metrics |
| `gold_zone_performance` | Pickup zone performance metrics |
| `gold_weather_condition_summary` | Weather condition summary metrics |

Borough values are standardized for cleaner dashboard reporting:

| Original Value | Standardized Value |
| --- | --- |
| `EWR` | `Newark Airport` |
| `Unknown` | `Other / Unknown` |
| `N/A` | `Other / Unknown` |
| `NULL` | `Other / Unknown` |

### `04_data_quality_checks.py`

Validates output tables and checks that the pipeline ran successfully.

Example checks include:

- Row counts for Bronze, Silver, and Gold tables.
- Taxi date range validation.
- Weather date range validation.
- Gold table preview checks.
- Borough value validation.

Example validation query:

```sql
SELECT
  MIN(pickup_date) AS min_pickup_date,
  MAX(pickup_date) AS max_pickup_date,
  COUNT(*) AS total_trips
FROM workspace.taxi_weather.silver_yellow_taxi_trips;
```

---

## SQL Files

### `create_schema.sql`

Creates the required Databricks catalog objects:

- Schema: `workspace.taxi_weather`
- Volume: `landing`
- Volume: `checkpoints`

### `05_dashboard_queries.sql`

Contains the SQL queries used in the Databricks dashboard visuals.

The dashboard queries include:

- Total Trips KPI
- Total Revenue KPI
- Average Fare KPI
- Average Speed KPI
- Daily Trips Trend
- Daily Revenue Trend
- Revenue by Borough
- Trips by Hour
- Trips by Weather Condition
- Average Trips per Hour by Weather
- Zone Performance Table

---

## Dashboard

The dashboard is stored in the `dashboard/` folder and built using Databricks Dashboard.

### Page 1: Executive Summary

Visuals included:

| Visual | Description |
| --- | --- |
| Total Trips KPI | Shows total taxi trips |
| Total Revenue KPI | Shows total taxi revenue |
| Average Fare KPI | Shows average trip amount |
| Average Speed KPI | Shows average taxi speed |
| Daily Trips Trend | Shows taxi demand trend over time |
| Daily Revenue Trend | Shows revenue trend over time |
| Revenue by Borough | Shows revenue grouped by borough |
| Trips by Hour | Shows hourly demand pattern |

### Page 2: Weather Impact and Zone Performance

Visuals included:

| Visual | Description |
| --- | --- |
| Trips by Weather Condition | Shows total trips by weather condition |
| Average Trips per Hour by Weather | Shows normalized hourly demand by weather condition |
| Zone Performance Table | Shows pickup zone-level trip and revenue metrics |

---

## How to Run the Project

### Step 1: Create Databricks schema and volumes

Run the SQL file:

```text
sql/create_schema.sql
```

This creates the required schema and volumes.

### Step 2: Upload source files

Upload the files into the Databricks landing volume.

Initial load files:

```text
yellow_tripdata_2024-01.parquet
yellow_tripdata_2024-02.parquet
taxi_zone_lookup.csv
open_meteo_nyc_2024_q1.json
```

Expected landing folder structure:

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

### Step 3: Run the full pipeline

Run:

```text
scripts/00_run_full_pipeline.py
```

This executes the Bronze, Silver, Gold, and data quality stages in sequence.

### Step 4: Open the dashboard

Open the Databricks dashboard from the `dashboard/` folder or from Databricks Dashboards.

Refresh the dashboard after the pipeline completes.

---

## Testing New Data

The project is designed so that adding a new monthly taxi file changes the Gold tables and dashboard output.

### Initial State

Only January and February taxi files are uploaded:

```text
yellow_tripdata_2024-01.parquet
yellow_tripdata_2024-02.parquet
```

The dashboard should show taxi demand and revenue for January and February 2024.

### Test Action

Upload the March taxi file:

```text
yellow_tripdata_2024-03.parquet
```

Upload location:

```text
/Volumes/workspace/taxi_weather/landing/taxi/yellow/
```

Then rerun:

```text
scripts/00_run_full_pipeline.py
```

### Expected Result

After rerunning the pipeline:

- Silver taxi table should include March 2024 records.
- Gold tables should update with March data.
- Dashboard date range should extend through March 2024.
- Total trips should increase.
- Total revenue should increase.
- Daily trips and revenue trend charts should show March values.
- Weather impact summaries should update.

Example validation query:

```sql
SELECT
  MIN(pickup_date) AS min_pickup_date,
  MAX(pickup_date) AS max_pickup_date,
  COUNT(*) AS total_trips
FROM workspace.taxi_weather.silver_yellow_taxi_trips;
```

Expected result after adding March:

```text
min_pickup_date: 2024-01-01
max_pickup_date: 2024-03-31
```

---

## Data Quality Rules

The project includes several data quality rules to improve reliability.

| Rule | Purpose |
| --- | --- |
| Pickup timestamp must not be null | Ensures each trip has a valid start time |
| Dropoff timestamp must not be null | Ensures each trip has a valid end time |
| Dropoff timestamp must be after pickup timestamp | Removes invalid trip records |
| Trip distance must be greater than 0 | Removes trips with invalid distance |
| Trip distance must be less than 100 miles | Removes unrealistic outliers |
| Total amount must be greater than 0 | Removes invalid fare records |
| Total amount must be less than 500 | Removes extreme fare outliers |
| Trip duration must be greater than 0 minutes | Removes invalid duration records |
| Trip duration must be less than 240 minutes | Removes unrealistic long trips |
| Pickup month must match source file month | Removes bad out-of-period records |
| Borough values are standardized | Improves dashboard readability |

---

## Key Output Tables

### `gold_daily_borough_weather_kpis`

Daily taxi demand, revenue, and weather metrics by borough.

Used for:

- Total Trips KPI
- Total Revenue KPI
- Average Fare KPI
- Average Speed KPI
- Daily Trips Trend
- Daily Revenue Trend
- Revenue by Borough

### `gold_hourly_weather_impact`

Hourly taxi demand and weather impact metrics.

Used for:

- Trips by Hour
- Hourly demand patterns
- Weather analysis by hour

### `gold_zone_performance`

Pickup zone performance metrics.

Used for:

- Zone Performance Table
- Top pickup zones
- Zone-level revenue analysis

### `gold_weather_condition_summary`

Weather condition summary metrics.

Used for:

- Trips by Weather Condition
- Average Trips per Hour by Weather

---

## Project Outcome

The final output is a Databricks dashboard that allows users to analyze:

- Total taxi trips
- Total taxi revenue
- Average trip amount
- Average taxi speed
- Daily demand trends
- Daily revenue trends
- Revenue by borough
- Trips by hour
- Weather impact on taxi demand
- Pickup zone performance

The project demonstrates a complete end-to-end data engineering workflow using real datasets, Medallion Architecture, Delta tables, SQL validation, and dashboard reporting.

---

## Future Improvements

Possible future improvements include:

- Use Databricks Auto Loader for incremental file ingestion.
- Add workflow scheduling for automated pipeline runs.
- Add more months of taxi data.
- Add more granular weather mapping by borough or airport station.
- Add forecasting for taxi demand.
- Add anomaly detection for unusual demand or revenue patterns.
- Add unit tests for transformation logic.
- Add data quality expectations using Delta Live Tables or another validation framework.

---

## Author

Project developed as a Data Engineering portfolio project using Databricks Free Edition.
