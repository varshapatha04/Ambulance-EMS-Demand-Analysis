# 🚑 Ambulance EMS Demand Analysis

## 📌 Project Overview

The Ambulance EMS Demand Analysis project focuses on understanding historical Emergency Medical Services (EMS) call patterns using data analysis and visualization.

The project analyzes emergency call records to identify demand patterns across different hours, days, months, emergency categories, and townships.

The insights can help understand areas and time periods with higher EMS demand and support further research into ambulance resource planning.

## 🎯 Objectives

- Analyze historical EMS emergency call data.
- Identify the most frequent emergency categories.
- Understand hourly and daily emergency demand patterns.
- Identify townships with higher EMS call volumes.
- Visualize geographical distributions of EMS calls.
- Present meaningful insights through an interactive Power BI dashboard.

## 🛠️ Technologies Used

- Python
- Pandas
- Google Colab
- Power BI
- Git and GitHub

## 📂 Dataset

**Dataset:** Montgomery County 911 Calls Dataset

**Source:** [Kaggle – Montgomery County 911 Calls](https://www.kaggle.com/datasets/mchirico/montcoalert)

The dataset contains historical 911 call records from Montgomery County, Pennsylvania, USA.

It includes information such as:
- Emergency call category
- Date and time
- Latitude and longitude
- Township
- ZIP code
- Incident address

## ⚙️ Project Workflow

1. **Data Collection:** Obtained the historical 911 calls dataset.
2. **Data Cleaning:** Handled missing values and duplicate records.
3. **Data Transformation:** Converted timestamps and extracted hour, day, month, and year.
4. **Data Filtering:** Selected EMS-related emergency records.
5. **Exploratory Data Analysis:** Analyzed emergency categories, hourly patterns, daily patterns, and township-wise demand.
6. **Data Visualization:** Created an interactive Power BI dashboard.

## 📊 Power BI Dashboard

The dashboard contains seven visualizations:

1. EMS Emergency Category Distribution – Pie Chart
2. Hourly EMS Demand Analysis – Column Chart
3. Township-wise EMS Calls – Bar Chart
4. Day-wise EMS Demand Analysis – Column Chart
5. Monthly EMS Demand Analysis – Line Chart
6. EMS Emergency Category Treemap
7. Top 10 EMS Emergency Categories – Bar Chart

## 🔍 Key Insights

- Respiratory emergencies are among the most frequent EMS call categories.
- Cardiac emergencies also represent a significant portion of EMS calls.
- EMS call volumes vary across different hours of the day.
- Friday recorded the highest total number of EMS calls among the weekdays in the analyzed data.
- Norristown recorded the highest EMS call volume among the townships analyzed.

## ⚠️ Project Limitations

This project uses historical emergency call records. The dataset does not contain actual ambulance dispatch-to-arrival times, live ambulance availability, ambulance station locations, or real-time traffic information.

Therefore, this project identifies historical EMS demand patterns and potential high-demand areas. It does not establish actual ambulance response-time performance or an optimized ambulance deployment system.

## 🚀 Future Scope

- Integrate real-time traffic information.
- Include ambulance station and availability data.
- Analyze ambulance response times using suitable datasets.
- Explore predictive models for EMS demand forecasting.
- Develop a decision-support system for ambulance resource planning.

## 👩‍💻 Author

**Varsha**

B.Tech Student

---

⭐ If you find this project interesting, feel free to explore the repository!
