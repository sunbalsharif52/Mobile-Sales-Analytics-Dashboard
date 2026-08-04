# 📱 Mobile Sales Analytics & Performance Dashboard (Power BI)

An end-to-end **Power BI** project transforming raw data into an interactive, enterprise-grade sales dashboard. This project covers data extraction, advanced cleaning with **Power Query**, relational **Data Modeling**, dynamic **DAX calculations**, and clean **UI/UX visual design**.

---

## 📊 Dashboard Preview

### 1. Executive Sales Overview
![Main Dashboard](./1.jpg)

### 2. Month-To-Date (MTD) Report
![MTD Report View](./2.png)

### 3. Same Period Last Year (SPLY) Comparison
![SPLY Report View](./3.png)

---

## 🛠️ End-to-End Project Workflow

### 1. Data Cleaning & Transformation (Power Query)
* **Raw Data Ingestion:** Extracted raw, unorganized sales transaction records.
* **Data Cleaning:** Cleaned missing/null values, corrected data types (dates, numerical values, text), and trimmed whitespace.
* **Query Optimization:** Applied custom conditional columns, split columns for granular analysis, and optimized data load times using Power Query M Engine.

### 2. Data Modeling & Relationships
* **Schema Design:** Built a structured **Star Schema / Relational Model** connecting Fact tables (Sales) with Dimension tables (Date, Products/Brands, Geography).
* **Relationship Building:** Established 1-to-Many ($1:*$) active relationships with single/cross-filter direction settings to enable accurate data aggregation.

### 3. Advanced DAX Calculations (Data Analysis Expressions)
Implemented dynamic measures for key performance indicators (KPIs) and Time Intelligence analysis:
* **MTD (Month-to-Date) Sales:** Dynamic aggregation of current month's performance.
* **QTD (Quarter-to-Date) Sales:** Quarter-wise performance metrics.
* **Same Period Last Year (SPLY):** Year-over-Year (YoY) comparison to track growth trends against previous year's sales.
* **Dynamic KPIs:** Key measures for `Total Sales`, `Total Quantity`, `Total Transactions`, and `Average Price`.

---

## 📈 Key Insights & Features

* **High-Level KPIs:**
  - **Total Revenue:** $769M
  - **Total Units Sold:** 19K
  - **Transactions:** 4K
  - **Average Price:** $40K
* **Geographical & Brand Analysis:** Detailed breakdown of sales across major cities (Kolkata, Hyderabad, Lucknow, etc.) and top brands (Apple, Samsung, OnePlus, Vivo).
* **Time-Intelligence & Trends:** Line and area charts tracking monthly demand patterns and day-of-week shopping performance.
* **Customer Behavior:** Breakdown of payment channels (UPI, Credit Card, Debit Card) and customer ratings analysis.
* **Interactive Navigation:** Custom filters, slicers, and dynamic page buttons (MTD Report, SPLY View) for intuitive drill-downs.

---

## 🧰 Tech Stack & Tools

* **Data Transformation:** Power Query (M Language)
* **Data Modeling:** Power BI Relationship View (Star Schema)
* **Analytics Engine:** DAX (Data Analysis Expressions)
* **Visualization:** Power BI Desktop

---

## 📂 Repository Structure

```text
├── Data/                       # Raw and Processed Datasets
├── Mobile_Sales_Dashboard.pbix  # Complete Power BI Source File
├── 1.jpg                       # Executive Sales Overview Screenshot
├── 2.png                       # MTD Report Screenshot
├── 3.png                       # SPLY Comparison Screenshot
└── README.md                   # Detailed Project Documentation
