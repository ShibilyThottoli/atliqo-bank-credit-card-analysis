# AtliQo Bank — Customer & Transaction Data Analysis

Exploratory data analysis and data cleaning project using a bank's customer, credit profile, and transaction data — originally framed around identifying a target market for a new credit card launch.

## Data

| File | Rows | Description |
|---|---|---|
| `data/customers.csv` | 1,000 | Customer demographics: name, gender, age, location, occupation, annual income, marital status |
| `data/credit_profiles.csv` | 1,004 | Credit score, credit utilisation, outstanding debt, credit inquiries, credit limit (contains duplicate `cust_id` rows to be cleaned) |
| `data/transactions.csv` | 500,000 | Transaction-level records: amount, date, platform, product category, payment type |
| `data/avg_transactions_after_campaign.csv` | 62 | Daily average transaction value for control vs. test groups following a marketing campaign (A/B test) |

## Notebooks

- **`notebooks/customer_transaction_eda.ipynb`** — My own data cleaning and exploratory analysis covering all three core datasets: occupation-aware imputation for missing income/age, duplicate and inconsistency handling in credit profiles, outlier treatment for transaction amounts, and segment-level visualizations (age group vs. payment type, product category, platform).
- **`notebooks/phase_1_atliqo_bank_reference.ipynb`** — A guided reference notebook covering the same dataset and business problem, used as a learning reference while building the analysis above.

## Status

This repo currently holds the raw datasets and working notebooks as-is. Further analysis (e.g. evaluating the marketing campaign's effectiveness using `avg_transactions_after_campaign.csv`) is planned but not yet included.

## Tools

Python, pandas, NumPy, seaborn, matplotlib.
