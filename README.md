# Transfermarkt API – Databricks & Power BI

End-to-end Data Engineering and Analytics project focused on extracting, processing, and analyzing South American football players competing in Europe's five major football leagues.

The project uses the Transfermarkt API as its primary data source, Python for data extraction, Databricks and SQL for data processing, and Power BI for analytics and visualization.

## Project Overview

The main objective is to build a data pipeline that consolidates football player information from the following leagues:

- Premier League (England)
- La Liga (Spain)
- Bundesliga (Germany)
- Serie A (Italy)
- Ligue 1 (France)

The resulting dataset enables the analysis of South American players across Europe's top five leagues, focusing on player demographics, market values, nationalities, clubs, and playing positions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | API integration and data extraction |
| Transfermarkt API | Football player data source |
| Databricks | Data processing and transformation |
| SQL | Data consolidation and transformation |
| Delta Lake | Structured data storage |
| Power BI | Data modeling, analytics, and visualization |
| GitHub | Version control and project documentation |

## Data Architecture

The project follows a Medallion Architecture approach, organized into Bronze and Silver layers.

### 1. Bronze Layer – Data Extraction

Python is used to connect to the Transfermarkt API and retrieve football player information across the five leagues.

The extraction process includes:
- Retrieving clubs participating in each competition.
- Extracting player information for each club.
- Enriching incomplete player attributes using individual player profiles when necessary.
- Consolidating the extracted data into structured files.

### 2. Silver Layer – Data Consolidation and Transformation

Databricks and SQL are used to consolidate and prepare the extracted data.

Key transformations include:
- Combining player datasets from the five leagues.
- Standardizing data types and column structures.
- Handling missing values and data quality issues.
- Cleaning and preparing attributes for analytical consumption.

The resulting dataset is stored as a Delta table and serves as the primary data source for Power BI.

### 3. Gold Layer – Analytics and Visualization

Business-oriented transformations, analytical calculations, KPIs, and visualizations are developed in Power BI.

The dashboard, **CONMEBOL Market Watch**, focuses on South American players competing in Europe's top five leagues.

Key analytical dimensions include:
- Player nationality and country distribution.
- Market value analysis.
- Club and league distribution.
- Playing positions.
- Player demographics and age distribution.

## Data Refresh and Automation

The project incorporates scheduled execution to keep the data and analytical reports up to date.

- Databricks Jobs: Scheduled execution of the data extraction and processing workflows (every Thursday at 10 AM)
- Power BI Scheduled Refresh: Automated refresh of the semantic model to reflect the latest available data (every Thursday at 11:30)

Historical snapshots can also be accumulated over time, enabling future analysis of market value trends and changes in player distribution.

## Repository Structure

```text
transfermarkt-api-python-databricks-sql-powerbi/
│
├── 01_bronze/
│   └── extract_transfermarkt
│
├── 02_silver/
│   └── transform_players
│
├── 03_gold/
│   └── power_bi_dashboard
│
└── README.md
```

## Project Goals

This project demonstrates practical experience in:

- Working with external APIs and extracting structured data using Python.
- Building data processing workflows in Databricks.
- Applying SQL transformations and data quality practices.
- Implementing a Medallion Architecture.
- Storing analytical datasets using Delta Lake.
- Developing interactive dashboards and business intelligence solutions with Power BI.
- Scheduling and automating data refresh workflows.

## Dashboard

**CONMEBOL Market Watch**

*South American Players in Europe's Top 5 Leagues*

