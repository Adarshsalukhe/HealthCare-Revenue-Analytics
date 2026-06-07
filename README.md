# 🏥 Healthcare Revenue & Billing Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

## 📌 Project Overview

An end-to-end Data Analytics project analyzing **23,754 hospital patient records** across **6 years (2019–2024)**. This project covers the complete data analyst workflow — from raw data cleaning to SQL analysis to an interactive Power BI dashboard with business recommendations.

**Business Problem:** Identify revenue trends over the last 5 years, analyze billing patterns, detect overcharging issues, and provide actionable recommendations to improve hospital revenue performance.

---

## 🔗 Live Dashboard

👉 [View Interactive Dashboard on Power BI](https://app.powerbi.com/groups/b0cd928a-fe88-4c1c-9f5a-0dcb13fd7c4b/reports/867cfef0-5c39-4569-a3c4-ed8bea5f8a22/05b62af9e0ea32457031?experience=power-bi)

---

## 📊 Dashboard Preview

### Page 1 — Healthcare Revenue & Billing Analytics
- KPI Cards: Total Patients, Total Revenue, Avg Billing Amount, Overcharged Patients
- Revenue Trend (2019–2024)
- Revenue by Admission Type (Elective, Urgent, Emergency)
- Top Hospitals by Revenue
- Revenue by Medical Condition
- Overcharge Distribution
- Revenue by Insurance Provider

### Page 2 — Revenue Insights & Recommendations
- YoY Revenue Growth %
- Monthly 2024 vs 2023 Comparison
- Key Findings Text Boxes
- Business Recommendations Table

---

## 🗂️ Project Structure

```
HealthCare-Revenue-Analytics/
│
├── data/
│   ├── raw/
│   │   └── Hospital_dataset_final.csv        # Original dataset from Kaggle
│   ├── cleaned/
│   │   └── Hospital_Cleaned.csv              # Cleaned master dataset
│   └── queries/
│       ├── query_yearly_revenue.csv
│       ├── query_admission_revenue.csv
│       ├── query_top_hospitals.csv
│       ├── query_medical_condition.csv
│       ├── query_overcharge.csv
│       ├── insight_yearly_trend.csv
│       ├── insight_condition.csv
│       ├── insight_insurance.csv
│       ├── insight_recommendations.csv
│       └── insight_monthly_comparison.csv
│
├── scripts/
│   ├── data_cleaning.py                      # Data cleaning pipeline
│   └── sql_analysis.py                       # SQL queries via SQLite
│
├── dashboard/
│   └── Healthcare_Dashboard.pbix             # Power BI dashboard file
│
└── README.md
```

---

## 🔄 Project Workflow

```
Raw Dataset (Kaggle)
      ↓
Data Cleaning (Python + Pandas)  # Used Google Colab
      ↓
SQL Analysis (SQLite)   # Used Google Colab
      ↓
Power BI Dashboard (2 Pages)
      ↓
Business Insights & Recommendations
```

---

## 🧹 Phase 1 — Data Cleaning

**Tool:** Python (Pandas) # Google Colab

### Issues Found & Fixed

| Issue | Fix Applied |
|---|---|
| 10 column names had typos/truncations | Renamed all columns correctly |
| Date columns stored as strings | Converted to datetime format |
| No Year/Month columns | Extracted from Date_of_Admission |
| Name column had missing spaces | Fixed using regex |
| Text columns had inconsistent casing | Standardized to Title Case |
| Billing columns had excessive decimals | Rounded to 2 decimal places |

### Key Columns Renamed

| Before | After |
|---|---|
| `Nam` | `Name` |
| `BlooType` | `Blood_Type` |
| `MedicaCondition` | `Medical_Condition` |
| `DatoAdmission` | `Date_of_Admission` |
| `InsurancProvider` | `Insurance_Provider` |
| `BillinAmount` | `Billing_Amount` |
| `RooNumber` | `Room_Number` |
| `AdmissioType` | `Admission_Type` |
| `DischargDate` | `Discharge_Date` |
| `TesResults` | `Test_Results` |

---

## 🗃️ Phase 2 — SQL Analysis

**Tool:** SQLite (via Python) # Google Colab

### Queries Written

| Query | Business Question |
|---|---|
| Yearly Revenue | How has total revenue changed year over year? |
| Revenue by Admission Type | Which admission type generates most revenue? |
| Top 10 Hospitals | Which hospitals generate highest revenue? |
| Revenue by Medical Condition | Which conditions drive most billing? |
| Overcharge Analysis | How many patients are overcharged per year? |

---

## 📈 Phase 3 — Key Insights

### 1. Revenue Trend
- Revenue grew **57% in 2020** (likely COVID-related admissions spike)
- Revenue stabilized at **~$120M** from 2021–2023
- 2024 shows lower revenue due to **partial year data (Jan–May only)**

### 2. Overcharging Problem
- **50% of patients** are flagged as overcharged
- Risk of billing disputes and reputation damage
- Recommendation: Audit billing process immediately

### 3. Insurance Provider Distribution
- All 5 providers (Cigna, BlueCross, UnitedHealth, Medicare, Aetna) contribute **equally (~20% each)**
- No single provider dominates — opportunity to negotiate preferred rates

### 4. Medical Conditions
- All 6 conditions generate **similar revenue (~$100M each)**
- Arthritis is the highest revenue-generating condition

---

## 💡 Business Recommendations

| Priority | Area | Action | Expected Impact |
|---|---|---|---|
| 1 | Revenue Recovery | Increase patient intake by 15% in H2 2024 | +$20M revenue |
| 2 | Overcharge Management | Audit billing — reduce Very High overcharge by 50% | -$15M dispute losses |
| 3 | Patient Retention | Introduce loyalty program & track returning patients | +10% retention |
| 4 | Seasonal Planning | Expand capacity during high-demand periods | +$8M seasonal revenue |
| 5 | Insurance Optimization | Negotiate preferred rates with top 2 insurers | +5% margin improvement |

---

## 📦 Dataset

- **Source:** [Kaggle — Healthcare Revenue and Billing Analytics](https://www.kaggle.com/datasets/deevajain2607/healthcare-revenue-and-billing-analytics)
- **Records:** 23,754 patient records
- **Time Period:** May 2019 – May 2024
- **Features:** 21 columns (Patient ID, Age, Gender, Medical Condition, Billing Amount, Insurance Provider, etc.)

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data cleaning & transformation |
| SQLite | SQL analysis & querying |
| Power BI Desktop | Dashboard & visualizations |
| Power BI Service | Publishing & sharing |
| Google Colab | Development environment |

---


### Dashboard
- Open `dashboard/Healthcare_Dashboard.pbix` in Power BI Desktop
- Refresh data sources if needed
- Or view the live dashboard via the link above

---

## 👤 Author

**Adarsh Anay Salukhe**
- GitHub: [@AdarshSalukhe](https://github.com/AdarshSalukhe)
- LinkedIn: [Connect with me](www.linkedin.com/in/adarsh-salukhe-a0a44221a)

---

## ⭐ If you found this project useful, please give it a star!
