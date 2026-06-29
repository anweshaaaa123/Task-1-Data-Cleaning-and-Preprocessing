# Task 1: Data Cleaning and Preprocessing

## 📌 Project Overview

This project is part of the **Data Analyst Internship** assignment. The objective of this task is to clean and preprocess a raw dataset using **Python (Pandas)** to improve its quality and prepare it for further analysis.

The dataset used in this project is the **Customer Personality Analysis** dataset from Kaggle. It contains customer demographic details, purchasing behavior, and marketing campaign information.

The primary focus of this project is to identify and resolve common data quality issues such as missing values, duplicate records, inconsistent formatting, and incorrect data types.

---

# 📂 Dataset Information

* **Dataset Name:** Customer Personality Analysis
* **Source:** Kaggle
* **File Used:** `marketing_campaign.csv`

The dataset contains customer-related information, including:

* Customer ID
* Birth Year
* Education
* Marital Status
* Annual Income
* Number of Children
* Purchase History
* Marketing Campaign Responses
* Customer Enrollment Date
* Website Visits
* Product Spending

---

# 🎯 Project Objective

The objective of this project is to clean and prepare the dataset so that it can be used for Exploratory Data Analysis (EDA), visualization, or machine learning.

The following preprocessing tasks were performed:

* Identifying missing values
* Handling missing data
* Checking duplicate records
* Standardizing text values
* Renaming column names
* Converting date columns into the correct format
* Verifying and correcting data types
* Exporting the cleaned dataset

---

# 🛠️ Tools & Technologies Used

* Python
* Pandas
* Jupyter Notebook

---

# 📋 Data Cleaning Process

## 1. Importing Required Libraries

The project begins by importing the Pandas library, which is used for reading, cleaning, and manipulating the dataset.

```python
import pandas as pd
```

---

## 2. Loading the Dataset

The dataset is loaded into a Pandas DataFrame.

```python
df = pd.read_csv("marketing_campaign.csv", sep="\t")
```

Since the dataset is tab-separated, the `sep="\t"` parameter is used while reading the file.

---

## 3. Understanding the Dataset

Before cleaning the data, the structure of the dataset was explored using:

* `head()`
* `tail()`
* `shape`
* `info()`
* `describe()`

These functions helped in understanding:

* Number of rows and columns
* Data types
* Missing values
* Statistical summary of numerical columns

---

## 4. Handling Missing Values

The dataset was checked for missing values using:

```python
df.isnull().sum()
```

The **Income** column contained missing values.

Since Income is a numerical feature, the missing values were replaced using the **median**, which is less affected by extreme values.

```python
df["Income"] = df["Income"].fillna(df["Income"].median())
```

---

## 5. Checking Duplicate Records

Duplicate records were checked using:

```python
df.duplicated().sum()
```

If duplicate records were present, they were removed using:

```python
df.drop_duplicates(inplace=True)
```

---

## 6. Standardizing Text Values

Text-based columns such as **Education** and **Marital_Status** were reviewed to ensure consistency.

The following operations were performed:

* Removed extra spaces
* Converted text to a consistent format
* Reviewed categorical values for consistency

Example:

```
Graduation
 graduation
GRADUATION
```

becomes

```
Graduation
```

---

## 7. Renaming Column Headers

To improve readability and maintain consistency, all column names were converted to lowercase.

Example:

```
Year_Birth
```

became

```
year_birth
```

Similarly,

```
Dt_Customer
```

became

```
dt_customer
```

---

## 8. Converting Date Format

The `Dt_Customer` column was converted into the datetime format using Pandas.

```python
df["dt_customer"] = pd.to_datetime(df["dt_customer"])
```

This makes date-based analysis easier and ensures consistency across the dataset.

---

## 9. Checking and Fixing Data Types

The data types of all columns were verified using:

```python
df.dtypes
```

This ensures:

* Numeric columns remain numeric
* Date columns are stored as datetime
* Text columns remain as strings

---

## 10. Saving the Cleaned Dataset

After completing all preprocessing steps, the cleaned dataset was exported as a new CSV file.

```python
df.to_csv("cleaned_marketing_campaign.csv", index=False)
```

This file contains the cleaned version of the original dataset and is ready for further analysis.

---

# 📁 Project Structure

```
Task-1-Data-Cleaning-and-Preprocessing/
│
├── Dataset/
│   ├── marketing_campaign.csv
│   └── cleaned_marketing_campaign.csv
│
├── Notebook/
│   └── Untitled.ipynb
│
├── README.md
```

---

# 📊 Deliverables

This repository contains the following files:

* Original Kaggle Dataset
* Cleaned Dataset
* Jupyter Notebook containing the complete preprocessing workflow
* README file explaining the project

---

# 📚 Key Concepts Covered

* Data Cleaning
* Data Preprocessing
* Missing Value Treatment
* Duplicate Record Handling
* Text Standardization
* Date Conversion
* Data Type Validation
* Data Preparation using Pandas

---

# 📈 Outcome

After completing the preprocessing steps, the dataset became:

* More consistent
* Free from missing values in the Income column
* Checked for duplicate records
* Easier to understand due to standardized column names
* Ready for Exploratory Data Analysis (EDA), dashboard creation, and machine learning applications

---

# 🚀 Future Scope

The cleaned dataset can now be used for:

* Exploratory Data Analysis (EDA)
* Customer Segmentation
* Data Visualization
* Business Intelligence Dashboards
* Predictive Modeling
* Machine Learning Projects

---

# 🙏 Acknowledgements

* Kaggle for providing the Customer Personality Analysis dataset.
* Elevate Labs for providing the Data Analyst Internship task.
