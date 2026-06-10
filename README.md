📊 Sales & Revenue Analysis Dashboard

📌 Project Overview

The Sales & Revenue Analysis Dashboard is a data analysis project developed using Python, Pandas, and Plotly in Jupyter Notebook. The dashboard helps analyze sales performance, monitor revenue trends, identify top-selling products, and generate useful business insights from sales data.

This project demonstrates data visualization, KPI tracking, and business analytics skills.

---

🎯 Objectives

- Analyze sales and profit data
- Track important business KPIs
- Visualize monthly sales trends
- Identify top-performing products
- Compare sales performance across regions
- Generate business insights from data

---

🛠️ Technologies Used

- Python
- Pandas
- Plotly
- Jupyter Notebook
- Excel Dataset

---

📂 Dataset Information

The dataset contains the following columns:

| Column | Description |
|----------|------------|
| Date | Transaction Date |
| Product | Product Name |
| Category | Product Category |
| Region | Sales Region |
| Sales | Sales Amount |
| Profit | Profit Earned |

---

🚀 Project Steps

Step 1: Import Required Libraries

```python
import pandas as pd
import plotly.express as px
```

Step 2: Load the Dataset

```python
df = pd.read_excel(
    "Sales_Revenue_Analysis_Project.xlsx",
    sheet_name="SalesData"
)
```
Step 3: Explore the Dataset

```python
df.head()
df.info()
```

Step 4: Calculate KPIs

```python
total_sales = df["Sales"].sum()
total_profit = df["Profit"].sum()
total_orders = len(df)
avg_order_value = total_sales / total_orders
```

Step 5: Visualize Monthly Sales Trend

```python
monthly_sales = (
    df.groupby(df["Date"].dt.to_period("M"))["Sales"]
    .sum()
    .reset_index()
)
```

Step 6: Analyze Sales by Category

```python
category_sales = (
    df.groupby("Category")["Sales"]
    .sum()
    .reset_index()
)
```

Step 7: Identify Top Products

```python
top_products = (
    df.groupby("Product")["Sales"]
    .sum()
    .sort_values(ascending=False)
)
```

Step 8: Analyze Sales by Region

```python
region_sales = (
    df.groupby("Region")["Sales"]
    .sum()
    .reset_index()
)
```

Step 9: Generate Business Insights

- Highest Revenue Region
- Best Selling Product
- Total Revenue Generated
- Total Profit Earned

---

📈 Dashboard Features

✅ Total Sales KPI

✅ Total Profit KPI

✅ Total Orders KPI

✅ Average Order Value KPI

✅ Monthly Sales Trend Analysis

✅ Sales by Category Visualization

✅ Top Products Analysis

✅ Regional Sales Analysis

✅ Business Insights Generation

---

Key Insights

- Identify the region generating the highest revenue.
- Find the best-performing products.
- Understand monthly sales growth trends.
- Compare sales across different categories.
- Track overall business performance using KPIs.

---

Learning Outcomes

Through this project, I learned:

- Data Cleaning and Preprocessing
- Data Analysis using Pandas
- Data Visualization using Plotly
- KPI Tracking
- Business Insight Generation
- Dashboard Development in Python
