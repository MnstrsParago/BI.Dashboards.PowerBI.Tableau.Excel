# 🚲 Bicycles of San Francisco
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ad69de9f-cc94-479d-8e28-1f31c8cb4b0e" />

**Subject:** Business Intelligence (Microsoft Power BI)  
**Name:** Abdanur

## 📌 Project Description
This repository contains a Power BI report based on the San Francisco Bay Area bike-share dataset from Google BigQuery.  
The report connects multiple tables in a data model, builds time-series and geography insights, and compares user types (customers vs subscribers) to understand usage patterns.

## 💡 Features
- Connects to **Google BigQuery** public dataset: `bigquery-public-data.san_francisco_bikeshare`
- Data model with relationships between multiple tables (Model view)
- Time-series analysis:
  - monthly / quarterly / yearly trip volume
  - period-over-period growth (MoM / QoQ / YoY)
  - average daily trips
  - trips by weekday and by hour (peak time)
  - most active month for San Jose
- Geography analysis:
  - map visuals for trip volume and average trip duration
  - drill-down to station level
- Ideas / extra analysis:
  - underused stations metric (usage/availability concept)
  - most popular routes (start station → end station)
- User analysis:
  - customers vs subscribers trip volume
  - optional breakdowns (gender / age) if available in data
- Focus on report design: filters, clear layout, titles, legends, readable visuals

## 📦 Technologies
- Microsoft Power BI Desktop
- Power Query + Data Model + DAX
- Google BigQuery (public dataset)
- Map visuals (Power BI built-in)

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/MnstrsParago/BI.PowerBI.SFBicycles.git
   cd BI.PowerBI.SFBicycles
   ```
2. Open the report in Power BI Desktop:
   - `MINI_project3.pbix`
3. If the BigQuery connection fails due to Google account settings, re-authenticate your Google account and try again.
4. In Power BI:
   - **Get Data** → **More** → search **Google** → **Google BigQuery**
   - Choose dataset: `bigquery-public-data` → `san_francisco_bikeshare`
   - Import tables (skip `bikeshare_station_status`)
   - Click **Load** and use **Import** mode
5. Refresh the report.

## 📘 Reflection
This project helped me practice a full Power BI workflow with a real cloud data source: connecting to BigQuery, building a relational model, and creating interactive visuals.  
It also improved my skills in time-series analysis and designing a report that answers clear business questions.
