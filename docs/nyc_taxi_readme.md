# NYC Taxi Data Pipeline

A data engineering project that processes NYC taxi trip data using Databricks and creates visualizations in Power BI.

## What This Project Does

This project takes raw NYC taxi data and transforms it into clean, analyzable data through a series of steps:
1. Explores the data to understand what we're working with
2. Cleans the data by removing errors and invalid records  
3. Creates new useful columns for analysis
4. Checks that our data quality is good
5. Creates summary tables for different business questions
6. Connects everything to Power BI for visualization

## Technology Used

- **Databricks** - For data processing and analysis
- **Apache Spark/PySpark** - For handling large datasets
- **Power BI** - For creating dashboards and charts
- **Python** - For data manipulation and analysis

## Project Structure

```
nyc-taxi-pipeline/
├── notebooks/           # The main data processing steps
├── power_bi/           # Power BI dashboard files
├── images/             # Screenshots and diagrams
├── docs/               # Documentation
└── README.md           # This file
```

## How to Run This Project

### Prerequisites
- Databricks account (free Community Edition works)
- Power BI Desktop (free)
- NYC taxi dataset uploaded to Databricks

### Step 1: Upload Data
1. Download NYC taxi data (CSV format)
2. Upload to Databricks FileStore
3. Create table named `yellow_tripdata_sample`

### Step 2: Run the Notebooks
Run these notebooks in order in your Databricks workspace:

**01_data_exploration.py**
- Looks at the raw data to understand what we have
- Counts rows, checks for missing values
- Shows sample data and basic statistics

**02_data_cleaning.py**  
- Removes bad records (negative amounts, invalid dates, etc.)
- Filters out extreme outliers
- Creates clean dataset: `yellow_tripdata_clean`

**03_feature_engineering.py**
- Adds new columns like hour of pickup, trip duration, tip percentage
- Creates weekend/weekday flags
- Makes data more useful for analysis
- Creates enriched dataset: `yellow_tripdata_enriched`

**04_data_quality_checks.py**
- Validates that our cleaning worked properly
- Checks for completeness and business rule compliance
- Creates quality report

**05_analytics_aggregations.py**
- Creates summary tables for different analyses
- Hourly patterns, payment methods, location stats
- Pre-calculated metrics for faster Power BI performance

**06_dashboard_prep.py**
- Prepares data specifically for Power BI
- Creates final views and export files

### Step 3: Set Up Power BI
1. Open Power BI Desktop
2. Connect to your Databricks workspace
3. Import the tables created in Step 2
4. Create visualizations and dashboard

## What Each Notebook Does

### Data Exploration
This notebook helps you understand your data before doing anything else. It shows you:
- How many records you have
- What columns exist and their data types  
- How much missing data there is
- Sample rows to see what the data looks like

### Data Cleaning
Raw data is messy, so this step:
- Removes rows with missing critical information
- Filters out obviously wrong data (like $0 fares or negative distances)
- Handles special characters and formatting issues
- Keeps only valid trips with reasonable values

### Feature Engineering  
This creates new columns that are more useful for analysis:
- `pickup_hour` - What hour of day the trip started
- `trip_duration_minutes` - How long the trip took
- `tip_percentage` - Tip amount as percent of fare
- `is_weekend` - Whether trip was on weekend
- `time_of_day` - Morning, Afternoon, Evening, or Night

### Data Quality Checks
After cleaning, this verifies everything worked:
- Confirms no critical fields are missing
- Checks that business rules are followed
- Validates the new calculated fields make sense

### Analytics Aggregations
Instead of analyzing millions of individual trips, this creates summary tables:
- Trips by hour of day
- Average fares by payment method
- Popular pickup locations
- Weekend vs weekday patterns

### Dashboard Prep
Gets the data ready for Power BI by:
- Cr