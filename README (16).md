# E-Commerce Sales — Exploratory Data Analysis

## Project Overview
An exploratory data analysis project on e-commerce order data using Python's data stack (Pandas, Matplotlib, Seaborn). The notebook walks through inspecting, cleaning, and feature-engineering a raw sales export, then groups and visualizes revenue by product category and examines the relationship between order quantity and unit price.

## Business Questions
- Which product categories generate the most total revenue?
- How is order quantity related to unit price across products and categories?
- Are there any data quality issues (missing values, zero-quantity orders) that could distort revenue figures if left unaddressed?

## Dataset
`ecommerce_sales.csv` — 145 order records with the following columns:
- **Order_ID** — unique identifier per order
- **Product_Name** — the item sold
- **Category** — product category (Electronics, Clothing, Sports, Home & Kitchen)
- **Quantity** — units ordered
- **Unit_Price** — price per unit (EGP)
- **Order_Date** — date of the order

A **Total_Price** column (Quantity × Unit_Price) was engineered during the analysis.

## Tools & Libraries
- Python
- Pandas — data loading, cleaning, and aggregation
- Matplotlib & Seaborn — visualization
- Jupyter / Google Colab

## Data Cleaning
The dataset had no missing values at load time in the columns that mattered most, but a defensive cleaning pass was still applied before analysis:
- Dropped any rows with a missing `Unit_Price`, since revenue can't be calculated without it
- Filled missing `Quantity` values with 1, treating an unspecified quantity as a single-unit order
- Re-checked `.info()` after cleaning to confirm the dataset was ready for aggregation

## Exploratory Data Analysis

### Sales Trends
Not covered in this version of the analysis — `Order_Date` exists in the dataset but wasn't grouped or plotted over time. A logical next step would be a monthly or weekly revenue trend line to see whether sales are growing, seasonal, or flat.

### Product Performance
A scatter plot of **Quantity vs. Unit_Price**, colored by category, was used to look for a relationship between how much of a product gets ordered and how expensive it is — useful for spotting whether high-priced items are consistently ordered in smaller quantities.

### Customer Analysis
Not covered — the dataset doesn't include a customer identifier or name field, so no per-customer breakdown (repeat orders, customer value, etc.) was possible with the data as provided.

### Category Performance
Grouped and summed `Total_Price` by `Category`, sorted from highest to lowest, then visualized as a bar chart to show which categories drive the most revenue.

## Key Insights
- **Electronics dominates revenue** — about 3.54M EGP, roughly **76% of total revenue** across all categories, far ahead of every other category combined.
- **Sports (553K), Home & Kitchen (335K), and Clothing (217K)** trail well behind, together making up only about a quarter of total revenue.
- **A zero-quantity order was found in the raw data** (a T-shirt order with Quantity = 0, resulting in 0 revenue) — a data quality flag worth investigating, since orders like this could indicate a logging error upstream rather than a real transaction.
- The heavy revenue concentration in Electronics suggests unit price, not order volume, is likely the main revenue driver for that category — consistent with electronics typically carrying a much higher price point than clothing or home goods.

## Business Recommendations
- **Double down on Electronics inventory and marketing**, since it's responsible for the large majority of revenue — even a small improvement in Electronics conversion would likely outweigh gains from any other category.
- **Investigate zero-quantity and other anomalous order records** before using this data for financial reporting, since even a few bad rows can distort category-level totals.
- **Add customer and time-based fields to future data exports** — the current dataset can't answer "who's buying" or "when are sales trending up or down," both of which are common business questions this analysis couldn't address.
- **Review pricing strategy for lower-revenue categories** (Clothing, Home & Kitchen) to understand whether the gap versus Electronics is driven by lower prices, lower demand, or both.

## Project Structure
```
ecommerce-sales-eda/
│
├── ecommerce_sales.csv       # Source dataset
├── ecommerce_sales_eda.ipynb  # Full analysis notebook
└── README.md
```

---

Data Analyst | Transforming raw data into clear, actionable insights using Power BI, SQL, Excel, and Python.

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/mahmoud-lebda728)
