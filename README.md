# 📊 Superstore Sales & Profitability Analysis

> **A business-focused Exploratory Data Analysis (EDA) project using Python to understand sales performance, profitability, customers, products, regions, and the impact of discounting.**

---

## 📌 Project Overview

This project analyzes the **Superstore Sales Dataset** to understand what is driving business performance and where the business may be losing profit.

The analysis goes beyond total sales and examines **profitability, product performance, customer value, regional performance, discount strategy, and time-based trends**.

The goal is to convert raw transactional data into clear business insights and practical recommendations that can support better **pricing, product, customer, regional, and inventory decisions**.

---

## 🎯 Business Problem

The business has detailed transaction-level sales data, but revenue alone does not explain overall business health.

This analysis answers questions such as:

- Which product categories and sub-categories perform best?
- Which products generate the highest sales and profit?
- Which products are consistently loss-making?
- Which regions and states contribute the most sales and profit?
- Does higher discounting negatively affect profitability?
- Which customer segments and customers generate the most value?
- How do sales and profit change over time?
- What actions can improve profitability?

---

## 🎯 Project Objectives

- Analyze overall sales and profit performance.
- Compare category and sub-category performance.
- Evaluate regional, state-level, and customer-segment performance.
- Study the relationship between discounts and profit.
- Identify high-value customers.
- Identify top-selling, high-profit, and loss-making products.
- Analyze monthly sales and profit trends.
- Convert analytical findings into actionable business recommendations.

---

## 📊 Dataset Overview

| Metric | Value |
|---|---:|
| Dataset | Superstore Sales Dataset |
| Business Domain | Retail / E-Commerce |
| Primary Sheet | Orders |
| Transactions | 10,194 |
| Features | 21 |
| Unique Orders | 5,111 |
| Customers | 804 |
| Key Measures | Sales, Profit, Quantity, Discount |

The dataset contains transactional information covering customers, products, categories, sub-categories, regions, states, order dates, sales, quantity, discounts, and profit.

---

## 🧹 Data Cleaning & Preparation

Before performing the analysis, the dataset was checked for data-quality issues.

The workflow included:

- Checking missing values
- Checking duplicate records
- Reviewing data types
- Converting `Order Date` into datetime format
- Creating a `Year-Month` feature for time-based analysis
- Reviewing descriptive statistics and possible outliers
- Validating the main numerical variables: Sales, Profit, Quantity, and Discount

### Data Quality Result

- **Missing values:** 0 across all columns
- **Duplicate rows:** 0

The dataset was therefore suitable for exploratory analysis without imputation or record removal.

---

## 🛠️ Tools & Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## 🔍 Exploratory Data Analysis

The project investigates performance from several business perspectives:

### 1. Overall KPIs

- **Total Sales:** $2.33M
- **Total Profit:** $292.30K
- **Unique Orders:** 5,111
- **Customers:** 804
- **Average Sales / Order:** $228.23
- **Average Profit / Order:** $28.67

### 2. Category & Sub-Category Performance

**Technology** is the strongest overall category, leading in both sales and profit.

**Furniture** generates strong sales but relatively weak profit, indicating a margin-management problem.

At the sub-category level, **Tables and Bookcases are loss-making**, while some other sub-categories also show weak profitability.

### 3. Regional & State Performance

The analysis shows that:

- **West** is the strongest region for both sales and profit.
- **California** and **New York** are among the strongest states.
- **Texas** has high sales but comparatively weaker profitability, suggesting a potential margin issue.

### 4. Discount & Profit Analysis

The analysis shows a **weak negative relationship between Discount and Profit**.

- Discount vs Profit correlation: **approximately -0.22**
- Higher discount levels, particularly **50%–80%**, are associated with multiple loss-making transactions.

This suggests that aggressive discounting can increase sales activity while putting pressure on profit margins.

### 5. Customer & Segment Analysis

The **Consumer** segment contributes the largest share of both sales and profit.

The top customer analysis also shows that a relatively small group of customers contributes meaningful revenue, creating an opportunity for targeted loyalty and retention strategies.

### 6. Product Performance

The **Canon imageCLASS 2200 Advanced Copier** is the leading product by both sales and profit in the analysis.

At the same time, several products consistently generate losses, highlighting the need for product-level profitability monitoring.

### 7. Time-Based Trends

Monthly sales and profit trends were analyzed to identify periods of stronger and weaker performance.

These trends can support:

- Inventory planning
- Promotion timing
- Performance monitoring
- Future business planning

### 8. Correlation Analysis

| Variable Pair | Correlation | Interpretation |
|---|---:|---|
| Sales – Profit | 0.48 | Moderate positive relationship |
| Discount – Profit | -0.22 | Weak negative relationship |
| Quantity – Profit | 0.07 | Very weak positive relationship |
| Sales – Quantity | 0.20 | Weak positive relationship |

> Correlation is used as a directional analytical signal and does not prove causation.

---

## 💡 Key Business Insights

1. **Technology is the strongest category** in both sales and profit.
2. **Furniture has a profitability issue** despite generating high sales.
3. **West is the strongest region** based on both sales and profit.
4. **California and New York are major high-performing markets.**
5. **Higher discounts are associated with lower profit.**
6. A **small group of customers contributes significant revenue**, making customer retention important.
7. A limited number of products drive substantial sales and profit.
8. Several products are **consistently loss-making** and require review.
9. Sales and profit have a **moderate positive relationship (~0.48)**.
10. **Sales volume alone does not guarantee profitability**, as Quantity has only a weak relationship with Profit.

---

## 📈 Business Recommendations

### Product Strategy
- Increase focus and marketing efforts on high-performing Technology products.
- Review the pricing and cost structure of low-margin Furniture products.
- Reassess or discontinue consistently loss-making products.

### Pricing & Discount Strategy
- Reduce excessive discounting, especially at very high discount levels.
- Introduce category-specific discount limits based on profitability.
- Prefer value-based pricing over deep discounting where possible.

### Customer Strategy
- Build loyalty programs for high-value customers.
- Use high-performing customer segments to improve targeting strategies.
- Focus on customer retention and lifetime value.

### Regional Strategy
- Continue investing in strong markets such as the West region.
- Maintain focus on high-performing states such as California and New York.
- Investigate high-sales but lower-profit markets such as Texas.

### Inventory Strategy
- Maintain healthy inventory levels for top-selling and top-profit products.
- Reduce exposure to consistently loss-making products until pricing, sourcing, or demand issues are reviewed.

---

## 🚀 Business Action Plan

| Priority | Action | Expected Impact |
|---|---|---|
| 🔴 High | Reduce excessive discounts | Protect profit margins |
| 🔴 High | Promote high-performing Technology products | Increase profitable revenue |
| 🔴 High | Review loss-making products | Reduce financial losses |
| 🟠 Medium | Improve Furniture pricing strategy | Improve profit margins |
| 🟠 Medium | Expand in strong markets | Support business growth |
| 🟠 Medium | Strengthen high-value customer loyalty | Improve customer retention |
| 🟢 Low | Monitor monthly performance | Improve planning |
| 🟢 Low | Regular product profitability reviews | Continuous improvement |

---

## 📁 Project Structure

```text
Superstore-Sales-Analysis/
│
├── README.md
├── Superstore_Sales_Analysis.ipynb
├── Superstore_Sales_Analysis_Report.pdf
│
├── dataset/
│   └── superstore_sales.xlsx
│
├── images/
│   ├── category_analysis.png
│   ├── regional_analysis.png
│   ├── discount_profit.png
│   ├── monthly_trends.png
│   └── product_analysis.png
│
└── requirements.txt
```

> File names may be adjusted to match the final files uploaded to the repository.

---

## 📄 Project Files

### 📓 Jupyter Notebook
The complete Python-based analysis, including data loading, cleaning, exploration, visualizations, and calculations.

**File:** `Superstore_Sales_Analysis.ipynb`

### 📑 Detailed Report
A business-facing PDF report containing the analysis, charts, key findings, recommendations, and action plan.

**File:** `Superstore_Sales_Analysis_Report.pdf`

### 📊 Dataset
The source Superstore transaction dataset used for the analysis.

**Location:** `dataset/`

---

## 📚 What This Project Demonstrates

This project demonstrates practical Data Analyst skills including:

- Business problem framing
- Data loading and exploration
- Data cleaning and quality validation
- Exploratory Data Analysis
- KPI calculation
- Data aggregation and grouping
- Business-focused visualization
- Time-series analysis
- Correlation analysis
- Customer and product analysis
- Profitability analysis
- Insight generation
- Business recommendation development

---

## ⭐ Portfolio Highlights

This project is designed as a **portfolio case study**, not just a collection of charts.

The analysis follows an end-to-end workflow:

**Business Problem → Data Understanding → Data Cleaning → EDA → Visualization → Business Insights → Recommendations → Action Plan**

The key focus is on answering **business questions with data** and translating the findings into decisions that can potentially improve profitability.

---

## 👤 Author

**Kartik Srivastava**  
BCA – Data Science & Artificial Intelligence  
**Role:** Data Analyst

---

## 📌 Project Status

**Completed — Exploratory Data Analysis**

Future improvements could include:

- Building an interactive Power BI dashboard
- Adding advanced customer segmentation
- Performing deeper profitability analysis
- Developing predictive sales/profit models

---

## 📎 Source Note

All figures, observations, charts, and business recommendations in this README are based on the provided **Superstore Sales Analysis Jupyter Notebook** and the accompanying analysis report.
