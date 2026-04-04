# Smartphone Data Cleaning & Exploratory Data Analysis

## Project Overview

This project focuses on cleaning and analyzing a smartphone dataset to transform raw, inconsistent data into a structured and analysis-ready format. The workflow includes preprocessing, validation, and exploratory data analysis (EDA) to uncover patterns in pricing, brand distribution, and feature relationships.

---

## Problem Statement

Raw datasets often contain missing values, duplicates, and inconsistencies that reduce their reliability for analysis. The objective of this project is to clean the dataset and extract meaningful insights that can support data-driven decisions.

---

## Dataset Description

The dataset contains smartphone-related attributes such as:

* Brand name
* Price
* Ratings (if available)
* Specifications (RAM, storage, etc.)

---

## Data Cleaning Summary

* Removed duplicate records to maintain data integrity
* Checked and handled missing values (minimal missing values observed)
* Standardized column formats and data types
* Verified dataset consistency before analysis

### Before vs After Cleaning

| Metric         | Before Cleaning | After Cleaning |
| -------------- | --------------- | -------------- |
| Total Rows     | 1020            | 981            |
| Total Columns  | 11              | 24             |
| Missing %      | 1.48%           | 0.25%          |
| Duplicates     | 0               | 0              |

**Notes:**

* Row count decreased after filtering/cleaning invalid or inconsistent entries.
* Column count increased due to feature engineering and extraction of new attributes.


---

## Exploratory Data Analysis (EDA)

The following analyses were performed:

* Distribution analysis of price
* Outlier detection using boxplots
* Correlation analysis between numerical features
* Brand-wise frequency analysis
* Missing value visualization using heatmap

---

## Key Insights

* The price distribution is right-skewed, indicating a larger number of budget and mid-range smartphones compared to premium devices
* No significant missing data issues were observed after cleaning
* Duplicate entries were minimal or removed completely
* Top brands dominate the dataset, with a few brands contributing to the majority of listings
* Correlation analysis shows that price is influenced by key numerical features (such as specifications)

---

## Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## Project Structure

```
├── eda_smartphone.ipynb   # Data cleaning and EDA
├── smartphone_cleaned.csv # Final cleaned dataset
├── README.md              # Project documentation
```

---

## Outcome

A clean, structured, and analysis-ready dataset has been produced, suitable for further machine learning tasks or business insights.

---

## Future Work

* Perform advanced statistical analysis
* Build predictive models (e.g., price prediction)
* Develop an interactive dashboard for visualization

---

## Conclusion

This project demonstrates the complete workflow of transforming raw data into actionable insights. It highlights the importance of data cleaning and exploratory analysis in building reliable data-driven solutions.
