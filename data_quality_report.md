# Data Quality Report

## Project
D2C Customer Churn Analysis

## Objective

The objective of this data quality audit is to evaluate the completeness, consistency, validity, and usability of the raw datasets before performing exploratory analysis and churn modeling.

---

## 1. Missing Value Analysis

Missing values were identified in the following columns:

### customers.csv

| Column | Missing Values | Interpretation |
|----------|----------|----------|
| loyalty_tier | Present | Customer is not enrolled in the loyalty program |
| skin_type | Present | Customer did not provide skin-type information |

### orders.csv

| Column | Missing Values | Interpretation |
|----------|----------|----------|
| rating | Present | Customer did not submit a product rating |

### Assessment

The missing values appear to be business-related rather than data-entry errors. Therefore, they were retained and handled appropriately during analysis.

---

## 2. Duplicate Record Analysis

Duplicate-like records were investigated in the orders dataset.

### Findings

- Total duplicate-like records identified: 12
- Exact duplicates: 12
- Non-exact duplicates: 0

### Action Taken

All 12 duplicate records were removed from the dataset prior to analysis to prevent double-counting of transactions.

### Assessment

The duplicate records were intentional data-quality issues included in the dataset and were successfully resolved.

---

## 3. Outlier Analysis

Outliers were identified using the Interquartile Range (IQR) method.

### Gross Amount

| Metric | Value |
|----------|----------|
| Q1 | ₹432.85 |
| Q3 | ₹907.48 |
| IQR | ₹474.63 |
| Upper Bound | ₹1619.42 |
| Outlier Percentage | 5.34% |

#### Interpretation

Orders above ₹1619.42 were classified as outliers.

The data dictionary indicates that high-value purchases are intentional and represent legitimate customer behavior. These observations were retained because they may represent premium customers with significant business value.

---

### Resolution Hours

| Metric | Value |
|----------|----------|
| Q1 | 14.4 |
| Q3 | 34.6 |
| IQR | 20.2 |
| Upper Bound | 64.9 |
| Outlier Percentage | 0.47% |

#### Interpretation

Tickets requiring more than 64.9 hours for resolution were identified as outliers.

These observations likely represent complex support cases or operational escalations and were retained for analysis.

---

## 4. Invalid Value Checks

The datasets were reviewed for invalid values.

### Checks Performed

- Quantity range validation
- Rating range validation
- Discount percentage validation
- Delivery days validation
- Sentiment score validation
- Binary variable validation

### Findings

No significant invalid values were detected.

All variables were found to be within the ranges specified in the data dictionary.

---

## 5. Join Validation

All datasets were joined using customer_id.

### Validation Performed

- Customer coverage checks
- Duplicate key checks
- Orphan record checks
- Join consistency verification

### Findings

- All primary customer records were successfully matched.
- Customers without support tickets were expected and do not represent data-quality issues.
- No significant join inconsistencies were identified.

---

## 6. Data Leakage Audit

The project follows a snapshot-based modeling framework.

### Leakage Risk

The orders dataset contains transactions occurring after the snapshot date (2025-09-30).

### Action Taken

All post-snapshot orders were excluded from analysis and feature generation.

Only information available on or before the snapshot date was used.

### Assessment

No data leakage was introduced during exploratory analysis.

---

## 7. Overall Assessment

The datasets were found to be suitable for exploratory analysis and churn modeling after minor cleaning procedures.

### Summary

- Missing values were expected and business-related.
- 12 duplicate order records were identified and removed.
- Outliers were investigated and retained as valid business observations.
- No major invalid values were detected.
- Dataset joins were successful.
- Data leakage controls were implemented correctly.

Overall, the data quality is considered good and appropriate for customer churn analysis.