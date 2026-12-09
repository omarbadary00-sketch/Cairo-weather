# 🌦️ Cairo Weather ETL Pipeline

An end-to-end weather data engineering project built with **Python, PySpark, Databricks, Delta Lake, and Power BI**.

The goal of this project is to build a complete ETL pipeline that extracts historical weather data for Cairo, processes it through a Medallion Architecture (Bronze, Silver, and Gold), and prepares it for analytical reporting and visualization.

This project is also a hands-on learning journey into data engineering concepts, including ETL workflows, data transformation, data quality, incremental loading, and data visualization.

---

## 📌 Project Overview

The pipeline uses weather data from the **Open-Meteo Historical Weather API**.

It extracts daily weather measurements for Cairo and processes them into structured datasets that can be used for analysis.

The main weather variables include:

- Maximum daily temperature
- Minimum daily temperature
- Daily precipitation

The project follows the Medallion Architecture, separating data into three layers:

- **Bronze:** Raw extracted weather data.
- **Silver:** Cleaned and transformed weather data.
- **Gold:** Aggregated datasets prepared for analysis.

---

## 🏗️ Architecture

```text
          Open-Meteo API
                 |
                 v
          Bronze Layer
          Raw Weather Data
                 |
                 v
          Silver Layer
       Cleaned & Transformed
                 |
                 v
            Gold Layer
          /           \
         v             v
   Monthly Gold   Seasonal Gold
          \           /
           \         /
            v       v
             Power BI
          Data Visualization
```

The pipeline is orchestrated using Databricks Workflows.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | API extraction and data handling |
| Requests | Sending HTTP requests to Open-Meteo |
| Pandas | Initial data preparation |
| PySpark | Distributed data processing |
| Databricks | Development and execution environment |
| Delta Lake | Reliable table storage and management |
| SQL | Data querying and aggregation |
| Databricks Workflows | Pipeline orchestration |
| Power BI | Data visualization and reporting |
| Git & GitHub | Version control and project documentation |

---

## 🌍 Data Source

**Open-Meteo Historical Weather API**

API endpoint:

```text
https://archive-api.open-meteo.com/v1/archive
```

### Initial extraction configuration

| Parameter | Value |
|---|---|
| Location | Cairo, Egypt |
| Latitude | 30.04 |
| Longitude | 31.24 |
| Start date | 2024-01-01 |
| End date | 2024-12-31 |
| Timezone | auto |

### Extracted variables

```python
daily = [
    "temperature_2m_max",
    "temperature_2m_min",
    "precipitation_sum"
]
```

The API returns daily weather observations in JSON format.

The response is converted into a Pandas DataFrame before being processed with PySpark.

---

## 🥉 Bronze Layer — Raw Data

**Notebook:** `bronze_weather`

The Bronze layer is responsible for extracting weather data from the Open-Meteo API and storing the original measurements.

Main operations:

1. Send an HTTP request to the API.
2. Check the API response.
3. Convert the JSON response into a Pandas DataFrame.
4. Convert the Pandas DataFrame into a Spark DataFrame.
5. Store the data as a Delta table.

**Table:**

```text
workspace.default.cairo_weather
```

The initial implementation used a full-load approach with the overwrite write mode.

An incremental loading upgrade is currently being developed to avoid repeatedly replacing the entire dataset.

---

## 🥈 Silver Layer — Data Transformation

**Notebook:** `silver_weather`

The Silver layer reads data from Bronze and prepares it for analytical use.

Main operations include:

- Reading the Bronze Delta table.
- Renaming columns into a more convenient structure.
- Converting date columns into appropriate date types.
- Preparing a cleaner dataset for aggregation.

**Table:**

```text
workspace.default.default_silver_cairo_weather
```

---

## 🥇 Gold Layer — Analytical Data

The Gold layer transforms the cleaned Silver data into aggregated datasets.

Two separate Gold notebooks were created.

### 1. Monthly Gold

**Notebook:** `first_gold_weather`

**Table:**

```text
workspace.default.cairo_weather_monthly_gold
```

The monthly dataset includes analytical metrics such as:

- Average maximum temperature.
- Average minimum temperature.
- Average temperature.
- Highest recorded temperature.
- Lowest recorded temperature.
- Total precipitation.
- Rainy days.
- Number of recorded days.

### 2. Seasonal Gold

**Notebook:** `second_gold_weather`

**Table:**

```text
workspace.default.cairo_weather_seasonal_gold
```

This table provides a seasonal view of the weather data, making it possible to compare weather patterns across seasons.

---

## 🔄 Pipeline Orchestration

The project uses **Databricks Workflows** to automate notebook execution.

The workflow follows this structure:

```text
bronze_weather
      |
      v
silver_weather
      |
      +------------------+
      |                  |
      v                  v
first_gold_weather  second_gold_weather
```

The two Gold notebooks run independently after Silver has completed.

The workflow has been created and successfully executed multiple times.

This ensures that the downstream layers are processed in the correct order.

---

## 🔍 Data Quality

A separate inspection notebook was created to examine the resulting datasets.

**Notebook:** `inspection`

The checks include:

- Checking for NULL values.
- Identifying duplicate records.
- Checking whether maximum temperature is lower than minimum temperature.
- Identifying negative precipitation values.

These checks help identify potential data problems before using the data for analysis.

---

## ⚡ Incremental Loading — In Progress

One of the current development goals is upgrading the original full-load pipeline to support incremental loading.

Instead of extracting the entire historical dataset every time, the pipeline is being upgraded to identify the latest date already available in Bronze and calculate the next extraction range.

### Concepts being implemented

**1. Incremental Extraction**

Extract only dates that are not already present in the Bronze table.

**2. Watermark**

Use the latest processed date to determine where the next extraction should begin.

**3. Delta MERGE**

Use Delta Lake MERGE to update existing records and insert new records without creating duplicate dates.

The intended logic is:

```sql
MERGE INTO workspace.default.cairo_weather AS t
USING new_weather_days AS s
ON t.time = s.time

WHEN MATCHED THEN UPDATE SET *

WHEN NOT MATCHED THEN INSERT *
```

The incremental loading implementation is still being developed and tested. It should not yet be considered a fully completed production feature.

---

## 📊 Power BI Integration

Power BI is being used as the reporting and visualization layer.

The existing Power BI semantic model connects to the Databricks Gold data using DirectQuery.

The main visualization concept is an interactive **Circular Weather Calendar**.

### Circular Weather Calendar

The design places all twelve months around a circular clock-like chart.

It includes two interactive modes:

**☀ Sun Mode — Maximum Temperature**

Displays monthly average maximum temperatures.

**🌙 Moon Mode — Minimum Temperature**

Displays monthly average minimum temperatures.

### Three Weather Categories

Each month is assigned a color according to its temperature:

| Category | Color |
|---|---|
| Summer clothes | Orange / Yellow |
| Mild weather | Green / Teal |
| Winter clothes | Blue |

The initial proposed thresholds are:

| Mode | Winter | Mild | Summer |
|---|---|---|---|
| Maximum | Below 18°C | 18–28°C | Above 28°C |
| Minimum | Below 12°C | 12–22°C | Above 22°C |

These are configurable visualization thresholds, not official meteorological classifications.

The interactive circular chart is a planned visualization upgrade, not yet a completed feature.

---

## 📁 Project Structure

```text
Cairo-Weather-ETL/
│
├── bronze_weather
│
├── silver_weather
│
├── first_gold_weather
│
├── second_gold_weather
│
├── inspection
│
└── README.md
```

The notebooks are maintained separately in Databricks, with a Workflow controlling their execution order.

---

## 🎯 Learning Objectives

This project explores practical data engineering concepts:

- Understanding the complete ETL process.
- Working with external APIs.
- Handling JSON responses.
- Using Pandas and PySpark together.
- Building a Medallion Architecture.
- Creating and managing Delta tables.
- Performing data transformations and aggregations.
- Implementing data quality checks.
- Orchestrating workflows in Databricks.
- Learning incremental data loading and watermarking.
- Understanding Delta Lake MERGE operations.
- Connecting Databricks to Power BI.

---

## 🚀 Future Improvements

- Complete incremental loading in Bronze.
- Implement persistent watermark management.
- Improve pipeline error handling and logging.
- Add more robust data quality checks.
- Optimize downstream Silver and Gold processing.
- Complete the interactive Power BI circular calendar.
- Expand the project to support additional cities.
- Introduce historical weather comparisons and more analytical dashboards.

---

## 📌 Project Status

| Component | Status |
|---|---|
| Open-Meteo API extraction | ✅ Completed |
| Bronze layer | ✅ Initial implementation completed |
| Silver layer | ✅ Completed |
| Monthly Gold | ✅ Completed |
| Seasonal Gold | ✅ Completed |
| Data quality inspection | ✅ Implemented |
| Databricks Workflow | ✅ Completed |
| Incremental loading | 🔄 In progress |
| Watermark management | 🔄 Planned |
| Power BI DirectQuery connection | ✅ Existing connection |
| Interactive circular visualization | 🔄 Planned |

---

## 👨‍💻 About This Project

This project was developed as a practical introduction to data engineering.

Rather than simply writing code to move data between tables, the objective is to understand how a complete data pipeline works, why each layer exists, how data moves through the system, and how the final datasets become useful for real-world analysis.

The project is being developed incrementally, with a focus on understanding the underlying concepts and improving the implementation step by step.
