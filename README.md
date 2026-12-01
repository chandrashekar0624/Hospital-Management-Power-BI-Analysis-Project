# 🏥 Hospital Management Power BI Analysis Project

An end-to-end **Power BI** project that analyzes hospital operations across revenue, patients, appointments, treatments and doctor performance. The 3-page interactive dashboard helps hospital management track financial performance, understand patient behavior, and evaluate doctors and departments.

---

## 📌 Project Overview

Hospitals generate large amounts of data every day, but it is often spread across different tables. This project combines patient, doctor, appointment, treatment and billing data into one data model and presents the insights in an interactive Power BI dashboard.

**Key questions answered:**
- How much revenue is the hospital generating, and how is it trending over time?
- Which departments, cities, treatments and age groups bring in the most revenue?
- Who are the patients: their gender, insurance providers, and new vs. returning split?
- Which doctors and specialties perform best?
- How do appointments vary across months, years and departments?

---

## 📂 Repository Structure

```
Hospital-Management-Power-BI-Analysis-Project/
│
├── Dashboard/
│   ├── Report_Exexutive.png
│   ├── Report_Patient Analysis.png
│   └── Report_Doctor insights.png
│
├── Hospital Analysis power bi project.pbix
├── Hospital_Analytics_Dataset_Original.xlsx
└── README.md
```

---

## 🗃️ Dataset Description

The dataset (`Hospital_Analytics_Dataset_Original.xlsx`) contains **5 tables**:

| Table | Records | Description |
|-------|---------|-------------|
| **Patients** | 8,000 | Patient ID, name, age, gender, date of birth, city, contact details, registration date, insurance provider, policy number |
| **Doctors** | 200 | Doctor ID, name, department, specialty, years of experience, contact details |
| **Appointments** | 25,000 | Appointment ID, patient, doctor, appointment date, reason for visit, status (Completed / Cancelled / No-show) |
| **Treatments** | 18,000 | Treatment ID, patient, doctor, treatment type, treatment date, treatment cost |
| **Billing** | 25,000 | Bill ID, patient, treatment, amount, billing date, payment method, payment status |

---

## 📊 Dashboard Pages

### 1️⃣ Executive Revenue Insights
Gives management a high-level view of financial performance.

- **KPIs:** Total Revenue, Total Patients, Total Treatments, Total Appointments, Revenue YoY %, Revenue MoM %
- **Visuals:** Department-wise Revenue, Revenue Trend (quarterly), City-wise Revenue, Age Group-wise Revenue, Revenue by Treatment Type, Year-wise Appointments
- **Slicers:** Department, City

![Executive Dashboard](Dashboard/Report_Exexutive.png)

### 2️⃣ Patient Analysis
Focuses on patient demographics and visit behavior.

- **KPIs:** Average Visit per Patient, Returning Patients %
- **Visuals:** Gender Distribution, Insurance Provider Distribution, Patient Type vs Appointments, Patient Visit Distribution (One-time / Occasional / Regular / Frequent), Reason for Visit vs Patient Type, Age Group vs Patients & Revenue
- **Slicer:** Gender

![Patient Analysis Dashboard](Dashboard/Report_Patient%20Analysis.png)

### 3️⃣ Doctor Performance Insights
Evaluates doctors, specialties and departments.

- **KPIs:** Revenue per Doctor
- **Visuals:** Returning Patients by Department, Monthly Appointment Trend, Top 10 Doctors by Revenue, Age Group-wise Appointments, Doctor Specialty-wise Revenue, Department-wise Appointments
- **Slicers:** Department, City

![Doctor Insights Dashboard](Dashboard/Report_Doctor%20insights.png)

---

## 🔍 Key Insights

- 💰 The hospital generated a total revenue of **~63.21M** from **8K patients**, **18K treatments** and **25K appointments**.
- 🏆 **Orthopedics** is the top revenue-generating department (**~11.8M**), followed by Dermatology and Neurology. Cardiology and ENT generate the least.
- 🌆 Revenue is spread fairly evenly across cities, with **Phoenix (~8.38M)** and **Miami (~8.22M)** at the top.
- 👥 **Adults and Young Adults** contribute the most revenue by age group, while the **Elderly** group contributes the least.
- 🔁 About **81.7%** of patients are **returning patients**, with an average of **3.13 visits per patient**.
- ⚖️ Patient gender is almost evenly split (**Female ~4.01K, Male ~3.99K**), and insurance providers have a similar number of patients each.
- 📉 Appointments are highest in the first half of the year (peaking around March) and drop sharply after June.
- 👨‍⚕️ **Revenue per doctor is ~0.45M**, and the Top 10 doctors each generate roughly 0.9M–1.3M in revenue.

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop** – data modeling, DAX measures, interactive dashboards
- **Power Query** – data cleaning and transformation
- **Microsoft Excel** – source dataset
- **Data Modeling** – relationships between Patients, Doctors, Appointments, Treatments and Billing tables
- **Data Visualization** – KPI cards, slicers, treemaps, donut charts, funnel charts, line/area charts, bar charts, page navigation

---

## 🚀 How to Use This Project

1. Clone or download this repository.
2. Install **Power BI Desktop** (free) from Microsoft.
3. Open `Hospital Analysis power bi project.pbix`.
4. Use the slicers (Department, City, Gender) and page navigation buttons to explore the dashboard.
5. The raw data is available in `Hospital_Analytics_Dataset_Original.xlsx`.

> If the data source path shows an error, go to **Transform Data → Data Source Settings** and point it to the Excel file in your local folder.

---

## 👤 Author

**Chandra Shekar**
Aspiring Data Analyst | Power BI • SQL • Excel

---

⭐ If you found this project useful, consider giving it a star!
