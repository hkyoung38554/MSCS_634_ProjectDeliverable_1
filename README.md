# MSCS 634 – Advanced Big Data and Data Mining
## Project Deliverable 1
### Data Collection, Cleaning, and Exploration 

**Group Members:**  
Pabitra Bhandari  
Haeri Kyoung  
Vamsi Krishna Gajulapalli  
Prakash Tamang  

---

## Project Overview

This deliverable focuses on preparing the selected dataset for analysis through structured data cleaning and exploratory data analysis (EDA). The objective of this phase is to ensure the dataset is accurate, consistent, and suitable for advanced data mining techniques in later deliverables.

---

## Dataset Description

The dataset used in this project is **Online Retail II**, a transactional dataset from a UK-based online retail company.

The dataset includes:
- Over 500 records (exceeds project requirement)
- Multiple attributes such as:
  - Invoice
  - StockCode
  - Description
  - Quantity
  - InvoiceDate
  - UnitPrice
  - Customer ID
  - Country

This dataset was selected because:
- It satisfies the size requirement (500+ records and 8+ attributes).
- It contains both numerical and categorical variables.
- It supports regression, classification, clustering, and association rule mining.
- It allows meaningful insights into customer purchasing behavior.

---

## Data Loading and Initial Inspection

The dataset was loaded into Jupyter Notebook using Pandas. Initial inspection included:

- Checking dataset shape (rows and columns)
- Reviewing data types
- Generating summary statistics
- Identifying missing values
- Detecting duplicate records

This helped establish a clear understanding of the dataset structure and quality.

---

## Data Cleaning Process

### 1. Handling Missing Values

- Used `isnull()` to identify missing data.
- Observed missing values in Customer ID and Description.
- Removed rows missing critical identifiers (Customer ID).
- Applied appropriate handling for other non-critical missing fields.

This ensured that incomplete records would not affect further analysis.

---

### 2. Removing Duplicates

- Used `duplicated()` to identify duplicate transactions.
- Removed duplicate rows to prevent inflated transaction counts.

This improved data accuracy and reliability.

---

### 3. Correcting Inconsistent Data

The following corrections were applied:

- Trimmed whitespace in text fields.
- Standardized text formatting.
- Removed canceled invoices (those starting with 'C').
- Removed negative quantities where appropriate (returns).
- Converted InvoiceDate to datetime format.

These steps improved consistency and integrity.

---

### 4. Identifying and Addressing Noisy Data

Outliers were identified using:
- Boxplots for Quantity and UnitPrice
- Interquartile Range (IQR) method

Actions taken:
- Removed unrealistic negative or zero UnitPrice values.
- Investigated extreme Quantity values.
- Retained valid high-volume transactions while removing clear errors.

This reduced noise and stabilized the dataset for modeling.

---

## Exploratory Data Analysis (EDA)

EDA techniques applied included:

- Distribution plots for Quantity and UnitPrice
- Sales trends over time
- Country-wise transaction counts
- Frequently purchased products

---

## Key Insights

- Most transactions involve small quantities, with some bulk purchases.
- Sales activity varies over time.
- Certain countries generate higher transaction volumes.
- Returns and cancellations are present and must be handled carefully.

These insights will guide feature engineering and modeling in Deliverable 2.

---

## Next Steps

Deliverable 2
