<div align="center">

# 🛍️ Customer Shopping Behavior Analysis

### *An End-to-End Data Analytics Project Using Python, SQL Server & Power BI*

[![Python](https://img.shields.io/badge/Python-Data%20Cleaning-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Transformation-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-Data%20Analysis-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)](https://github.com/ilikemanish)

<p align="center">
  <a href="#-project-overview">Overview</a> •
  <a href="#-technology-stack">Tech Stack</a> •
  <a href="#-end-to-end-workflow">Workflow</a> •
  <a href="#-2-sql-server--business-analysis">SQL Analysis</a> •
  <a href="#-3-power-bi--interactive-dashboard">Dashboard</a> •
  <a href="#-4-business-insights--recommendations">Recommendations</a>
</p>

</div>

---

## 📌 Project Overview

**Customer Shopping Behavior Analysis** is an end-to-end data analytics project focused on uncovering customer purchasing patterns, shopping preferences, revenue drivers, and customer segments.

Using **Python** for data cleaning and preparation, **SQL Server** for business querying, and **Power BI** for interactive visualization, this project transforms raw transactional data into actionable insights for data-driven decision-making.

### 🎯 Business Objectives

- Understand customer purchasing behavior, preferences, and spending patterns.
- Analyze revenue distribution across **gender** and **age groups**.
- Compare **subscribed vs. non-subscribed** customers in terms of spending and revenue.
- Identify **top-performing products** and high-revenue categories.
- Evaluate the impact of **discounts** on purchasing decisions.
- Analyze **shipping preferences** and **customer review ratings**.
- Segment customers into **New, Returning, and Loyal** groups.
- Deliver an interactive **Power BI dashboard** for executive exploration.

---

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **Python** | Data preparation, cleaning, and feature engineering |
| **Pandas** | Data manipulation, imputation, and transformation |
| **SQL Server** | Relational database storage and business analysis |
| **SQL** | Writing analytical queries (aggregations, CTEs, window functions) |
| **Power BI** | Interactive dashboard design and KPI reporting |
| **Excel / CSV** | Raw dataset handling and initial validation |
| **Jupyter Notebook** | Interactive Python development environment |

---

## 🔄 End-to-End Workflow

```text
Raw Dataset (CSV) ──▶ Python (Cleaning & Prep) ──▶ SQL Server (Business Queries) ──▶ Power BI (Dashboard) ──▶ Business Recommendations
```

1. **Data Collection:** Sourced the raw customer shopping behavior dataset.
2. **Data Exploration & Preparation:** Imported and profiled the dataset in Python.
3. **Data Cleaning:** Handled missing values, standardized column naming, and engineered features.
4. **Database Setup:** Loaded the cleaned dataset into SQL Server.
5. **SQL Analysis:** Answered 10 core business questions using structured SQL queries.
6. **Dashboard Development:** Connected SQL Server data to Power BI to build interactive visuals.
7. **Insights & Recommendations:** Translated analytical findings into actionable business strategies.

---

## 📂 Repository Structure

```text
Customer-Shopping-Behaviour-Analysis/
│
├── Documentation/
│   ├── Customer_Shopping_Behavior_Analysis_Report.pdf
│   └── Customer_Shopping_Behavior_Insights_and_Recommendations.pdf
│
├── Power BI/
│   └── Power_BI_Dashboard.pbix
│
├── Python_Data_Preparation & Cleaning/
│   └── Data_Preparation_and_Cleaning.ipynb
│
├── Raw_data/
│   └── customer_shopping_behavior.csv
│
├── SQL (Data Analysis)/
│   └── Customer_Shopping_Behavior_Analysis.sql
│
├── png logos/
│   └── Technology logos and icons
│
├── Dashboard Preview.png
└── README.md
```

---

## 🐍 1. Python – Data Preparation & Cleaning

Python and Pandas were used to inspect, clean, and transform the raw dataset before database ingestion.

- **Missing Value Imputation:** Identified 37 missing review ratings and imputed them using the **median rating within each product category**.
- **Column Standardization:** Converted all column headers to lowercase `snake_case` for SQL compatibility and consistency.
- **Feature Engineering (`age_group`):** Categorized customers into structured age brackets for demographic analysis.
- **Purchase Frequency Transformation:** Mapped categorical purchase frequencies into numeric day-interval values.
- **Redundancy Removal:** Dropped `promo_code_used` after confirming it was 100% identical to `discount_applied`.
- **Final Validation:** Verified data types and confirmed zero remaining null values.

> **Outcome:** Produced a clean, analysis-ready dataset tailored for SQL Server querying and Power BI reporting.

---

## 🗄️ 2. SQL Server – Business Analysis

SQL Server was used to answer key stakeholder questions using aggregations, filtering, grouping, and window functions.

| # | Business Question Solved |
| :---: | :--- |
| **01** | What is the total revenue generated by each gender? |
| **02** | Do customers who use discounts spend more than the average purchase amount? |
| **03** | Which are the top 5 products based on average review ratings? |
| **04** | What is the average purchase amount for Standard vs. Express shipping? |
| **05** | How do subscribed and non-subscribed customers compare in spending and total revenue? |
| **06** | Which top 5 products have the highest discount usage percentage? |
| **07** | How can customers be segmented into New, Returning, and Loyal groups? |
| **08** | What are the top 3 most purchased products in each category? |
| **09** | How many customers with more than 5 previous purchases hold a subscription? |
| **10** | Which age groups generate the highest revenue? |

> **Outcome:** Extracted structured, business-focused answers directly from the relational database.

---

## 📊 3. Power BI – Interactive Dashboard

An interactive Power BI dashboard was built to give stakeholders a single-screen view of customer segments, sales performance, and shopping trends.

<div align="center">
  <img src="Dashboard%20Preview.png" alt="Customer Shopping Behavior Dashboard" width="90%" />
</div>

<br />

| Key KPIs Tracked | Core Visualizations | Interactive Slicers |
| :--- | :--- | :--- |
| • **Total Customers**<br>• **Total Purchase Revenue**<br>• **Average Purchase Amount**<br>• **Average Review Rating** | • Customer distribution by subscription status<br>• Revenue by product category<br>• Sales performance by age group<br>• Purchase amount by gender<br>• Top 10 products by revenue | • Subscription Status<br>• Gender<br>• Product Category<br>• Shipping Type<br>• Payment Method |

---

## 💡 4. Business Insights & Recommendations

The analytical framework supports strategic decision-making across the following business areas:

| Business Area | Strategic Recommendation |
| :--- | :--- |
| **Customer Segmentation** | Tailor marketing campaigns separately for New, Returning, and Loyal customer segments. |
| **Subscription Strategy** | Evaluate subscription perks and launch targeted offers to improve retention and conversion. |
| **Discount Optimization** | Monitor discount effectiveness to ensure promotions drive incremental spend rather than margin erosion. |
| **Product Performance** | Prioritize inventory and marketing spend on products combining strong revenue with high review ratings. |
| **Demographic Targeting** | Design age-specific campaigns aligned with the highest-performing customer age brackets. |
| **Shipping Experience** | Benchmark Standard vs. Express shipping preferences to optimize delivery options and pricing. |
| **Customer Satisfaction** | Track product ratings continuously to catch quality issues early and boost repeat purchases. |

---

## 📁 Project Documentation

Detailed reports are available in the [`Documentation/`](./Documentation/) folder:

- **Complete Project Report:** Covers business objectives, methodology, Python cleaning steps, SQL analysis, and Power BI dashboard architecture.
- **Insights & Recommendations Report:** A focused 5-page executive summary highlighting business findings and strategic next steps.

---

## 📈 Key Takeaways & Skills Demonstrated

- End-to-end data pipeline execution from raw CSV to executive dashboard.
- Data cleaning, imputation, and feature engineering using **Python & Pandas**.
- Relational querying with aggregations, CTEs, and window functions in **SQL Server**.
- Interactive KPI tracking and multi-slicer dashboard design in **Power BI**.
- Translating technical analysis into clear, business-ready recommendations.

---

## 👨‍💻 About the Author

**Manish Kashyap**  
*Aspiring Data Analyst | Python • SQL • Excel • Power BI • Tableau*

Final-year B.Tech Computer Science student specializing in Artificial Intelligence & Machine Learning, passionate about Data Analytics and Business Intelligence. I enjoy turning raw data into clear, actionable stories through clean pipelines, SQL analysis, and interactive dashboards.

[![GitHub](https://img.shields.io/badge/GitHub-ilikemanish-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ilikemanish)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Site-0A66C2?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-ci5f.vercel.app/)

---

<div align="center">

⭐ **If you found this project helpful, consider giving the repository a star!** ⭐  
*Thank you for visiting!* 🚀

</div>
