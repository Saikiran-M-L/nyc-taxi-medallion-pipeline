# Project Screenshots Guide

This folder contains renamed screenshots for the **NYC Taxi Demand, Revenue & Weather Impact Dashboard** Databricks project.

Each image documents an important part of the project, including Databricks schema setup, raw data volume structure, dashboard output, and validation after adding the March 2024 testing file.

---

## Screenshot Summary

| # | File Name | Description |
|---:|---|---|
| 1 | `01_catalog_taxi_weather_schema.png` | Databricks Catalog Explorer showing the `workspace.taxi_weather` schema with Bronze, Silver, and Gold Delta tables plus the `landing` and `checkpoints` volumes. |
| 2 | `02_landing_volume_folder_structure.png` | Databricks Unity Catalog `landing` volume showing the raw source-data folders: `taxi`, `taxi_zones`, and `weather`. |
| 3 | `03_dashboard_executive_summary.png` | Dashboard Page 1: Executive Summary showing KPI cards, daily trip trend, daily revenue trend, revenue by borough, and taxi demand by hour of day. |
| 4 | `04_dashboard_weather_zone_performance.png` | Dashboard Page 2: Weather and Zone Performance Analysis showing trips by weather condition, average hourly demand by weather, and zone performance details. |
| 5 | `05_validation_march_data_loaded.png` | Validation query confirming the March test file was successfully processed. The result shows trip counts for January, February, and March 2024. |
| 6 | `06_sql_create_schema_and_volumes.png` | SQL setup script used to create the `taxi_weather` schema and the `landing` and `checkpoints` volumes in Databricks. |
| 7 | `07_create_landing_folders_notebook.png` | Databricks notebook used to create and verify the landing volume directory structure with `taxi`, `taxi_zones`, and `weather` folders. |

---

## Image Details

### 1. 01 Catalog Taxi Weather Schema

**File:** `01_catalog_taxi_weather_schema.png`

**Description:** Databricks Catalog Explorer showing the `workspace.taxi_weather` schema with Bronze, Silver, and Gold Delta tables plus the `landing` and `checkpoints` volumes.

![01 Catalog Taxi Weather Schema](01_catalog_taxi_weather_schema.png)

---

### 2. 02 Landing Volume Folder Structure

**File:** `02_landing_volume_folder_structure.png`

**Description:** Databricks Unity Catalog `landing` volume showing the raw source-data folders: `taxi`, `taxi_zones`, and `weather`.

![02 Landing Volume Folder Structure](02_landing_volume_folder_structure.png)

---

### 3. 03 Dashboard Executive Summary

**File:** `03_dashboard_executive_summary.png`

**Description:** Dashboard Page 1: Executive Summary showing KPI cards, daily trip trend, daily revenue trend, revenue by borough, and taxi demand by hour of day.

![03 Dashboard Executive Summary](03_dashboard_executive_summary.png)

---

### 4. 04 Dashboard Weather Zone Performance

**File:** `04_dashboard_weather_zone_performance.png`

**Description:** Dashboard Page 2: Weather and Zone Performance Analysis showing trips by weather condition, average hourly demand by weather, and zone performance details.

![04 Dashboard Weather Zone Performance](04_dashboard_weather_zone_performance.png)

---

### 5. 05 Validation March Data Loaded

**File:** `05_validation_march_data_loaded.png`

**Description:** Validation query confirming the March test file was successfully processed. The result shows trip counts for January, February, and March 2024.

![05 Validation March Data Loaded](05_validation_march_data_loaded.png)

---

### 6. 06 Sql Create Schema And Volumes

**File:** `06_sql_create_schema_and_volumes.png`

**Description:** SQL setup script used to create the `taxi_weather` schema and the `landing` and `checkpoints` volumes in Databricks.

![06 Sql Create Schema And Volumes](06_sql_create_schema_and_volumes.png)

---

### 7. 07 Create Landing Folders Notebook

**File:** `07_create_landing_folders_notebook.png`

**Description:** Databricks notebook used to create and verify the landing volume directory structure with `taxi`, `taxi_zones`, and `weather` folders.

![07 Create Landing Folders Notebook](07_create_landing_folders_notebook.png)

---

