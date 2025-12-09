# Telco Customer Churn Dashboard (Tableau)

This project analyzes customer churn for a telecommunications provider and presents the results in an interactive **Tableau dashboard**. It’s designed for business leaders who need to quickly see:

- How many customers are churning
- When they tend to churn (tenure)
- Which demographics and services are associated with higher or lower churn
- Where to focus retention efforts

The repo includes the Tableau workbook, cleaned data, and a written report.

---

## Objectives

- Quantify overall churn and churn by key segments  
- Understand churn behavior across **tenure, monthly charges, demographics, and services**  
- Identify high-risk segments and “sticky” services that keep customers longer  
- Provide an executive-friendly dashboard that supports **self-service exploration**

---

## Data

The analysis uses the common **Telco Customer Churn** dataset:

- `WA_Fn-UseC_-Telco-Customer-Churn.csv` – original dataset  
- `churn_clean.csv` – cleaned/combined dataset used in the final dashboard  

Key fields include:

- `Churn` (Yes/No)  
- `tenure` (months with company)  
- `MonthlyCharges`, `TotalCharges`  
- Service subscriptions (Internet, StreamingTV, OnlineSecurity, TechSupport, etc.)  
- Contract type, payment method  
- Demographic fields including `SeniorCitizen` and presence of children

---

## Dashboard Views

The main Tableau workbook is:

- `churn.twb` – primary dashboard  
- `tenureChurn.twb` – focused view on churn vs. tenure  

### 1. Churn Overview

- Overall churn rate  
- Distribution of churn vs. non-churned customers  
- High-level KPIs (e.g., churn %, average monthly charge)

### 2. Churn by Tenure

Line/column view that plots churn across tenure (months):

- Shows **higher churn in the first 3–5 months**, then a decline and stabilization
- Supports decisions around **onboarding and early-stage retention programs**

### 3. Churn by Services & Demographics

Bar/stacked bar views:

- Churn by service bundles (Streaming TV, Tech Support, etc.)  
- Churn by segments like senior citizen vs. non-senior, households with/without children

Key insight: customers with **value-add services** tend to churn less, indicating those services act as **retention levers**.

### 4. Filters & Interactivity

- **Gender filter** to compare churn between male and female customers  
- **Monthly Charge** and **Tenure** sliders to focus on:
  - High-value customers
  - Early, mid, or long-tenure cohorts

The dashboard is built with a **colorblind-friendly palette** and tooltips/labels so users don’t rely on color alone.

---

## Repository Structure

```text
.
├── churn.twb                  # Main Tableau workbook
├── tenureChurn.twb            # Tenure-focused workbook
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── churn_clean.csv            # Cleaned/engineered dataset
├── D210Dashboard.png          # Screenshot of the main dashboard
├── REPORT.md or REPORT.pdf    # Written analysis & recommendations
└── README.md                  # This file

---

##How to Use

### 1. Open the data

- Place the CSVs in a convenient local folder.

### 2. Open Tableau workbook

- Open churn.twb in Tableau Desktop (or Tableau Public if you export as .twbx).

- If prompted, relink the data source to the local CSV.

### 3. Explore the dashboard

- Use the filters (gender, tenure, monthly charge) to slice churn by segment.

- Hover over marks to see detailed tooltips and counts.

---

## What This Project Demonstrates

- Building an executive-facing churn dashboard in Tableau

- Cleaning and combining tabular data for BI/analytics

- Visual storytelling around churn, tenure, and service bundles

- Designing accessible, interactive dashboards for both analysts and non-technical leaders

- Turning data into clear retention recommendations (early-tenure focus, sticky-service bundles, segment-specific offers)

This project complements my AI/LLM work by showing I can also deliver practical analytics and business dashboards, not just models and code.