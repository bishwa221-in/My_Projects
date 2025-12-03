📌 **Project Overview**

This project analyzes the global and regional impact of the COVID-19 pandemic using an Excel dataset. It explores confirmed cases, deaths, recoveries, severity levels, and population-adjusted infection rates.
The goal is to convert raw COVID-19 data into meaningful insights using Excel formulas, pivot tables, and visualizations.

📂 **Dataset Description**

The analysis is based on an Excel dataset containing COVID-19 statistics for multiple countries.
Key columns in the dataset include:
  -Country/Region
  -Confirmed Cases
  -Deaths
  -Recovered
  -Active Cases
  -Population
  -Continent
  -Date of First Case
  -Death Rate (calculated)
  -Recovery Rate (calculated)
  -Infection Rate (per population)
  -Category (High Risk / Medium Risk / Low Risk)

🧹 **Data Cleaning & Processing**

Performed entirely in Excel:
-Removed irrelevant “Unnamed” metadata columns
-Standardized text fields (countries, continents)
-Fixed date formatting
-Created calculated columns (death rate, infection rate, recovery rate)
-Used conditional formatting to highlight hotspots
-Added categories based on severity levels

🧮 **Key Metrics Calculated**
-Death Rate = Deaths / Confirmed
-Recovery Rate = Recovered / Confirmed
-Infection Rate = Confirmed / Population
-Risk Level Classification based on infection severity

📈 **Insights & Analysis**
-Regions with smaller populations often show a higher infection percentage.
-Some countries maintain 100% recovery rates due to low case counts.
-Recovery and death trends vary widely across regions due to healthcare differences.
-Several countries fall into the High-Risk category due to high infection rate relative to population.

📊 **Excel Visualizations**

The Excel file includes:
-Column charts → Confirmed cases by country
-Pie charts → Distribution of cases across continents
-Pivot tables → Regional summaries
-Trend-based visuals (where applicable)

💡 **Key Findings**
-Several countries maintain full recovery rates.
-Infection rate and population size show strong inverse relationships in multiple cases.

⚠️ **Limitations**
-Some countries lack complete or consistent reporting.
-Excel is limited for long time-series or interactive modeling.
-Dataset represents a static snapshot.

📁 **How to Use**
-Download the Excel file
-Open the cleaned dataset sheet
-View pivot tables and charts
-Filter by region, category, or continent for insights
