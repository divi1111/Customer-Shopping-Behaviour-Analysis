# Customer Shopping Behaviour Analysis

An end-to-end data analytics project exploring customer purchasing patterns using **Python, PostgreSQL, and Power BI**. The project combines exploratory data analysis, SQL-based business queries, and an interactive dashboard to examine customer behaviour and sales-related trends.

**Author:** Divyanshi Sharma  
**GitHub:** [@divi1111](https://github.com/divi1111)

---

## Project Overview

This project analyses a customer shopping dataset containing **3,900 records and 18 original columns**. It explores how customers shop across product categories, how much they spend, and how factors such as age, subscription status, discounts, shipping type, and purchase frequency relate to purchasing behaviour.

The analysis follows three main stages:

1. Explore and prepare the dataset using Python.
2. Query the prepared data in PostgreSQL to answer business questions.
3. Present and explore the analysis in Power BI.

## Objectives

- Understand customer purchasing behaviour and spending patterns.
- Compare purchase amounts and revenue across customer groups.
- Explore product categories, ratings, and discount usage.
- Examine subscription status and previous purchase behaviour.
- Analyse shipping preferences and purchase frequency.
- Communicate the analysis through a Power BI dashboard.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data preparation and exploratory analysis |
| Pandas, NumPy | Data manipulation and analysis |
| Matplotlib, Seaborn | Data visualisation |
| PostgreSQL | SQL-based business analysis |
| Power BI | Interactive data visualisation and dashboard |
| Jupyter Notebook | Python development environment |

## Dataset

The dataset contains customer and transaction-related attributes, including:

- **Customer details:** Customer ID, age, gender, and location
- **Purchase details:** Item purchased, category, purchase amount, size, colour, and season
- **Customer feedback:** Review rating
- **Shopping behaviour:** Subscription status, previous purchases, and purchase frequency
- **Order preferences:** Shipping type, discount usage, and payment method

The notebook's initial data inspection shows 3,900 records. The original review-rating column contains 3,863 non-null values.

## Project Workflow

### 1. Data Understanding and Preparation — Python

- Loaded the CSV dataset using Pandas.
- Inspected the dataset structure, column types, summary statistics, and missing values.
- Standardised column names for easier analysis.
- Created age groups using quantile-based categorisation with `pd.qcut()`.
- Created a numerical purchase-frequency field from the frequency categories.
- Checked for duplicated information between discount and promo-code fields and removed the redundant promo-code column in the prepared DataFrame.

### 2. Exploratory Data Analysis — Python

Explored customer and purchase-related attributes using Pandas and NumPy, with Matplotlib and Seaborn for visualisation.

Areas of exploration included:
- Customer demographics and age groups
- Product and category distribution
- Purchase amounts
- Review ratings
- Subscription status
- Discounts and shipping preferences
- Customer purchase frequency and previous purchases

### 3. Business Analysis — PostgreSQL

Used SQL queries to investigate business questions, including:

1. What is the total purchase revenue by gender?
2. Which customers used a discount while spending at least the average purchase amount?
3. Which products have the highest average review ratings?
4. How do average purchase amounts compare between Standard and Express shipping?
5. How do average spending and total revenue compare between subscribers and non-subscribers?
6. Which products have the highest percentage of discounted purchases?
7. How many customers fall into New, Returning, and Loyal segments based on previous purchases?
8. What are the top three most purchased products within each category?
9. How many repeat buyers are subscribed versus not subscribed?
10. How much revenue does each age group contribute?

SQL concepts used include **aggregate functions, GROUP BY, CASE statements, subqueries, Common Table Expressions (CTEs), and window functions**.

### 4. Power BI Dashboard

The `dashboard.pbix` file contains the Power BI dashboard created for exploring the customer shopping data. Open it in Power BI Desktop to view the report and interact with its available visuals and filters.

## Repository Structure

```
Customer-Shopping-Behaviour-Analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_shopping_behavior.csv
├── sales_analysis_sql_queries.sql
├── dashboard.pbix
└── README.md
```

## How to Run the Project

### Python Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/divi1111/Customer-Shopping-Behaviour-Analysis.git
   cd Customer-Shopping-Behaviour-Analysis
   ```

2. Install the required Python packages:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter sqlalchemy psycopg2-binary
   ```

3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Customer_Shopping_Behavior_Analysis.ipynb` and run the cells. Keep the CSV file in the project folder or update the path in the notebook if it is stored elsewhere.

### PostgreSQL Queries

1. Create a PostgreSQL database.
2. Load the dataset into a table named `customer`, using the column names expected by the SQL file.
3. Open `sales_analysis_sql_queries.sql` in pgAdmin or another PostgreSQL-compatible SQL editor.
4. Run the queries to explore the business questions.

*Note: The SQL file uses PostgreSQL-compatible syntax. If you use another database system, some query syntax may need to be changed.*

### Power BI Dashboard

1. Open `dashboard.pbix` in Power BI Desktop.
2. If Power BI asks for the source file location, select `customer_shopping_behavior.csv`.
3. Refresh the data if required.

## Key Learning Areas

Through this project, I practised:

- Preparing and exploring a structured dataset with Python.
- Inspecting data quality and handling redundant fields.
- Creating derived features for analysis.
- Writing SQL queries to answer business questions.
- Using CTEs and window functions for grouped and ranked analysis.
- Building a dashboard to communicate data visually.

## Project Files

- [Python Analysis Notebook](Customer_Shopping_Behavior_Analysis.ipynb)
- [SQL Queries](sales_analysis_sql_queries.sql)
- [Dataset](customer_shopping_behavior.csv)
- [Power BI Dashboard](dashboard.pbix)

---

If you have feedback or suggestions, feel free to connect.

**Divyanshi Sharma**  
[GitHub Profile](https://github.com/divi1111)
