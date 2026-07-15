# ☕ Coffee Shop Sales Analytics Dashboard

**Business Analytics & Interactive Data Visualization | Power BI**

An interactive Power BI dashboard that turns ~149,000 raw coffee shop sales transactions into clear, actionable business insights. Built for DSC651 (Data & Information Visualization) by team **VISUALATTE**.

> *"Brewed Insights — Turning Data into Decisions. Brewing Growth."*

---

## 📊 Project Overview

Coffee shop transaction data typically sits in a flat, tabular format that makes it hard for management to spot trends, peak hours, or high-value products. This project bridges that "insight gap" by transforming the raw data into a four-page interactive dashboard that lets business owners, marketing teams, and operations staff explore performance without technical expertise.

The workflow ran end to end:

- **Data preprocessing & cleaning** in Excel to ensure quality, consistency, and readiness for analysis
- **Data modeling & DAX measures** for KPIs and time-based calculations
- **Dashboard design** applying visualization theory (Information Hierarchy, Cognitive Load Theory, and Shneiderman's *overview first, zoom and filter, details on demand*)
- **Data storytelling** to connect the visuals back to real business decisions

## 🗂️ Dataset

| | |
|---|---|
| **Records** | 149,116 transactions |
| **Attributes** | 13 |
| **Time period** | Jan 2023 – Jun 2023 |
| **Stores** | Astoria, Hell's Kitchen, Lower Manhattan (NYC) |
| **Fields** | transaction date & time, store location, product category / detail / type, quantity, unit price, revenue, hour, time block |
| **Data quality** | 0 missing values, 0 duplicates, 0 invalid values |

## 📈 Dashboard Pages

1. **About** — project context, objectives, dataset description, and stakeholders
2. **Main Dashboard** — KPI cards (Total Revenue, Transactions, Quantity Sold, Avg Transaction Value), monthly revenue trend, revenue by store, top product categories, and top products
3. **Exploratory Data Analysis (EDA)** — revenue by hour, revenue by day of week, average transaction by store, transactions by hour, and revenue distribution across the day
4. **Data Profile** — dataset summary, data quality checks, records over time, and a full attribute profile for transparency

## 🔑 Key Insights

- **Revenue:** ~$698.81K total across the six months, with ~214K items sold and a $4.69 average transaction value
- **Growth:** Monthly revenue rose steadily from $81.7K (Jan) to $166.5K (Jun)
- **Peak demand:** Sales peak at **10 a.m.** (~$89K, ~18.5K transactions); mornings drive **55.6%** of total revenue
- **Stores:** Near-even split — Hell's Kitchen (33.8%), Astoria (33.2%), Lower Manhattan (32.9%)
- **Products:** Coffee (38.6%) and Tea (28.1%) lead category revenue; top item is *Sustainably Grown Organic (Lg)*
- **Weekly pattern:** Fairly consistent, with Monday strongest and Saturday weakest

## 🖼️ Dashboard Preview

| About | Main Dashboard |
|---|---|
| ![About page](images/about-page.png) | ![Main dashboard](images/main-dashboard.png) |

| EDA | Data Profile |
|---|---|
| ![EDA dashboard](images/eda-dashboard.png) | ![Data profile](images/data-profile.png) |

## 🛠️ Tools & Skills

`Power BI` · `DAX` · `Data Visualization` · `Business Analytics` · `Data Preprocessing` · `Data Cleaning` · `Data Modeling` · `Microsoft Excel` · `KPI Reporting` · `Exploratory Data Analysis` · `Dashboard Design` · `Data Storytelling`

## 📁 Repository Structure

```
coffee-sales-dashboard/
├── README.md
├── dashboard/   → Power BI report (.pbix)
├── data/        → cleaned dataset (.xlsx)
├── docs/        → full magazine report + Chapter 4 (design & implementation)
└── images/      → dashboard screenshots
```

## ▶️ How to Open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free)
2. Download `dashboard/Coffee Shop Sales - Cleaned Dashboard.pbix`
3. Open it in Power BI Desktop to explore all four pages interactively

## 👥 Team — VISUALATTE

Norish Luxica · Nur Mashirah · Siti Syakirah · Nur Dini Syaqirin · Muhammad Akmal · Muhammad Aqil · Mohammed 'Izzat Iman

---

*Academic group project — DSC651, Data & Information Visualization.*
