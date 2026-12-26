# Customer Churn Analysis

## Objective
Find out why customers are leaving and which active customers to target first with retention offers.

## Dataset
[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Each row is one customer.

## Tools
MySQL and MySQL Workbench

## Data Quality
- Total rows: 7,043
- Blank values: 11, all in `TotalCharges`
- Duplicate customer IDs: 0

## Results
Overall churn rate: **26.5%** (1,869 of 7,043 customers)

| Group | Customers | Churn rate |
|---|---|---|
| Month-to-month contract | 3,875 | 42.7% |
| One-year contract | 1,473 | 11.3% |
| Two-year contract | 1,695 | 2.8% |
| Electronic check | 2,365 | 45.3% |
| Mailed check | 1,612 | 19.1% |
| Bank transfer (automatic) | 1,544 | 16.7% |
| Credit card (automatic) | 1,522 | 15.2% |
| Fiber optic | 3,096 | 41.9% |
| DSL | 2,421 | 19.0% |
|
