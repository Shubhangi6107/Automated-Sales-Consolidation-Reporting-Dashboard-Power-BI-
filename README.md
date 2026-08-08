# 📊 Automated Multi-File Sales Consolidation & Reporting System

**Power BI | Power Query | DAX | Data Validation | Folder-Based Automation**

An end-to-end **automated Sales Analytics solution** built in Power BI to consolidate multiple CSV files from a folder, perform data cleaning and validation, and generate an interactive business dashboard.

The solution is designed so that **new files can be added to the source folder without modifying the Power BI workflow** - a simple **Refresh** updates the entire report.

## 🎯 Objective

Build a scalable sales reporting system that can:

- Automatically consolidate multiple CSV files from a folder
- Clean and transform incoming data using Power Query
- Validate data quality and identify errors
- Detect duplicate records
- Separate **valid and error data**
- Calculate business KPIs using DAX
- Provide interactive dashboards for sales analysis
- Automatically incorporate new files through a single refresh

## ⭐ Why This Project Stands Out

### 🔄 Automated Folder-Based Ingestion

Instead of manually importing every file, Power BI uses the **Folder Connector** to automatically combine files from the source folder.

**New files → Folder → Refresh → Updated Dashboard**

The solution currently processes around **10 CSV files** and is designed to scale to any number of files following the same structure.

### 🛡️ Data Quality & Validation Layer

A dedicated validation process identifies:

- Missing Order IDs
- Invalid / missing dates
- Missing prices
- Invalid quantities
- Duplicate Order IDs
- Source file responsible for the issue

Clean and error records are separated so that **only validated data contributes to business KPIs**.

### 📈 Business-Focused Dashboard

The dashboard provides actionable sales insights through:

- Total Revenue
- Total Orders
- Total Quantity
- Average Order Value
- Month-over-Month Revenue Growth
- Revenue Trend
- Category-wise Revenue
- Customer-wise Revenue
- Top Customer Analysis

### 🎛️ Interactive Reporting

Users can dynamically analyze performance using:

- Date / Month slicers
- Category slicers
- Top customer ranking
- Dynamic chart titles
- Monthly trend analysis
- Descending revenue-based sorting

## 🧹 Data Transformation & Validation

Power Query was used for:

- Data type standardization
- Text trimming and cleaning
- Null / blank handling
- Duplicate detection
- Revenue calculation
- Date transformation
- Year / Month / Month Number creation
- Validation status classification

Example validation logic:

Invalid Quantity

Missing Price

Invalid Date

Missing OrderID

Duplicate

Valid

## 📊 Key KPIs

| **KPI**                | **Purpose**                 |
| ---------------------- | --------------------------- |
| 💰 Total Revenue       | Overall sales performance   |
| 🛒 Total Orders        | Number of unique orders     |
| 📦 Total Quantity      | Products sold               |
| 💵 Average Order Value | Revenue generated per order |
| 📈 Revenue MOM %       | Monthly sales growth        |

## 📈 Dashboard Visuals

The report includes:

- **KPI Cards** - Revenue, Orders, Average Order Value
- **Monthly Revenue Trend** - Identify sales patterns over time
- **Category Revenue Chart** - Compare category performance
- **Top Customers Chart** - Identify high-value customers
- **Customer Summary Table** - Revenue and order-level analysis
- **Date & Category Slicers** - Interactive filtering
- **Error Report** - Visibility into data quality issues

## 🔄 Refresh Automation

The biggest advantage of this solution is its **low-maintenance refresh workflow**.

To process new data:

Add New CSV

↓

SalesFiles Folder

↓

Open Power BI

↓

Refresh

↓

Power Query automatically processes the file

↓

Validation + Transformation

↓

Dashboard Updated

No manual consolidation of individual files is required.

**Important:** New files should maintain the same column structure and headers as the existing files.

## 💼 Business Impact

- Reduced repetitive manual consolidation effort by approximately **80-90%**
- Improved reporting accuracy through automated validation
- Reduced debugging time by identifying the **specific error type and source file**
- Enabled scalable reporting across multiple months and years
- Created a reusable reporting framework requiring only a **single refresh**

## 🛠️ Tech Stack

- **Power BI Desktop**
- **Power Query (M)**
- **DAX**
- **CSV / Excel**
- Data Cleaning & Validation
- Folder-Based Data Ingestion
- Interactive Data Visualization
