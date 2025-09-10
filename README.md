# NYC Taxi Data Pipeline

A data engineering project that processes NYC taxi trip data using Databricks and creates visualizations in Power BI.

<img width="2860" height="1220" alt="databricks_reference_architecture" src="https://github.com/user-attachments/assets/f2a0d539-86e8-4071-9df8-e4296718c132" />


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
- NYC taxi dataset uploaded to Databricks - download the data from this public repository here (https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

### Step 1: Upload Data
1. Download NYC taxi data (CSV format)
2. Upload to Databricks FileStore
3. Create table named `yellow_tripdata_sample`

### Step 2: Run the Notebooks
Run these notebooks in order in your Databricks workspace:

**Data_Exploration_and_Profiling.py**
- Looks at the raw data to understand what we have
- Counts rows, checks for missing values
- Shows sample data and basic statistics

**Data_Cleaning_Pipeline.py**  
- Removes bad records (negative amounts, invalid dates, etc.)
- Filters out extreme outliers
- Creates clean dataset: `yellow_tripdata_clean`

**Feature_engineering.py**
- Adds new columns like hour of pickup, trip duration, tip percentage
- Creates weekend/weekday flags
- Makes data more useful for analysis
- Creates enriched dataset: `yellow_tripdata_enriched`

**Data_Quality_Checks.py**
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

Unable to upload the Power BI file here because of the file size limit. Will soon upload it to a public workspace and post the link here 

<img width="1313" height="718" alt="NYC Taxi Power BI Dashboard" src="https://github.com/user-attachments/assets/948ba8f2-6eb2-4f49-a8ac-6e313721aa79" />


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
- Creating views that are easy to visualize
- Exporting CSV files as backup
- Formatting data for optimal dashboard performance

<img width="1313" height="718" alt="NYC Taxi Power BI Dashboard" src="https://github.com/user-attachments/assets/9ae993f8-e65d-4fe7-9826-f915397a68a9" />

## Data Pipeline Flow

+---------------------------+
|  Raw CSV / Parquet Data   |
+---------------------------+
         |
         v
+-----------------------+
|   Data Exploration    |
|  (Understand the data)|
+-----------------------+
         |
         v
+-----------------------+
|    Data Cleaning      |
|  (Remove bad records) |
+-----------------------+
         |
         v
+--------------------------+
|   Feature Engineering    |
|   (Add useful columns)   |
+--------------------------+
         |
         v
+------------------------+
|  Quality Validation    |
|   (Check our work)     |
+------------------------+
         |
         v
+----------------------------+
|  Create Analytics Tables   |
|   (Summarize for insights) |
+----------------------------+
         |
         v
+----------------------------+
|     Power BI Dashboard     |
|    (Visualize results)     |
+----------------------------+


## Key Files

- **Notebooks**: The 6 Python files that process the data
- **Power BI File**: Dashboard with charts and analysis
- **Sample Data**: Small dataset for testing
- **Screenshots**: Images showing what the final dashboard looks like
- **Src**: csv / parquet files used

## Running the Project

1. **Clone this repository**
2. **Upload notebooks to Databricks**
3. **Upload your taxi data**
4. **Run notebooks 01-06 in order**
5. **Open Power BI and connect to your Databricks tables**
6. **Create charts using the processed data**

## Troubleshooting

**Common Issues:**
- Make sure to run notebooks in the correct order
- Check that your data upload completed successfully
- Verify Databricks cluster is running when connecting from Power BI
- If Power BI connection fails, try exporting CSV files instead

**Data Issues:**
- If you get casting errors, there might be unexpected characters in your data
- Missing data is normal - the cleaning step handles this
- Very small datasets might not show interesting patterns

## What You'll Learn

This project demonstrates:
- How to clean messy real-world data
- Creating useful features from raw data  
- Building data quality checks
- Connecting different tools in a data pipeline
- Creating business dashboards from processed data

## Sample Results

After running all steps, you'll have:
- Clean dataset with 95%+ data quality
- Summary tables showing trip patterns
- Power BI dashboard with multiple charts
- Understanding of NYC taxi usage patterns

The dashboard will show things like:
- What hours are busiest for taxi rides
- How tipping differs by payment method
- Weekend vs weekday trip patterns
- Most popular pickup locations

## Future Improvements

Ideas to extend this project:
- Add more advanced analytics
- Include weather data for demand forecasting
- Create automated data refresh
- Add more sophisticated visualizations
- Analyze seasonal trends

## Contact

Feel free to reach out if you have questions about this project or want to discuss data engineering!

---********Narendar Mandala********-------
---

*This project was built to learn data engineering concepts using real NYC taxi data. The focus is on demonstrating a complete data pipeline from raw data to business insights.*
