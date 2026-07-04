# AI & Data Science Job Market Analysis (2025–2026)

## Project Overview

This project analyzes the **AI and Data Science Job Market (2025–2026)** dataset using Python and Pandas. The objective is to clean, validate, process, and analyze job market data to identify trends in salaries, job roles, experience levels, remote work, and hiring patterns.

The project demonstrates common data science techniques, including data preprocessing, descriptive statistics, grouping, correlation analysis, and data visualization.

---

## Dataset

The dataset contains information about AI and Data Science job postings, including:

* Job ID
* Job Title
* Company Information
* Country
* Salary
* Experience Level
* Education Requirements
* Remote Work Type
* Required Skills
* Job Posting Date
* Hiring Information

---

## Tools and Libraries

* Python
* Pandas
* Matplotlib
* Seaborn
* WordCloud
* KaggleHub

---

## Project Workflow

### 1. Data Collection

* Download the dataset using KaggleHub.
* Load the dataset into a Pandas DataFrame.

### 2. Data Processing

The following preprocessing steps were performed:

* Selected a subset of the dataset (first 550 rows).
* Checked for missing values.
* Filled missing values using appropriate methods (mode and median).
* Validated the dataset by checking:

  * Duplicate Job IDs
  * Negative salary values
  * Remote work categories
* Scaled salary values by dividing them by 1000.
* Combined the job posting month and year into a single date column.

---

## Data Analysis

The following analyses were performed:

* Dataset dimensions using `shape`
* Mean of numerical variables
* Median values
* Mode values
* Maximum and minimum values
* Correlation matrix (Pearson correlation)
* Frequency counts using `value_counts()`
* Grouping by:

  * Job Title
  * Experience Level
  * Country
  * Remote Work Type
* Salary comparisons across different categories

---

## Data Visualization

The project includes visualizations such as:

* Job title frequency charts
* Salary comparisons
* Experience level analysis
* Word Cloud of important terms

These visualizations help summarize the dataset and reveal important trends.

---

## Key Features

* Data Cleaning
* Missing Value Handling
* Data Validation
* Feature Engineering
* Statistical Analysis
* GroupBy Operations
* Correlation Analysis
* Data Visualization

---

## Team Contributions

### Raghad

* Dataset slicing

### Rimas

* Handling missing values

  * `isnull()`
  * `sum()`
  * `mode()`
  * `median()`
  * `fillna()`
* Data validation

  * `duplicated()`
  * `value_counts()`
* Data scaling

  * `head()`

### Rana

* Date conversion

  * `to_datetime()`
  * `astype()`
* Data analysis

  * `value_counts()`
  * `groupby()`

---

## Results

The analysis provides insights into:

* Average salaries across AI and Data Science positions
* Salary differences by experience level
* Distribution of remote and on-site jobs
* Most common job titles
* Relationships between numerical variables
* Country-based salary trends

---

## How to Run

1. Install the required libraries:

   ```bash
   pip install pandas matplotlib seaborn wordcloud kagglehub
   ```

2. Open the Jupyter Notebook:

   ```
   Data sience.ipynb
   ```

3. Run the notebook cells in order.

---

## Authors

* Raghad Al Malaq
* Rimas
* Rana

---

## License

This project was developed for educational purposes as part of a Data Science course.
