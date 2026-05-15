# Ecommerce Sales Analysis using Python and Pandas

## Project Overview

This project focuses on analyzing ecommerce sales data using Python, Pandas, and data visualization techniques.

The objective of this project is to extract meaningful business insights related to:
- customer behavior
- product performance
- revenue trends
- payment methods
- shipment performance
- customer segmentation

The project uses a merged ecommerce dataset created from multiple related tables, allowing advanced business analysis and visualization.

---

## Project Objectives

- Perform exploratory data analysis (EDA)
- Analyze revenue trends and category performance
- Identify top-performing products and brands
- Understand customer purchasing behavior
- Analyze payment and shipment patterns
- Perform customer segmentation
- Generate business-driven insights from sales data

---

## Tools and Libraries Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook


---

## Dataset Information

The project uses multiple ecommerce-related datasets:

| Dataset | Description |
|---|---|
| customers.csv | Customer details and contact information |
| orders.csv | Order-level transaction details |
| order_items.csv | Product-level order information |
| products.csv | Product details including category and pricing |
| categories.csv | Product category information |
| payments.csv | Payment method and payment status details |
| shipments.csv | Shipment and delivery information |

These datasets were merged to create a unified sales dataframe for advanced business analysis.

---

## Project Structure

```text
ecommerce_sales_analysis_python/
│
├── data/
│   ├── customers.csv
│   ├── orders.csv
│   ├── order_items.csv
│   ├── products.csv
│   ├── payments.csv
│   ├── shipments.csv
│   └── categories.csv
│
├── charts/
│   ├── revenue_by_category.png
│   ├── revenue_by_brand.png
│   ├── monthly_revenue_trend.png
│   ├── customer_segmentation.png
│   └── ...
│
├── notebooks/
│   └── eda.ipynb
│
├── README.md
└── requirements.txt
```

---

## Key Analyses Performed

### Exploratory Data Analysis (EDA)

- Customer distribution analysis
- Revenue analysis
- Product analysis
- Payment method analysis
- Shipment status analysis
- Monthly revenue trend analysis

### Advanced Business Analysis

- Revenue by category analysis
- Revenue by brand analysis
- Top customers by revenue
- Top products by revenue
- Customer segmentation analysis
- Payment vs shipment efficiency analysis
- Revenue contribution analysis
- Discount vs revenue analysis

---

## Key Business Insights

- Electronics products generated the highest revenue contribution.
- Revenue was highly concentrated among premium products and brands.
- A small group of customers contributed significantly higher revenue compared to others.
- Monthly revenue trends showed fluctuations across different months.
- Delivered orders generated the majority of total revenue.
- Most customers belonged to the low-value customer segment.
- Discounts did not always result in higher revenue generation.


---

## Sample Visualizations

### Revenue by Category

![Revenue by Category](charts/revenue_by_category.png)

---

### Monthly Revenue Trend

![Monthly Revenue Trend](charts/monthly_revenue_trend.png)

---

### Top Brands by Revenue

![Top Brands by Revenue](charts/revenue_by_brand.png)

---

### Customer Segmentation

![Customer Segmentation](charts/customer_segmentation.png)

---

### Revenue Contribution Analysis

![Revenue Contribution](charts/revenue_contribution.png)


---

## How to Run the Project

## How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/ecommerce_sales_analysis_python.git
```

2. Navigate to the project folder

```bash
cd ecommerce_sales_analysis_python
```

3. Install required libraries

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook

```bash
jupyter notebook
```

5. Run the notebook inside the `notebooks/` folder.