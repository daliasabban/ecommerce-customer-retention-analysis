# Ecommerce Customer Retention Analysis

## Project Overview
This project analyzes transactional ecommerce data to understand customer retention and repeat purchase behavior.  
The goal is to identify when customers return after their first purchase and highlight actionable opportunities to improve retention.

---

## Business Questions
- How many customers place more than one order?
- How long does it typically take for a customer to make a second purchase?
- When does the largest drop-off in retention occur?
- How do one-time and repeat customers differ in revenue contribution?

---

## Dataset

This analysis uses the publicly available **Online Retail dataset** from the *UCI Machine Learning Repository*.  
The dataset contains transaction records for a UK-based online retailer from 12/01/2010 to 12/09/2011.  [oai_citation:2‡UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online%2Bretail?utm_source=chatgpt.com)

The dataset was obtained here:  
https://archive.ics.uci.edu/dataset/352/online+retail

If you wish to run the notebook locally, please download the dataset from UCI and place it in the `data/` folder.

---

## Methodology
1. Cleaned transactional data and removed cancelled orders
2. Aggregated line-item data to order-level records
3. Identified first purchase date per customer
4. Calculated time to second purchase
5. Built cohort-based retention tables
6. Compared one-time vs repeat customers

---

## Key Findings
- A large proportion of customers place only one order
- Among repeat customers, 50% return within 56 days of their first purchase
- Retention declines sharply after the first purchase month across cohorts
- Repeat customers generate significantly higher average revenue than one-time customers

---

## Recommendations
- Focus retention efforts within the first 30–60 days after acquisition
- Prioritize strategies that encourage a second purchase
- Segment customers based on early behavior to tailor engagement strategies

---

## Tools Used
- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## How to View the Analysis
Open `01_retention_analysis.ipynb` to see the full analysis, visualizations, and insights.