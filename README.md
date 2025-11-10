# Uber Rides Data Analysis using Python

## Overview
This project performs **Exploratory Data Analysis (EDA)** on Uber ride data to uncover meaningful insights about user behavior, ride patterns, and travel trends.  
The analysis covers data cleaning, preprocessing, visualization, and feature engineering to better understand when, why, and how people use Uber.

---

## Objectives
- Clean and preprocess the Uber dataset.
- Explore ride purposes, categories, and time patterns.
- Analyze ride distances and their distributions.
- Identify key trends by time of day, weekday, and month.
- Visualize correlations between variables and generate insights.

---

## Dataset
The dataset used in this project is **UberDataset.csv**, which contains information about Uber rides such as:

| Column Name | Description |
|--------------|-------------|
| START_DATE | Start time of the ride |
| END_DATE | End time of the ride |
| CATEGORY | Type of ride (Business or Personal) |
| START | Starting location |
| STOP | Destination location |
| MILES | Distance covered in miles |
| PURPOSE | Reason for the ride |

**Rows:** 1156  
**Columns:** 7

---

## Tools and Libraries Used
- **Python 3**
- **Pandas** – Data loading, cleaning, and manipulation  
- **NumPy** – Numerical computations  
- **Matplotlib** – Data visualization  
- **Seaborn** – Statistical plotting  
- **Datetime** – Date and time feature extraction  

---

## Steps in the Project

### 1. Data Loading and Exploration
- Import dataset using Pandas.
- Examine the data structure using `shape`, `info()`, and `isnull().sum()`.
- Identify missing and duplicate entries.

### 2. Data Cleaning
- Handle missing values in the `PURPOSE` column.
- Convert `START_DATE` and `END_DATE` to datetime format.
- Drop null and duplicate rows to ensure data consistency.

### 3. Feature Engineering
- Extract `date` and `time` from `START_DATE`.
- Create new features:
  - **day-night**: Categorizes rides into Morning, Afternoon, Evening, and Night.
  - **MONTH**: Extracted month of the ride.
  - **DAY**: Weekday of the ride.
- Encode categorical variables using `pd.get_dummies()`.

### 4. Exploratory Data Analysis (EDA)
Key visualizations created:
- Count plots for **Category** and **Purpose** of rides.
- Time-of-day distribution.
- Comparison of **Purpose vs. Category**.
- Monthly and weekday ride frequency.
- Correlation heatmap of numerical features.
- Distribution of ride distances using boxplots and histograms.

### 5. Insights
- Business rides dominate the dataset.
- Most frequent purposes are **Meetings** and **Meal/Entertainment**.
- Rides occur most often between **10 AM and 5 PM (Afternoon)**.
- Majority of rides are short-distance trips (0–20 miles).
- Ride frequency drops between **November and January**.
- Business and Personal rides are inversely correlated.

### 6. Output
The cleaned and processed dataset is saved as:
