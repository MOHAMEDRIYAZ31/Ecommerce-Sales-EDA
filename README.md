# 🛒 E-Commerce Sales Analysis (Online Retail) – EDA

Exploratory Data Analysis of a UK-based online giftware retailer (01 Dec 2010 – 09 Dec 2011) using **Python**, **Excel**, and **Power BI**.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black) ![Excel](https://img.shields.io/badge/Excel-Verification-217346?logo=microsoftexcel&logoColor=white)

## 📌 Project Overview

* **Dataset:** [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail) (`Online Retail.xlsx`)
* **Raw Data:** 541,909 rows × 8 columns
* **Cleaned Data:** **531,172 rows** (10,737 invalid/duplicate rows removed)
* **Net Revenue:** **£9,770,919.71**

---

## 🧹 Data Cleaning Pipeline

```mermaid
flowchart LR
    A[Raw Data<br/>541,909 rows] --> B[Remove Duplicates<br/>-5,268 rows]
    B --> C[Remove Stock Adjustments<br/>-1,336 rows]
    C --> D[Remove Price <= 0<br/>-1,176 rows]
    D --> E[Remove Non-Product Codes<br/>-2,957 rows]
    E --> F[Clean Data<br/>531,172 rows]
```

---

## 📊 Key Findings & Visualizations

### 1. Monthly Revenue Trend (£)

Sales accelerate strongly in autumn and peak in **November 2011 (£1.43M)** driven by Christmas wholesale demand. *(Note: Dec 2011 is incomplete, ending on Dec 9.)*

```mermaid
xychart-beta
    title "Monthly Net Revenue (£ Thousands)"
    x-axis ["Dec'10", "Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec'11*"]
    y-axis "Revenue (£K)" 0 --> 1500
    bar [758, 579, 499, 679, 482, 731, 724, 677, 701, 1011, 1062, 1427, 440]
    line [758, 579, 499, 679, 482, 731, 724, 677, 701, 1011, 1062, 1427, 440]
```

### 2. Top 5 Products by Revenue (£)

Home decor and party items dominate overall sales value.

```mermaid
xychart-beta
    title "Top 5 Products by Revenue (£ Thousands)"
    x-axis ["Regency Cakestand", "Heart T-Light Holder", "Party Bunting", "Jumbo Bag Red", "Rabbit Night Light"]
    y-axis "Revenue (£K)" 0 --> 180
    bar [164.5, 99.6, 98.2, 92.2, 66.7]
```

### 3. Revenue Share by Market

The **United Kingdom accounts for 84.8%** of total revenue, showing heavy single-market concentration.

```mermaid
pie showData
    title Revenue Share (UK vs International)
    "United Kingdom (84.8%)" : 84.8
    "Netherlands (2.9%)" : 2.9
    "EIRE (2.7%)" : 2.7
    "Germany (2.1%)" : 2.1
    "France (1.9%)" : 1.9
    "Other Countries (5.6%)" : 5.6
```

### 4. Revenue by Weekday (£ Thousands)

Tuesday and Thursday are the peak wholesale ordering days. There are **no sales on Saturday**.

```mermaid
xychart-beta
    title "Revenue by Weekday (£ Thousands)"
    x-axis ["Mon", "Tue", "Wed", "Thu", "Fri", "Sun"]
    y-axis "Revenue (£K)" 0 --> 2300
    bar [1683, 2085, 1782, 2132, 1767, 798]
```

---

## 💡 Summary Metrics

| Metric | Value |
| --- | --- |
| Total Orders | 19,773 |
| Mean Order Value | £518.22 |
| Median Order Value | £302.20 |
| Cancelled Invoices | 14.75% (1.63% of rows) |
| Top Customer (ID 14646) | \~£279K |
| Top 10% Customers Share | \~60% of revenue |

## 🛠️ How to Run

1. Download `Online Retail.xlsx` from the UCI link above and place it in this folder.
2. Install libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. Open and run `Project1_Ecommerce_EDA.ipynb`. It exports `clean_online_retail.csv` for Excel and Power BI.

## 📂 Repository Files

* `Project1_Ecommerce_EDA.ipynb` — Complete EDA notebook (cleaning, 10+ business questions, charts)
* `README.md` — Project documentation and visual summary

---

## Author

**Mohamed Riyaz** | [GitHub](https://github.com/MOHAMEDRIYAZ31) | [Email](mailto:riyaz312005@gmail.com)
