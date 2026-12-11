# Superstore Analysis

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7acd896a-68f3-488c-a5f5-f300339ae51e" />

**Subject:** Business Intelligence (Tableau Dashboard)  
**Name:** Abdanur

## 📌 Project Description
This repository contains a Tableau dashboard called **“Superstore Analysis”**.  
The dashboard analyzes the Superstore dataset and provides a clear overview of sales performance, profit, orders, customers, and returns.  
A main parameter lets the user switch the dashboard between **Sales**, **Profit**, and **Orders**, so the same visuals can show different metrics.

## 💡 Features
- One main dashboard: **Superstore Analysis**
- KPI cards:
  - Total Sales
  - Total Profit
  - Number of Orders (unique)
  - Number of Customers (unique)
  - Number of Returns
- Parameter switch (Sales / Profit / Orders) that updates all visuals (except KPI cards)
- Visuals driven by the parameter:
  - Map: metric by State
  - Metric by Segment
  - Metric by Quarter and Year (with trend)
  - Top 5 Sub-Category by selected metric
  - Regional managers performance based on Returns
- Filters on the dashboard:
  - Date
  - Ship Mode
  - Product
- Export button for saving the report as PDF

## 📦 Technologies
- Tableau (Dashboard + Parameters + Filters)
- Tableau workbook file (`.twb`)

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/MnstrsParago/BI.Tableau.SuperstoreAnalysis.git
   cd BI.Tableau.SuperstoreAnalysis
   ```
2. Open `Superstore Analysis.twb` in **Tableau Desktop**.
3. If Tableau asks for the dataset connection, reconnect it to your local Superstore data source.
4. Use the parameter and filters to explore the dashboard, and export to PDF if needed.

## 📘 Reflection
This project helped me practice building a clean BI dashboard in Tableau.  
The parameter-based approach made the report more flexible, because one dashboard can show different business metrics without duplicating visuals.
