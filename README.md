# Customer Churn Data Quality & Exploratory Analysis (Task 02)

## Data Quality Summary

### 1. Objective & Deliverable Overview
Audit and clean the Task 02 customer churn dataset (`customer_churn_sample (6).csv`) to produce a reproducible cleaning workflow, an analysis-ready dataset (`customer_churn_cleaned.csv`), and documented quality decisions.

### 2. Dataset Structure & Schema
- **Initial Shape**: 15 rows × 11 columns (`CustomerID`, `Gender`, `Age`, `TenureMonths`, `SubscriptionType`, `MonthlyCharges`, `TotalCharges`, `ContractType`, `SupportTickets`, `PaymentMethod`, `Churn`).
- **Field Types**: Numeric fields (`Age`, `TenureMonths`, `SupportTickets` as integers; `MonthlyCharges`, `TotalCharges` as floats) and categorical/identifier fields (`CustomerID`, `Gender`, `SubscriptionType`, `ContractType`, `PaymentMethod`, `Churn`).

### 3. Data Quality Audit & Cleaning Decisions
- **Missing Values**: `0` missing values detected across all 11 columns; included median imputation for numeric fields and mode/"Unknown" imputation for categorical fields as a defensive safeguard.
- **Duplicates**: `0` exact duplicate rows found (`CustomerID` values `CUST-1001` through `CUST-1015` are unique).
- **Formatting & Type Standardization**: Trimmed whitespace, normalized blank/null string tokens to `NaN`, and enforced numeric casting on numeric columns.
- **Outliers & Validation Checks**: `0` IQR outliers flagged across `Age`, `TenureMonths`, `MonthlyCharges`, and `TotalCharges`, with `0` remaining missing values post-cleaning.

### 4. Summary Statistics & Initial Distributions
| Metric / Feature | Mean | Std Dev | Min | Median (50%) | Max |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Age** | 39.07 | 11.39 | 23.00 | 38.00 | 60.00 |
| **TenureMonths** | 18.80 | 14.33 | 2.00 | 15.00 | 48.00 |
| **MonthlyCharges** | 84.66 | 42.74 | 49.99 | 79.99 | 149.99 |
| **TotalCharges** | 2088.48 | 2407.37 | 99.98 | 1099.78 | 7199.52 |
| **SupportTickets** | 2.53 | 1.92 | 0.00 | 2.00 | 6.00 |

- **Gender**: Female (8), Male (7).
- **SubscriptionType**: Basic (7), Pro (4), Enterprise (4).

### 5. Repository Files
- `Untitled2.ipynb` — Google Colab notebook with data profiling, cleaning steps, validation checks, and exploratory summaries.
- `customer_churn_cleaned.csv` — Cleaned, analysis-ready dataset exported from the notebook.
- `customer_churn_sample (6).csv` — Original input dataset for Task 02.
-
