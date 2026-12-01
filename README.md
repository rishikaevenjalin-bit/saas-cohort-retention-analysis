# 📉 SaaS Cohort & Retention Analysis

![SQL](https://img.shields.io/badge/SQL-DuckDB-FFF000?logo=duckdb&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Analysis of customer retention for a simulated SaaS company (500 accounts, 2023–2024), using **SQL (DuckDB)**, **Python** and **Tableau** to answer two business questions:

> **How well does the business retain customers over time, and why do they leave?**

### 🔗 [View the Live Interactive Dashboard (Tableau Public) →](https://public.tableau.com/app/profile/rishika.evenjalin/viz/SaaSCohortRetentionDashboard/SaaSCohortRetentionDashboard)

---

## 📊 Key Findings

**1. Most churn happens in the first year.**
Average cohort retention falls from **82% in month 0 to ~41% by month 12**, then levels off at **~33% by month 20**. The biggest retention risk is front-loaded, so onboarding and early engagement matter most.

**2. Enterprise customers who churn leave the soonest.**
Among churned accounts, Enterprise customers stayed an average of **2.8 months**, compared with **3.3 (Basic)** and **3.8 (Pro)**. That's a red flag, since Enterprise is typically the highest-value segment.

**3. There's no single cause of churn.**
Churn reasons are evenly spread: **missing features (18%), budget (18%), support (18%)**, then unknown, pricing and competitor (14–16% each). Reducing churn needs several fixes, not one.

**4. DevTools has the highest churn rate.**
DevTools accounts churn at **73.5%**, the highest of any industry, versus **66.7%** for HealthTech (the lowest). The spread between industries is fairly narrow, so industry is a weaker signal than tenure.

<p align="center">
  <img src="images/retention_curve.png" width="48%" alt="Retention curve">
  <img src="images/retention_by_plan.png" width="48%" alt="Retention by plan tier">
</p>
<p align="center">
  <img src="images/cohort_retention_heatmap.png" width="80%" alt="Cohort retention heatmap">
</p>

---

## 🔬 Methodology: Questioning the Data First

Before building any metrics, I tested whether the data could be trusted:

| Issue found | What I did instead |
|---|---|
| `signup_date` lagged real subscription activity by **up to 14 months** | Built cohorts from each account's **first subscription date** |
| The usage-event log was inconsistent with subscription windows in **~76% of records** | Used `churn_events`, a dedicated ground-truth table, to define true retention |
| Some accounts churned more than once | Used each account's **first** churn date as the point they left |

**How retention is calculated:** each account is assigned to a monthly cohort, a calendar of months is generated from its cohort month to December 2024, and the account counts as retained in every month before its first churn date. Retention % = retained accounts ÷ cohort size.

---

## 🛠️ Tools

**SQL (DuckDB)** for cohort building, retention and segmentation · **Python** (pandas, seaborn, matplotlib) for analysis and charts · **Jupyter Notebook** for the workflow · **Tableau Public** for the interactive dashboard

---

## 📁 Project Structure

```
saas-cohort-retention-analysis/
├── data/
│   ├── raw/                  # Original Kaggle CSVs (accounts, subscriptions, churn, usage, tickets)
│   └── processed/            # Cohort retention and account summary tables (Tableau inputs)
├── sql/
│   ├── 01_cohort_retention.sql
│   ├── 02_plan_tier_segmentation.sql
│   └── 03_account_summary_export.sql
├── notebooks/
│   └── 01_cohort_analysis.ipynb
├── images/                   # Charts used in this README
└── README.md
```

---

## 🚀 How to Reproduce

```bash
git clone https://github.com/rishikaevenjalin-bit/saas-cohort-retention-analysis.git
cd saas-cohort-retention-analysis
pip install duckdb pandas jupyter seaborn matplotlib
jupyter notebook notebooks/01_cohort_analysis.ipynb
```

Run the notebook top to bottom. It queries the raw CSVs directly with DuckDB and exports the processed tables used in Tableau.

---

## 💡 Recommendations

- **Invest in the first 90 days:** onboarding check-ins and early success milestones, since most churn is front-loaded
- **Give Enterprise accounts dedicated support early,** because they leave fastest once they decide to churn
- **Tackle churn on several fronts:** product gaps, pricing flexibility and support quality all contribute similarly

## ⚠️ Limitations

- **Simulated dataset:** patterns illustrate the method rather than a real company
- **Small later cohorts:** retention for long tenures relies on fewer accounts, so it's less certain
- **Correlation, not cause:** reason codes show what customers reported, not necessarily the root cause

---

## 📚 Data Source

[SaaS Subscription & Churn Analytics Dataset](https://www.kaggle.com/datasets/rivalytics/saas-subscription-and-churn-analytics-dataset) (Kaggle, simulated data)

## 👩‍💻 Author

**Rishika Evenjalin Silva**, final-year BSc (Hons) Data Science, London Metropolitan University

🌐 [Portfolio](https://rishikasilva.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/rishika-evenjalin-silva-9352ab320/) · 💻 [GitHub](https://github.com/rishikaevenjalin-bit)
