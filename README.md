# 🏥 Hospital Emergency Room Analysis Dashboard
### End-to-End Excel Project

![Dashboard Preview](Hospital%20Dashboard%20Final.png)


---

## 📌 Project Overview

This repository contains a fully interactive **Hospital Emergency Room (ER) Analysis Dashboard** built end-to-end in **Microsoft Excel**. The project covers the complete data analytics pipeline — from raw data import and transformation using **Power Query**, through relational data modeling in **Power Pivot**, to dashboard design and insight generation using PivotTables, DAX formulas, and interactive slicers.

The dashboard empowers hospital administrators, department heads, and operational teams to monitor ER performance metrics, identify patient flow bottlenecks, and make data-driven decisions that improve service efficiency and patient satisfaction.

---

## 🎯 Objectives

- Centralize raw ER patient data into a clean, structured data model
- Enable time-based analysis across **2023–2024** using a dynamic Calendar Table
- Track critical KPIs: **patient volume**, **average wait time**, and **satisfaction scores**
- Visualize patient demographics, admission status, and departmental referral patterns
- Surface actionable insights for hospital management through a clean, interactive dashboard

---

## 🖥️ Final Dashboard

![Dashboard Preview](Hospital%20Dashboard%20Final.png)

> The dashboard includes interactive month/year slicers, KPI cards with sparklines, donut charts, column charts, and a horizontal bar chart — all driven by the Power Pivot data model.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Excel** | Core platform for the entire project |
| **Power Query (M Language)** | Data import, cleaning, and Calendar Table creation |
| **Power Pivot** | Data modeling — star schema with relationships |
| **DAX** | Calculated columns for age grouping & attendance status |
| **PivotTables & PivotCharts** | Data aggregation and chart generation |
| **Slicers (Month / Year)** | Interactive filtering on the dashboard |
| **Sparklines** | Inline trend visualization for KPI cards |

---

## 📊 KPIs Tracked

| KPI | Description |
|-----|-------------|
| **Number of Patients** | Total daily ER patient count with area sparkline for trend detection |
| **Average Wait Time (Min)** | Mean time patients wait before seeing a medical professional |
| **Patient Satisfaction Score** | Average daily satisfaction rating to assess service quality |

---

## 📈 Dashboard Visualizations

1. **Patient Admission Status** — Table with percentage bars showing admitted vs. not admitted patients
2. **Patient Age Distribution** — Column chart grouping patients across 7 age bands (0–4 through 70–79)
3. **Timeliness (30-Minute Target)** — Donut chart showing % of patients attended within vs. beyond 30 minutes
4. **Gender Analysis** — Donut chart displaying patient count by gender
5. **Department Referrals** — Horizontal bar chart ranking departments by number of patient referrals received

---

## 🔄 Project Workflow

```
Business Requirement Gathering
        ↓
Understanding of Data
        ↓
Data Connection — Import via Power Query
        ↓
Data Cleaning & Quality Check (Power Query)
        ↓
Calendar Table Creation (Power Query)
        ↓
Data Modeling — Power Pivot (Star Schema)
        ↓
DAX Calculated Columns
        ↓
PivotTable Creation & Dashboard Layout
        ↓
Charts Development & Formatting
        ↓
Dashboard / Report Development
        ↓
Insights Generation
```

---

## 🧮 DAX Formulas Used

### Age Group Classification
```dax
=IF([Patient Age]>=70,"70-79",
  IF([Patient Age]>=60,"60-69",
    IF([Patient Age]>=45,"45-59",
      IF([Patient Age]>=30,"30-44",
        IF([Patient Age]>=15,"15-29",
          IF([Patient Age]>=5,"05-14","0-4"))))))
```

### Patient Attendance Status (30-Minute Benchmark)
```dax
=IF([Patient Waittime]<30, "Within Time", "Delay")
```

---

## 📅 Calendar Table Formula (Power Query M)

```m
= List.Dates(#date(2023,01,01), 731, #duration(1,0,0,0))
```
> Generates a continuous date series from **January 1, 2023 to December 31, 2024** (731 days), enabling full time-intelligence filtering.

---

## 💡 Key Insights

- 🔵 **Working-age adults (30–44)** account for the highest ER visit volume, suggesting workplace-related incidents or limited access to primary care.
- 🔴 **39% of patients** wait beyond the 30-minute target — signaling a need for triage optimization or additional staffing.
- 🟠 **Over 50% of patients** require no departmental referral, indicating a high load of minor cases better suited for urgent care facilities.
- 🟢 **Near-equal gender split** (237F vs. 227M) indicates demographically balanced ER utilization.
- 🏥 **General Practice (91)** and **Orthopedics (67)** are the top referral destinations and should be assessed for capacity.

---

## 📁 Repository Structure

```
hospital-er-dashboard/
│
├── Hospital_ER_Dashboard.xlsx          # Main Excel dashboard file
├── dashboard-preview.png               # Screenshot of the final dashboard
├── Hospital_ER_Dashboard_Project_Description.pdf   # Full project documentation
├── README.md                           # Project overview (this file)
└── data/
    └── hospital_er_raw_data.csv        # Raw source data (if shareable)
```

---

## 🚀 How to Use

1. **Clone or download** this repository
2. Open `Hospital_ER_Dashboard.xlsx` in **Microsoft Excel (2016 or later)** with Power Query and Power Pivot enabled
3. Use the **Year slicer** (2023/2024) to toggle between annual views
4. Use the **Month slicer** (Jan–Dec) to drill into any specific month
5. All charts and KPI cards will update dynamically based on your selections
6. To refresh with new data, update the source file path in Power Query and click **Refresh All**

> ⚠️ Requires Microsoft Excel with Power Query and Power Pivot add-ins enabled (available in Excel 2016+ for Windows and Microsoft 365).

---

## 📚 Skills Demonstrated

- ✅ Power Query — data import, multi-step transformation, M language
- ✅ Power Pivot — star schema data modeling and relationship management
- ✅ DAX — conditional calculated columns for business logic
- ✅ Dashboard design — layout planning, visual hierarchy, slicer-driven interactivity
- ✅ Data storytelling — translating operational data into actionable insights
- ✅ Business requirement analysis — translating stakeholder needs into analytics deliverables

---

## 👨‍💻 Author

**[Ankit Kumar]**
Data Analyst | Excel & Power BI Enthusiast

---

## 📄 License

This project is for educational and portfolio demonstration purposes. Data used is fictional/anonymized.

---

⭐ **If you found this project helpful, please consider giving it a star!**
