# 📱 PhonePe Pulse Data Analysis & Power BI Dashboard

## 📌 Project Overview

The **PhonePe Pulse Data Analysis Project** focuses on analyzing digital payment transactions across India using Python and Power BI.

The objective is to explore transaction trends, user engagement, state-wise and district-wise performance, and digital payment patterns through data analysis and interactive visualizations.

This project uses Python for data processing and analysis, Excel for structured data storage, and Power BI for dashboard development.

## 🎯 Project Objectives

- Analyze PhonePe transaction data across different states and districts.
- Understand year-wise and quarter-wise transaction trends.
- Identify popular transaction categories.
- Analyze registered users and app engagement.
- Explore state-wise and district-wise performance.
- Build an interactive Power BI dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Excel | Data storage and organization |
| Power BI | Interactive dashboard development |

## 📂 Project Workflow

### 1. Data Collection
- Collected PhonePe Pulse data.
- Organized transaction, user, and insurance datasets.

### 2. Data Cleaning & Processing
- Used Python and Pandas for data cleaning.
- Handled missing values and inconsistencies.
- Transformed raw data into structured datasets.

### 3. Exploratory Data Analysis (EDA)
Performed analysis to understand:
- Transaction trends.
- State-wise transaction distribution.
- District-wise performance.
- Year-wise and quarterly growth.
- User registration and engagement patterns.
- Transaction categories and popular brands.

### 4. Excel Data Export
- Exported the processed datasets into an Excel workbook.
- Organized the data into 16 separate sheets for Power BI integration.

### 5. Power BI Dashboard
- Imported the processed Excel data into Power BI.
- Created dimension tables for data modeling.
- Worked on relationships between fact and dimension tables.
- Developing interactive dashboards for better insights.

## 📊 Power BI Data Model

The following dimension tables have been created:

- Dim_State
- Dim_Year
- Dim_Quarter
- Dim_Transaction_Type
- Dim_Brand
- Dim_District

District-level relationships use a combined state and district key (`StateDistrictKey`) to maintain consistent data mapping.

## 📈 Expected Dashboard Insights

- Total transaction amount and transaction count.
- State-wise transaction performance.
- Quarterly transaction trends.
- District-wise transaction analysis.
- User registration trends.
- Insurance transaction analysis.
- Popular payment categories and brands.

## 📁 Project Structure

```text
PhonePe-Pulse-Data-Analysis/
│
├── Python/
│   ├── Data_Analysis.ipynb
│
├── Dataset/
│   └── PhonePe_Pulse_Analysis.xlsx
│
├── PowerBI/
│   └── PhonePe_Dashboard.pbix
│
└── README.md
```

*Note: Update the filenames and folder structure according to your actual repository.*

## 🚀 Project Status

- [x] Data collection
- [x] Data cleaning and preprocessing
- [x] Exploratory Data Analysis
- [x] Excel data export (16 sheets)
- [x] Power BI data import
- [x] Dimension table creation
- [ ] Relationship modeling
- [ ] Interactive dashboard development
- [ ] Final insights and conclusions

## 💡 Learning Outcomes

Through this project, I gained practical experience in:

- Data cleaning and preprocessing using Python.
- Exploratory Data Analysis.
- Working with structured datasets.
- Excel data management.
- Power BI data modeling.
- Creating relationships between tables.
- Developing interactive business intelligence dashboards.

## 👩‍💻 Author

**Kanchan Biswas**

- GitHub: https://github.com/kanchanbiswas058
- LinkedIn: https://www.linkedin.com/in/kanchan-biswas-44988122a/

---

⭐ If you find this project interesting, feel free to explore the repository!
