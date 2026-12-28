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
| No internet service | 1,526 | 7.4% |
| Tenure 0-12 months | 2,186 | 47.4% |
| Tenure 13-24 months | 1,024 | 28.7% |
| Tenure 25-48 months | 1,594 | 20.4% |
| Tenure 49+ months | 2,239 | 9.5% |

## Key Findings
1. Month-to-month customers churn at 42.7%, compared with 2.8% on two-year contracts.
2. Customers in their first 12 months churn at 47.4%.
3. Electronic check (45.3%) and fiber optic (41.9%) customers churn far more than average.

## Target List
Active customers who are month-to-month, use fiber optic and have been with the company for 12 months or less.

- Customers to target: 273.
- Churn rate of the whole segment (stayed and left): 70.2%.

## Revenue Impact
- Monthly charges lost to churn: 139,130.85 (30.5% of 456,116.60)
- Monthly charges of the target list: 22,004.85

## Recommendations
1. Offer the target customers a discount for moving to a one-year contract.
2. Improve support in the first year, and check fiber optic price and service quality.

## Assumptions
- `MonthlyCharges` is used as monthly revenue.
- These patterns show association, not proof of what causes churn.

## Author
Roshni Balasaheb Jadhav, B.Tech (AI)
[github.com/roshnijadhav675-star](https://github.com/roshnijadhav675-star)
