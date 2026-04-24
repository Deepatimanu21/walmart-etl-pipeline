# Walmart Sales ETL Pipeline

## Project Overview
This project demonstrates an end-to-end ETL (Extract, Transform, Load) pipeline built using Python and SQL on Walmart sales data. The goal is to clean and transform raw sales data, store it in a structured database, and perform analytical queries to extract meaningful business insights.

---

## Objective
- Build a complete data pipeline from raw CSV to structured database
- Perform data cleaning and feature engineering
- Store processed data in SQLite
- Analyze data using SQL queries
- Visualize key business insights

---

## Tech Stack
- Python (Pandas, Matplotlib)
- SQL (SQLite)
- Jupyter Notebook / Kaggle Notebook

---

## ETL Pipeline

### Extract
- Loaded Walmart sales dataset (CSV format)

### Transform
- Converted Date column to datetime format
- Handled outliers in Weekly_Sales using quantile method (95th percentile)
- Created new features:
  - Year
  - Month
  - Week
- Removed duplicate records

### Load
- Stored cleaned dataset into SQLite database
- Created table for structured querying

---

## Analysis Performed (SQL Queries)
- Total sales per store
- Monthly sales trends
- Holiday vs non-holiday sales comparison
- Top-performing stores
- Peak sales week identification

---

## Visualizations
- Monthly Sales Trend (Line Chart)
- Top 5 Stores by Sales (Bar Chart)
- Holiday vs Non-Holiday Sales Comparison

---

## Key Learnings
- End-to-end ETL pipeline design
- Data cleaning and feature engineering techniques
- SQL-based data analysis
- Handling real-world structured datasets
- Basic business insights generation

---

## How to Run
1. Clone the repository
2. Open the Jupyter/Kaggle notebook
3. Run all cells step by step
4. View SQL outputs and visualizations

---

## Author
Manogna Deepati  
CSE (AIML) Student  

---

## Note
This project is built for learning and demonstrating data engineering fundamentals including ETL workflows, SQL querying, and data visualization.
