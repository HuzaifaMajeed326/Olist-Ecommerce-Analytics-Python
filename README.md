# Olist E-Commerce Sales, Logistics & Customer Satisfaction Analysis

An end-to-end data analytics portfolio project analyzing **100,000+ Brazilian e-commerce orders** from Olist using Python (`Pandas` and `Matplotlib`). This project spans the complete data lifecycle—from multi-table relational data cleaning and feature engineering to exploratory business analysis and executive visualizations.

---

## Business Problem & Objectives
E-commerce marketplaces rely on balancing top-line sales growth with reliable fulfillment and positive customer sentiment. Using nine relational tables from the Olist public dataset, this analysis answers five core business questions:
1. **Revenue & Product Mix:** Which product categories generate the highest gross merchandise value?
2. **Seasonality & Growth:** How did monthly revenue evolve across 2017–2018, and when did demand peak?
3. **Logistics & Customer Experience:** How severely do late deliveries impact customer review scores?
4. **Customer Geography & Payments:** Which states drive order volume and revenue, and how do customers prefer to pay?
5. **Shipping Economics:** Which top categories carry the highest freight-to-price burden?

---

## Key Findings & Insights

### 1. Revenue & Top Categories
* **Total Gross Merchandise Value (GMV):** **R$ 15.84M** (item price + freight) across **112,650** matched order items.
* **Category Leaders:** Revenue is led by **Health & Beauty** (`R$ 1.44M`), **Watches & Gifts** (`R$ 1.31M`), **Bed, Bath & Table** (`R$ 1.24M`), **Sports & Leisure** (`R$ 1.16M`), and **Computers & Accessories** (`R$ 1.06M`).
* **Seasonal Peak:** Monthly revenue peaked in **November 2017** at **R$ 1.18M**, driven by Black Friday demand, followed by strong sustained volume in Q1–Q2 2018.

### 2. Delivery Performance vs. Customer Satisfaction
* **Average Lead Time:** Orders took an average of **12.56 days** from purchase to doorstep delivery, with **7,827** total orders arriving past their estimated delivery date.
* **Review Score Impact:** On-time and early deliveries (`88,653` reviewed orders) earned an average rating of **4.29 / 5.0**, whereas late deliveries (`7,700` reviewed orders) dropped sharply to **2.57 / 5.0**—a **1.72-star penalty**.

![Average Review Score: On-Time vs. Late Deliveries](review_score_by_delivery.png)

### 3. Customer Geography, Payments & Freight Costs
* **Regional Concentration:** **São Paulo (SP)** dominates marketplace demand in both order volume and total revenue, followed by **Rio de Janeiro (RJ)** and **Minas Gerais (MG)**.

![Top Customer States by Revenue](top_states_revenue.png)

* **Payment Behavior:** **Credit cards** account for the vast majority of transaction volume and total payment value, supported by installment payment options, followed by **boleto** (bank slip) and **vouchers**.

![Total Payment Value by Payment Type](payments_by_type.png)

* **Shipping Burden:** Analyzing freight-to-price ratios across high-volume categories highlights where shipping costs represent a larger share of total checkout price, informing free-shipping threshold strategies.

![Freight Ratio by Category](freight_ratio_by_category.png)

---

## Strategic Recommendations
1. **Enforce Carrier SLAs on High-Risk Routes:** Reducing the ~8% late-delivery rate is the single highest-leverage action to protect brand ratings and repeat customer retention.
2. **Focus Q4 Promotional Spend on Core Winners:** Concentrate Black Friday inventory and ad budgets around top-performing categories (`health_beauty`, `watches_gifts`, `bed_bath_table`).
3. **Optimize Shipping Thresholds on High-Freight Categories:** Introduce minimum-order bundles for categories with high freight-to-price ratios to protect margins without hurting conversion.

---

## Data Pipeline & Methodology

### Phase 1: Data Cleaning & Feature Engineering (`01_data_cleaning.ipynb`)
* Audited all 9 relational tables (`orders`, `order_items`, `products`, `customers`, `payments`, `reviews`, `sellers`, `geolocation`, and `category_translation`).
* Removed **261,831 duplicate rows** from the `geolocation` table (`738,332` clean records retained).
* Cast all order lifecycle timestamps to `datetime64[ns]` and mapped Portuguese category names to English (imputing missing categories as `"unknown"`).
* Engineered analytical features: `delivery_days`, `delivery_delay_days`, and `order_year_month`.

### Phase 2: Exploratory Analysis & Visualization (`02_eda_and_insights.ipynb`)
* Performed relational joins across orders, items, products, reviews, customers, and payments.
* Computed KPIs, grouped aggregations, and exported publication-ready visualizations via `Matplotlib`.

---

## Repository Contents
* `01_data_cleaning.ipynb` — Multi-table inspection, deduplication, datetime parsing, category translation, and feature engineering.
* `02_eda_and_insights.ipynb` — Relational joins, revenue/category deep dives, delivery latency impact, state & payment analysis, and chart generation.
* `review_score_by_delivery.png` — Comparison of average customer ratings for on-time vs. late deliveries.
* `top_states_revenue.png` & `top_states_orders.png` — Geographic breakdown of revenue and order volume by state.
* `payments_by_type.png` & `payment_methods.png` — Breakdown of customer payment methods and transaction values.
* `freight_ratio_by_category.png` — Shipping cost share across top product categories.

---

## Dataset & Tools
* **Dataset:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) *(raw CSV files excluded from repository due to file size limits)*.
* **Tools:** Python 3, Pandas, Matplotlib, Jupyter Notebook.
