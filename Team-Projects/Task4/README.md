<div align="center">

<!-- Animated Waving Header -->
<img src="./assets/header-v3.svg" width="100%" alt="Task 4 | Data Modelling & Business Analysis Header"/>

<!-- Animated Highlights Ticker -->
<img src="./assets/typing-v3.svg" width="100%" alt="Project Highlights"/>

<!-- Animated Badges -->
<img src="./assets/badges-v4.svg" width="100%" alt="Project Badges"/>

</div>

---

## 📌 Table of Contents

- [📖 Project Overview](#-project-overview)
- [👥 Team 6 & Task Breakdown](#-team-6--task-breakdown)
- [🗂️ Workbook Architecture](#️-workbook-architecture)
- [⭐ Data Model (Star Schema)](#-data-model-star-schema)
- [🧹 Data Quality & Cleaning](#-data-quality--cleaning)
- [📊 Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [🔍 Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
- [💡 Business Insights & Recommendations](#-business-insights--recommendations)
- [🚀 How to Explore the Project](#-how-to-explore-the-project)

---

## 📖 Project Overview

This project presents an end-to-end **Data Modelling, Data Quality Auditing, Exploratory Data Analysis (EDA), and Business Intelligence** solution built in Microsoft Excel:  
📄 **[`Task 4 - Data Modelling & Business Analysis.xlsx`](./Task%204%20-%20Data%20Modelling%20%26%20Business%20Analysis.xlsx)** &nbsp;|&nbsp; 🌐 **[View Online in Excel Viewer](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Falimersal%2FGDG-CIC-Data-Analysis-Projects%2Fmaster%2FTeam%2520Projects%2FTask%25204%2FTask%25204%2520-%2520Data%2520Modelling%2520%2526%2520Business%2520Analysis.xlsx)**

The dataset captures **192 transactions** across **3 branches** (`Cairo`, `Giza`, `Alexandria`), **18 customers**, and **16 café & bakery products** from **August to November 2026** — transforming raw operational records into a validated Star Schema, dynamic KPIs, Pivot Tables, and executive-ready insights.

---

## 👥 Team 6 & Task Breakdown

> **Team Leader:** Abdelrhman Elganiny

| # | Member Name | Role & Responsibilities | Status |
|:-:|:---|:---|:---:|
| 1 | **Moaaz Saudi** | 📈 KPI Definitions & DAX Measures | ✅ Done |
| 2 | **Mohamed Ahmed** | 🧩 Star Schema Data Model & Data Quality | ✅ Done |
| 3 | **Ali Mersal** | 🧹 Cleaning Documentation, Pivots, EDA & Business Answers | ✅ Done |
| 4 | **Mohamed Emad** | 🔎 Independent EDA Review & Verification | ✅ Done |
| 5 | **Abdelrhman Elganiny** | 🛡️ Final QA, Testing & Error Resolution | ✅ Done |

---

## 🗂️ Workbook Architecture

The workbook is organized into **9 structured sheets** across four analytical layers — from raw data tables and quality auditing to Star Schema modelling and executive reporting:

| Sheet | Layer | Purpose | Key Contents |
|:---|:---|:---|:---|
| `Team Info` | 📋 Overview | Team roster & ownership | Team #6 members, role assignments & delivery status |
| `Orders` | 🧾 Fact | Core transactions *(192 rows)* | `BC-1001`–`BC-1192`, dates, branch, qty, price & value |
| `Customers` | 📐 Dimension | Customer master *(18 rows)* | ID, name, segment (`New`, `Regular`, `Loyal`), city & age |
| `Products` | 📐 Dimension | Product catalog *(16 rows)* | ID, name, category (`Drink`, `Bakery`, `Dessert`, `Food`) & price |
| `Cleaning` | 🧹 Audit | Data quality log | **29 automated checks** for completeness, uniqueness & integrity |
| `Data Model` | ⭐ Model | Schema & relationships | Validated `1 : *` relationships & Star Schema diagram |
| `EDA` | 📊 Analytics | Formula-driven analysis | KPIs, monthly/branch/category/segment views & IQR outliers |
| `Pivots` | 📊 Analytics | Interactive Pivot Tables | Sales by Month, Branch, Category Share & Top 5 Customers |
| `Answers` | 🎯 Reporting | Executive Q&A | Direct answers to business questions & manager recommendations |

---

## ⭐ Data Model (Star Schema)

The workbook implements a validated **Star Schema** with `Orders` as the central **Fact Table** linked to `Customers` and `Products` (**Dimension Tables**) via **One-to-Many (`1 : *`)** single-direction relationships (`0` orphan keys, `0` duplicate primary keys):

<div align="center">
  <img src="./assets/star-schema-v2.svg" width="100%" alt="Star Schema Data Model Diagram"/>
</div>

---

## 🧹 Data Quality & Cleaning

A suite of **29 automated quality checks** was executed across `Orders`, `Customers`, and `Products` to verify completeness, uniqueness, formatting, and referential integrity:

<div align="center">
  <img src="./assets/quality-checks-v2.svg" width="100%" alt="Data Quality Audit Summary"/>
</div>

| Table | Total Checks | 🟢 Pass | 🟡 Review | 🔵 Info | Audit Summary |
|:---|:---:|:---:|:---:|:---:|:---|
| `Orders` | 17 | 12 | 2 | 3 | Unique IDs (`BC-1001`–`BC-1192`), exact totals; Oct partial (5–11) & no-order gaps flagged |
| `Customers` | 6 | 5 | 1 | 0 | Unique IDs, valid segments, 100% active; `C010` (age 15) flagged for confirmation |
| `Products` | 6 | 5 | 1 | 0 | Unique IDs & names, price header space trimmed; look-alike SKU pairs preserved |
| **Total** | **29** | **22** | **4** | **3** | **100% Referential Integrity & Zero Duplicates** |

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Value | DAX Measure |
|:---|:---:|:---|
| 💰 **Total Sales** | **28,370 EGP** | `SUM(Orders[Order Value])` |
| 🧾 **Number of Orders** | **192** | `DISTINCTCOUNT(Orders[Order ID])` |
| 🛒 **Average Order Value (AOV)** | **147.76 EGP** | `DIVIDE([Total Sales], [Number of Orders])` |
| 👥 **Active Customers** | **18** | `DISTINCTCOUNT(Orders[Customer ID])` |
| 📦 **Total Quantity Sold** | **543 units** | `SUM(Orders[Quantity])` |
| 📈 **Avg Quantity / Order** | **2.83 units** | `DIVIDE([Total Quantity], [Number of Orders])` |

---

## 🔍 Exploratory Data Analysis (EDA)

<details>
<summary><b>📅 1. Monthly Sales Performance (Click to expand)</b></summary>

| Month | Total Sales (EGP) | Orders | AOV (EGP) | Share of Total | Active Days | Avg Sales / Active Day |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Aug 2026** | 4,485 | 38 | 118.03 | 15.8% | 23 | 195.00 EGP |
| **Sep 2026** | 7,135 | 42 | 169.88 | 25.1% | 24 | 297.29 EGP |
| **Oct 2026** *(partial)* | 8,315 | 40 | 207.88 | 29.3% | 7 | **1,187.86 EGP** |
| **Nov 2026** *(up to 25th)* | **8,435** | **72** | 117.15 | **29.7%** | 22 | 383.41 EGP |

</details>

<details>
<summary><b>🏢 2. Branch Performance Comparison (Click to expand)</b></summary>

| Branch | Total Sales (EGP) | Orders | AOV (EGP) | Share | Sep → Nov Trend |
|:---|:---:|:---:|:---:|:---:|:---:|
| 🥇 **Alexandria** | **10,405** | 59 | **176.36** | 36.7% | 📈 **+86.0%** |
| 🥈 **Cairo** | 9,220 | **73** | 126.30 | 32.5% | 📈 **+15.1%** |
| 🥉 **Giza** | 8,745 | 60 | 145.75 | 30.8% | 📉 **-30.6%** ⚠️ |

</details>

<details>
<summary><b>☕ 3. Category & Customer Segment Breakdown (Click to expand)</b></summary>

#### Revenue by Product Category
| Category | Sales (EGP) | Orders | Total Qty | Revenue Share |
|:---|:---:|:---:|:---:|:---:|
| 🥤 **Drink** | **13,120** | **101** | **269** | **46.2%** |
| 🥐 **Bakery** | 8,050 | 62 | 163 | 28.4% |
| 🍰 **Dessert** | 4,360 | 17 | 83 | 15.4% |
| 🥪 **Food** | 2,840 | 12 | 28 | 10.0% |

#### Revenue by Customer Segment
| Segment | Sales (EGP) | Orders | Customers | Revenue Share |
|:---|:---:|:---:|:---:|:---:|
| ✨ **New** | **11,110** | **76** | 6 | **39.2%** |
| 🔄 **Regular** | 10,940 | 69 | 7 | 38.6% |
| 💎 **Loyal** | 6,320 | 47 | 5 | 22.3% |

#### 🏆 Top 5 Customers *(36.9% of Total Revenue — 10,480 EGP)*
1. **Mariam Ali** (`C002` • New) — **2,570 EGP** *(16 orders)*
2. **Amr Samy** (`C017` • Regular) — **2,015 EGP** *(11 orders)*
3. **Malek Nabil** (`C012` • New) — **2,000 EGP** *(11 orders)*
4. **Adam Mostafa** (`C005` • New) — **1,950 EGP** *(13 orders)*
5. **Laila Samir** (`C007` • Regular) — **1,945 EGP** *(14 orders)*

</details>

---

## 💡 Business Insights & Recommendations

1. **🥤 Protect & Expand the Core Revenue Engine**  
   Drinks generate **46.2%** of total revenue (`13,120 EGP`), followed by Bakery at **28.4%** (`8,050 EGP`). Keep the beverage lineup strong and bundle Bakery items to lift AOV — especially in **Cairo**, which leads in order count (`73`) but has the lowest AOV (`126.30 EGP`).
2. **🎯 Retain High-Value Customers**  
   The **Top 5 customers** alone contribute **36.9%** of total sales (`10,480 EGP`), while the `Loyal` segment accounts for the smallest share (`22.3%`). Introducing a targeted loyalty or VIP perks program can secure repeat business.
3. **🚨 Investigate Giza Branch Decline**  
   While Alexandria (`+86.0%`) and Cairo (`+15.1%`) grew from September to November, **Giza declined by `-30.6%`**. Management should review staffing, inventory availability, and local competition at the Giza branch first.

---

## 🚀 How to Explore the Project

1. **View directly in browser:** Open the workbook via **[Microsoft Excel Online Viewer](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Falimersal%2FGDG-CIC-Data-Analysis-Projects%2Fmaster%2FTeam%2520Projects%2FTask%25204%2FTask%25204%2520-%2520Data%2520Modelling%2520%2526%2520Business%2520Analysis.xlsx)** without downloading.
2. **Or open locally:** Download **[`Task 4 - Data Modelling & Business Analysis.xlsx`](./Task%204%20-%20Data%20Modelling%20%26%20Business%20Analysis.xlsx)** in **Microsoft Excel**.
3. Use the interactive slicers and filters on the **`EDA`** and **`Pivots`** sheets to slice performance by Branch, Segment, Category, and Month.

---

<div align="center">

<!-- Animated Waving Footer -->
<img src="./assets/footer-v3.svg" width="100%" alt="Project Footer Banner"/>

</div>
