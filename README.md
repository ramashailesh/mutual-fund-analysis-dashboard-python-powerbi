# Mutual Fund Overview & Insights

This mutual fund analysis project focuses on identifying the top 30 schemes with high returns and low risk using Python, Excel, and Power BI.

Tools Used: Python (Pandas, Sklearn), Excel, Power BI
Dataset: More Than 2500 Mutual Fund Schemes (Top 30 Filtered)

---

## Project Goal

To identify top-performing, low-risk mutual fund schemes using data-driven techniques and present insights through a dynamic, professional Power BI dashboard.

---

## Python-Based Fund Analysis

The analysis began by importing and exploring a dataset of over 2500 mutual fund schemes.

### 1. Data Cleaning
- Removed unnecessary columns
- Handled missing values
- Standardized numeric formats (returns, expense ratios)

### 2. Data Description & Understanding
- Statistical summaries using Pandas: mean, median, mode, min, max, std deviation
- Analyzed fund distributions across return rates, risk levels, and fund age

### 3. Data Normalization
- Used MinMaxScaler from sklearn.preprocessing to normalize numeric fields
- Compared returns and expense ratios on a common scale

### 4. Fund Scoring & Ranking
Custom scoring formula based on:
- High 3-Year Returns
- Low Expense Ratio
- Moderate Fund Age
- Consistent 1-Year Return > 0

### 5. Final Output - Top 30 Funds
Extracted the Top 30 Mutual Funds with the best return-low risk balance.

---

## Power BI Dashboard - Mutual Fund Insights

After processing the data using Python and Excel, I built an interactive dashboard in Power BI to visualize the findings.

### Key Features

#### Dynamic Filters
- Filter by Fund Type, Category, Sub-category, AMC Name, Risk Level, and Fund Rating

#### Key Visuals & KPIs
- Total Investment by Fund Type: AUM across Equity, Debt, Hybrid, etc.
- SIP vs Lumpsum Summary Cards: Monthly SIP trends and minimum lump sum amounts
- Expense Ratio Comparison: By Investment Strategy and Sub-Category
- 3-Year Returns (Donut Chart): Category-wise long-term returns
- Top Performing AMCs: Average return and AUM
- Fund Manager AUM Comparison: Largest fund managers by assets
- Insight Cards: Auto-generated insights with simple explanations

---

## Mutual Fund Investment Insights

| Insight Category | Summary |
|------------------|---------|
| Investment Trends | Equity Funds lead with INR 1.35M Cr total size |
| Fund Manager | Vivek Sharma manages highest AUM: INR 7.3M Cr |
| Cost vs Return | Index Funds have lowest expense ratio: 0.26% |
| Best Return (1Y) | Bank of India Mutual Fund: 14.4% |
| SIP vs Lumpsum | Avg. SIP: INR 528.50/month, Lumpsum Min: INR 3.05K |
| 3-Year Returns | Equity Funds: 37.84%, Hybrid: 14.25% |

---

## Dashboard Preview

The dashboard provides a comprehensive view of the mutual fund landscape, allowing for deep dives into specific fund performances and manager metrics.

---

### Final Conclusion - See the Power of Investment

Through this project and dashboard, the power of investing in mutual funds becomes clear when guided by data-driven insights.

By analyzing returns, expense ratios, risk levels, and fund manager performance, this project demonstrates how financial knowledge, supported by visual tools, can significantly improve financial decisions.

This dashboard is designed to empower users to make smarter, low-risk investments and take control of their financial future. Early and informed mutual fund investment leads to long-term wealth creation. By combining Python for filtering, Excel for cleaning, and Power BI for storytelling, I created a tool that helps both beginners and experts make data-driven, high-reward decisions.

---

## Tool Summary

| Tool | Purpose |
|------|---------|
| Python | Data cleaning, scoring, filtering top 30 funds |
| Excel | Formatting, validation, supporting data |
| Power BI | Interactive dashboard and visual storytelling |

---

## Files in This Repository

| File | Description |
|------|-------------|
| top_30_mutual_funds.xlsx | Final top 30 filtered mutual funds |
| Mutual Fund Dashboard.pbix | Power BI dashboard file |
| Mutual Fund Dashboard.png | Dashboard image preview |

---

## About the Maintainer

Dasari Ramashailesh is an Analytics Engineer with over 6 years of experience building analytics datasets, SQL pipelines, and data warehouse solutions. He specializes in data modeling, ETL/ELT pipelines, and creating professional dashboards in Power BI and Tableau to support financial and operational analysis.

### Feedback and Collaboration

Thank you for exploring this Mutual Fund Analysis project. I am always open to suggestions, improvements, or collaboration ideas.

LinkedIn: https://www.linkedin.com/in/ramashaileshd
Email: ramashaileshd@gmail.com

Your feedback helps in building better data-driven solutions. Feel free to connect and discuss ideas.