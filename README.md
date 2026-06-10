# D2C Customer Churn Analysis Capstone – Part 1
## Data Audit, Exploratory Data Analysis (EDA) & Business Understanding

---

# Project Overview

This project analyzes customer churn for a Direct-to-Consumer (D2C) e-commerce company. The objective is to understand customer behavior, audit raw data quality, identify churn-risk factors, and provide business recommendations before building predictive machine learning models.

The analysis follows a snapshot-based framework and uses customer, transaction, support, engagement, and campaign data available up to the snapshot date.

---

# Business Problem

Customer churn negatively impacts revenue growth and increases customer acquisition costs. The company wants to understand:

- Which customer behaviors are associated with churn?
- What data-quality issues exist in the raw datasets?
- Which customer segments are most at risk of churning?
- What retention opportunities should be investigated before launching campaigns?

---

# Churn Definition

**Snapshot Date:** `2025-09-30`

A customer is considered **churned** if they made **no purchase** during the 60-day period after the snapshot date:

```text
2025-10-01 to 2025-11-29
```

Target Variable:

```text
churn_next_60d

1 = Churned
0 = Retained
```

---

# Important Leakage Rule

This project follows a snapshot-based modeling approach.

Only information available on or before:

```text
2025-09-30
```

can be used for analysis and feature generation.

The `orders.csv` dataset contains transactions after the snapshot date. These records were used only to generate churn labels and were excluded from feature engineering and exploratory analysis.

Failure to remove post-snapshot orders would introduce target leakage and produce unrealistic results.

---

# Dataset Overview

| Dataset | Description |
|----------|----------|
| customers.csv | Customer profile and acquisition information |
| orders.csv | Order transaction history |
| support_tickets.csv | Customer support interactions |
| web_events_snapshot.csv | Website and mobile-app engagement metrics |
| churn_labels.csv | Churn target labels and train/validation/test splits |
| intervention_history.csv | Customer retention campaign history |
| rfm_modeling_snapshot.csv | Feature-engineered modeling dataset |

---

# Project Structure

```text
.
├── README.md
├── eda_audit.ipynb
├── data_quality_report.md
├── business_memo.md
└── requirements.txt
```

---

# Data Quality Audit

A comprehensive data-quality assessment was conducted before performing exploratory analysis.

## Audit Areas Covered

- Missing value analysis
- Duplicate and duplicate-like record detection
- Outlier identification
- Invalid value checks
- Join validation
- Date consistency checks
- Data leakage prevention

## Key Findings

### Missing Values

| Dataset | Column | Observation |
|----------|----------|----------|
| customers.csv | loyalty_tier | Missing values indicate customers not enrolled in the loyalty program |
| customers.csv | skin_type | Missing values indicate information not provided by customers |
| orders.csv | rating | Missing values indicate no product rating submitted |

### Duplicate Records

- 12 duplicate-like order records were identified.
- Duplicate records were removed before analysis.
- Removal prevented transaction double-counting.

### Outliers

- Approximately 5.34% of orders were identified as high-value spending outliers.
- Approximately 0.47% of support tickets showed unusually long resolution times.
- Outliers were retained because they represent valid business behavior.

### Join Validation

- All datasets were successfully linked using `customer_id`.
- No significant orphan records were identified.
- Customers without support tickets were expected and not treated as data issues.

### Leakage Prevention

- Post-snapshot orders were identified and excluded from analysis.
- Only information available before the snapshot date was used.

---

# Exploratory Data Analysis

EDA was conducted across multiple business dimensions.

## Customer Profile Analysis

- City tier distribution
- Age-group distribution
- Acquisition-channel analysis
- Loyalty-tier participation
- Preferred-category analysis

## Order Behavior Analysis

- Order frequency
- Spending patterns
- Average order value
- Discount usage
- Delivery performance
- Product ratings

## Return & Refund Analysis

- Return-rate distribution
- Relationship between returns and churn

## Support Ticket Analysis

- Ticket volume
- Issue-type distribution
- Resolution time
- Customer sentiment
- Reopened-ticket analysis

## Website & App Engagement Analysis

- Sessions
- Product views
- Cart additions
- Wishlist additions
- Abandoned carts
- Email opens
- Campaign clicks
- Last visit recency

## Campaign Analysis

- Campaign type distribution
- Campaign cost analysis
- Manual priority bucket analysis

---

# Visualizations Included

The notebook contains multiple visualizations, including:

1. Churn distribution
2. City-tier distribution
3. Age-group distribution
4. Acquisition-channel distribution
5. Order frequency distribution
6. Total-spend distribution
7. Return rate vs churn
8. Sessions vs churn
9. Last visit recency vs churn
10. Support sentiment vs churn
11. Resolution time vs churn
12. Campaign effectiveness analysis

---

# Churn-Risk Hypotheses

The following hypotheses were tested during the analysis.

## Hypothesis 1
**Low website/app engagement increases churn risk.**

Evidence:
- Lower session counts among churned customers.

## Hypothesis 2
**Long periods of inactivity increase churn risk.**

Evidence:
- Churned customers had significantly higher values for `last_visit_days_ago`.

## Hypothesis 3
**High product-return behavior is associated with churn.**

Evidence:
- Customers with higher return rates exhibited greater churn risk.

## Hypothesis 4
**Low wishlist activity indicates reduced purchase intent.**

Evidence:
- Retained customers demonstrated stronger wishlist engagement.

## Hypothesis 5
**Low purchase frequency increases churn risk.**

Evidence:
- Customers with fewer historical orders churned more frequently.

---

# Key Business Findings

The analysis identified several meaningful patterns:

- Customer inactivity is one of the strongest indicators of future churn.
- Reduced website engagement is associated with higher churn risk.
- Higher product-return rates correlate with customer attrition.
- Wishlist activity appears to be a useful indicator of future purchase intent.
- Frequent purchasers demonstrate stronger customer loyalty.

---

# Business Recommendations

Based on the analysis, the following actions are recommended:

### Re-engage Inactive Customers

Develop automated campaigns targeting customers with declining engagement and long periods since their last visit.

### Encourage Repeat Purchases

Use loyalty incentives, replenishment reminders, and personalized recommendations to increase purchase frequency.

### Investigate Product Return Drivers

Review categories with elevated return rates and collect additional customer feedback.

### Improve Engagement-Based Marketing

Use behavioral signals such as sessions, wishlist activity, and browsing behavior to personalize retention efforts.

### Optimize Campaign Targeting

Evaluate campaign effectiveness and improve customer segmentation to increase retention ROI.

---

# Files Included

| File | Description |
|----------|----------|
| eda_audit.ipynb | Complete data audit and exploratory analysis notebook |
| data_quality_report.md | Summary of data-quality findings |
| business_memo.md | Business-facing recommendations and findings |
| requirements.txt | Python dependencies |
| README.md | Project documentation |

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

---

# Installation

Clone the repository:

```bash
git clone https://github.com/Mansi-3s/Part_01-D2C-Customer-Churn.git
cd d2c-customer-churn-analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook eda_audit.ipynb
```

or open the notebook in Google Colab.

---

# Repository Outputs

The project produces:

- Data quality assessment
- Customer behavior analysis
- Churn-risk investigation
- EDA visualizations
- Business recommendations
- Churn hypotheses supported by evidence

---


D2C Customer Churn Analysis Capstone Project – Part 1
