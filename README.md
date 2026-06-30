# Real-World Data Project: Retail Sales & Profitability Analysis

An end-to-end retail data project analyzing sales and profitability patterns in the Superstore dataset — covering data cleaning, exploratory analysis, root-cause investigation, and predictive modeling.

## Overview

This project analyzes the [Sample Superstore dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (9,994 retail orders) to understand what drives profitability, identify which products and discount levels are costing the business money, and build a predictive model for order profit.

## What's Covered

- **Data cleaning**: missing value and duplicate checks, date parsing, and outlier review (with reasoning for keeping extreme profit/loss values rather than removing them)
- **Exploratory analysis**: sales and profit broken down by category, sub-category, region, and customer segment
- **Root-cause investigation**: identifying that nearly 1 in 5 orders are unprofitable, and tracing this directly to a discount-profit relationship with a clear threshold effect
- **Predictive modeling**: comparing Linear Regression against Random Forest to predict order-level profit, with feature importance analysis
- **Business recommendations** grounded directly in the findings

## Key Findings

- Almost 19% of all orders lose money — a substantial, addressable share of the business
- Discounts above ~20% push average order profit negative; losses deepen sharply beyond 40%
- Tables and Bookcases are net unprofitable sub-categories overall, not just underperforming
- Random Forest meaningfully outperforms Linear Regression for profit prediction, since the discount-profit relationship is a non-linear threshold effect rather than a straight-line decline
- The Central region underperforms West and East in total profit contribution

## Tech Stack

- Python
- Pandas, NumPy (data handling)
- scikit-learn (modeling and evaluation)
- Matplotlib & Seaborn (visualization)
- Jupyter Notebook

## Files

- `superstore_retail_analysis.ipynb` — full notebook with cleaning, EDA, modeling, and business conclusions
- `Sample_-_Superstore.csv` — dataset used for this analysis (note: requires `latin1` encoding to load)

## Dataset Source

[Sample Superstore — Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
