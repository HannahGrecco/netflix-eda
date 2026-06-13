# 📊 Netflix Data Analysis (EDA + Data Cleaning)

## Project Overview

This project focuses on performing **data cleaning and exploratory data analysis (EDA)** on a Netflix dataset. The main goal was to understand the structure of the data, analyze its distribution, and identify potential outliers using statistical methods.

---

## Data Cleaning

In the initial stage of the project, the dataset was cleaned and prepared for analysis:

- Converted the columns **`As of`** and **`Netflix Release Date`** from `string` to `datetime` format
- Verified dataset structure:
  - 10 columns
  - 7,100 rows
- Checked for missing values:
  - One column contained missing values, but it was not relevant for the current outlier analysis

---

## Time Range Analysis

To understand the period covered by the dataset, the date range was analyzed using:

- Minimum and maximum values of the **`As of`** column

This helped define the temporal scope of the dataset.

---

## Exploratory Data Analysis (EDA)

In the exploratory phase (`02_exploratory_analysis`), the focus was on understanding data distribution and detecting anomalies.

### Distribution Analysis

- Used histograms and boxplots to visualize distributions
- Identified that the numerical variables do **not follow a normal distribution**
- Observed skewed distributions with long tails

---

## Outlier Detection

Based on the distribution results, the **Tukey method (IQR rule)** was applied:

- Calculated:
  - Q1 (25th percentile)
  - Q3 (75th percentile)
  - IQR (Interquartile Range)

- Defined boundaries:
  - Lower bound = Q1 - 1.5 × IQR
  - Upper bound = Q3 + 1.5 × IQR

### Results

- Outliers were detected in both analyzed variables
- Approximately 10% of the values in each numerical variable were identified as outliers
- These values were interpreted as **real high-performance content, not data errors**

---

## Key Insights

- The dataset contains **no missing values**
- Variables show **strongly skewed distributions**
- Outliers represent **extreme but valid behaviors**
- The data follows a **long-tail distribution typical of media consumption patterns**

---

## Tools Used

- Python
- Pandas
- Matplotlib
- Statistical analysis (IQR / Tukey method)

---

## Conclusion

This project demonstrates a complete data analysis pipeline, including cleaning, transformation, visualization, and statistical outlier detection. The results show that the dataset does not follow a normal distribution and contains meaningful extreme values that reflect real-world behavior.