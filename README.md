# Data Cleaning Portfolio Project: NYC Airbnb Listing Quality Pipeline

A portfolio-ready Jupyter Notebook project for practicing and demonstrating real-world data cleaning skills using the open-source NYC Airbnb 2019 dataset.

The goal is to start with a raw, messy dataset and turn it into a clean, analysis-ready dataset with documented cleaning decisions, quality checks, visuals, and exportable outputs.

## Project Overview

This project follows a practical data-cleaning workflow similar to what you would do in a real analyst or data engineering role.

You will:

- Load a raw open-source dataset
- Inspect missing values, duplicate rows, invalid values, and data types
- Apply business-rule-based cleaning instead of blindly deleting data
- Clean text, categorical, numeric, and date columns
- Handle outliers carefully
- Engineer useful analysis features
- Scale and normalize numeric data
- Generate final quality checks
- Export a cleaned dataset and a data quality report
- Create portfolio visuals for GitHub, Kaggle, LinkedIn, or your personal website

## Dataset

**Dataset:** NYC Airbnb Open Data 2019  
**Source:** Public NYC Airbnb listing dataset available through Kaggle and GitHub mirrors  
**Rows:** Airbnb listings in New York City  
**Main columns:** Listing name, host name, neighbourhood group, neighbourhood, latitude, longitude, room type, price, minimum nights, reviews, last review, reviews per month, host listing count, availability

The notebook loads the CSV from a public GitHub raw URL:

```python
DATA_SOURCE = "https://raw.githubusercontent.com/ManarOmar/New-York-Airbnb-2019/master/AB_NYC_2019.csv"
```

If the URL does not work in your environment, download `AB_NYC_2019.csv` manually and place it in the same folder as the notebook.

Then change the data source line to:

```python
DATA_SOURCE = "AB_NYC_2019.csv"
```

## Repository Structure

```text
.
├── data_cleaning_portfolio_airbnb_nyc.ipynb
├── README.md
└── outputs/
    ├── airbnb_nyc_2019_cleaned.csv
    └── data_quality_report.md
```

The `outputs/` folder is created automatically when you run the notebook.

## Notebook Sections

The notebook is organized as a step-by-step project.

1. **Load the raw data**  
   Import libraries, load the dataset, and inspect the first few rows.

2. **First inspection**  
   Check shape, column names, data types, summary statistics, and sample rows.

3. **Standardize column names**  
   Clean column names so they are easier to use in Python and SQL-style workflows.

4. **Remove duplicates**  
   Check for duplicate rows and remove them when needed.

5. **Understand missing values**  
   Calculate missing-value counts and missing-value percentages.

6. **Clean missing values with business rules**  
   Fill or flag missing values based on what the column means.

7. **Clean text and categorical columns**  
   Normalize text fields, room types, neighbourhoods, and categorical values.

8. **Fix numeric columns and invalid values**  
   Handle invalid prices, invalid minimum-night values, and incorrect numeric data.

9. **Handle outliers without deleting useful data**  
   Cap extreme values using reasonable upper limits.

10. **Feature engineering after cleaning**  
    Add useful fields such as price buckets, activity status, and review flags.

11. **Scaling and normalization**  
    Apply MinMax scaling and standardization to numeric columns.

12. **Final quality checks**  
    Confirm the cleaned dataset is consistent and analysis-ready.

13. **Portfolio visuals**  
    Generate simple charts to show data quality and business insights.

14. **Export the cleaned output**  
    Save the cleaned CSV and markdown data quality report.

15. **Final portfolio summary**  
    Produce a short project summary that can be used on GitHub or LinkedIn.

## Skills Demonstrated

This project demonstrates:

- Data loading with pandas
- Missing-value analysis
- Duplicate detection
- Data type correction
- Date parsing
- Text cleaning
- Categorical cleaning
- Invalid-value handling
- Outlier treatment
- Feature engineering
- Scaling and normalization
- Exploratory data analysis
- Data quality reporting
- Clean CSV export
- Portfolio storytelling

## Cleaning Decisions

Some examples of cleaning logic used in the notebook:

- Missing listing names are filled with `"unknown_listing"`
- Missing host names are filled with `"unknown_host"`
- Missing `last_review` values are treated as listings with no recorded review
- Missing `reviews_per_month` values are filled with `0`
- Prices less than or equal to `0` are treated as invalid
- Extreme prices are capped instead of removing all expensive listings
- Extreme `minimum_nights` values are capped to reduce distortion
- Text columns are standardized with lowercase, trimming, and consistent formatting
- New flags are created to preserve information instead of hiding it

## Outputs

After running the notebook, you will get:

### 1. Cleaned dataset

```text
outputs/airbnb_nyc_2019_cleaned.csv
```

This file is ready for analysis, dashboards, or modeling.

### 2. Data quality report

```text
outputs/data_quality_report.md
```

This report summarizes:

- Original dataset shape
- Cleaned dataset shape
- Duplicate handling
- Missing values
- Invalid values
- Outlier handling
- Final notes

### 3. Visuals inside the notebook

The notebook includes portfolio-friendly charts such as:

- Missing-value percentage chart
- Price distribution
- Room type distribution
- Median price by neighbourhood group
- Availability patterns

## How to Run

### Option 1: Run on Kaggle

1. Create a new Kaggle Notebook.
2. Upload `data_cleaning_portfolio_airbnb_nyc.ipynb`.
3. Run all cells.
4. Download the files generated inside the `outputs/` folder.

### Option 2: Run on Google Colab

1. Open Google Colab.
2. Upload the notebook.
3. Run all cells.
4. If the GitHub CSV URL fails, upload `AB_NYC_2019.csv` manually and update `DATA_SOURCE`.

### Option 3: Run locally

Install the required packages:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Start Jupyter:

```bash
jupyter notebook
```

Open the notebook and run it from top to bottom.

## Requirements

```text
pandas
numpy
matplotlib
scikit-learn
jupyter
```

## Portfolio Summary

Cleaned and transformed the NYC Airbnb 2019 dataset into an analysis-ready dataset using pandas. The project covers missing-value treatment, duplicate removal, text cleaning, date parsing, invalid-value correction, outlier handling, feature engineering, scaling, and final data-quality validation. The final output includes a cleaned CSV, quality report, and portfolio-ready visuals that explain the data-cleaning process and business insights.

## Possible Extensions

You can improve this project further by adding:

- A Streamlit dashboard using the cleaned CSV
- A Power BI or Tableau dashboard
- A price prediction model
- A geospatial map using latitude and longitude
- A data validation layer using Great Expectations or Pandera
- A before-and-after data quality comparison report
- A short LinkedIn post explaining the project

## Suggested GitHub Description

```text
Portfolio data-cleaning project using NYC Airbnb 2019 data. Includes missing-value handling, outlier treatment, feature engineering, scaling, quality checks, visuals, and cleaned CSV export.
```

## License

This project is for learning and portfolio use. Please check the original dataset page for dataset-specific usage terms.
