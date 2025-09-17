# 📊 Retail Vendor Insights: A Data-Driven Performance Analysis

_An end-to-end project analyzing vendor contributions, brand performance, and sales dynamics using SQL, Python, and Tableau._

---

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Insights](#research-questions--insights)
- [Dashboard](#dashboard)
- [How to Run the Project](#how-to-run-the-project)
- [Key Recommendations](#key-recommendations)
- [Author](#author)

---

## 📖 Overview
This project focuses on evaluating vendor performance and product sales to uncover actionable insights for improving retail strategies. The workflow includes data ingestion, preprocessing, exploratory analysis, and visualization to guide decision-making around purchasing, pricing, and promotions.

---

## 💡 Business Problem
Efficient sales and vendor management are vital in retail. The project addresses:
- Detecting underperforming brands requiring pricing or promotional adjustments
- Understanding vendor contributions to overall sales and profit
- Evaluating the cost-effectiveness of bulk purchasing
- Identifying bottlenecks in inventory turnover
- Validating differences in vendor profitability using statistical methods

---

## 📂 Dataset
- Multiple CSVs covering **sales, vendors, and inventory** located in the `/data/` folder
- Summary tables created to consolidate vendor-level metrics for downstream analysis

---

## 🛠 Tools & Technologies
- **SQL** – joins, filtering, aggregations, and CTEs
- **Python** – Pandas, Matplotlib, Seaborn, SciPy
- **Tableau** – dashboards and interactive visualization
- **GitHub** – version control & project hosting

---

## 📁 Project Structure
```
vendor-performance-analysis/
│
├── README.md
├── .gitignore
├── Retail Vendor Insights Report.pdf
│
├── data/
│   ├── vendor_sales_summary.csv
|
├── images/
│   ├── Dashboard
|
├── notebooks/
│   ├── exploratory_data_analysis.ipynb
│   ├── retail_vendor_performance_analysis.ipynb
│
├── scripts/
│   ├── ingestion_db.py
│   └── get_vendor_summary.py
│
├── dashboard/
│   └── vendor_performance_dashboard.twb
```
---

## 🧹 Data Cleaning & Preparation
- Removed invalid or zero-value transactions (profit, margin, and sales quantity ≤ 0)
- Handled outliers such as abnormally high freight costs
- Standardized data types and merged lookup tables
- Built vendor-level summary tables

---

## 🔎 Exploratory Data Analysis (EDA)
- **Negative or Zero Values:** Found loss-making transactions and unsold inventory
- **Outliers:** Significant spikes in freight and purchase costs
- **Correlations:**
  - Strong relationship between purchase and sales quantities (0.999)
  - Weak/negative relationship between profit margin and sales price (-0.179)

---

## 📊 Research Questions & Insights
1. **Promotions:** Identified ~200 brands with low sales but high profitability
2. **Vendor Dependence:** Top 10 vendors account for ~65% of purchases, highlighting reliance risks
3. **Bulk Orders:** Large orders provide ~72% cost savings per unit
4. **Inventory Turnover:** ~$2.7M worth of products remained unsold
5. **Vendor Profitability:**
   - Higher-performing vendors average ~31% margins
   - Lower-performing vendors average ~41% margins
6. **Hypothesis Testing:** Confirmed statistically significant profitability differences among vendors

---

## 📈 Dashboard
The Tableau dashboard highlights:
- Vendor contributions to revenue and profitability
- Brand-level sales performance
- Inventory turnover analysis

![Vendor Performance Dashboard](images/Dashboard.png)

---

## 🚀 How to Run the Project
1. Clone the repository:
```bash
git clone https://github.com/yourusername/retail-vendor-insights.git
```
2. Load CSV data into the database:
```bash
python scripts/ingestion_db.py
```
3. Build vendor summaries:
```bash
python scripts/get_vendor_summary.py
```
4. Explore Jupyter notebooks:
   - `exploratory_data_analysis.ipynb`
   - `retail_vendor_performance_analysis.ipynb`
5. Open the Power BI dashboard:
   - `dashboard/vendor_performance_dashboard.twb`

---

## ✅ Key Recommendations
- Diversify vendor base to reduce over-reliance
- Optimize bulk purchasing strategies
- Adjust pricing for slow-moving high-margin products
- Develop clearance strategies for unsold inventory
- Strengthen promotions for underperforming vendors

---

## 👤 Author
**Saketh Danthuri**  
**Data Analyst**  
📧 Email: [saketh1000@gmail.com](saketh1000@gmail.com)  
🔗 [Portfolio Website](https://saketh-danthuri.github.io/)
🔗 [Linkedin](https://www.linkedin.com/in/saketh-danthuri/)