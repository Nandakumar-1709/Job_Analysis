# Data Job Market & Salary Analysis — Python & EDA

Exploratory data analysis of data job postings in India using **Python**, **Pandas**, **Matplotlib**, and **Seaborn** on the `lukebarousse/data_jobs` dataset (`data_jobs` Hugging Face dataset).

## 📌 Project Overview

This project investigates Data Analyst hiring demand across **India** (locations, top employers, degree/remote requirements, role-specific skill penetration, and monthly skill trends) alongside **compensation benchmarks** across Indian data roles and Data Analyst skills.

### Key Findings at a Glance
- **Top Hiring Hubs:** Among the top 11 locations in India for Data Analyst postings, broad **India** listings account for ~37% of openings, followed by **Hyderabad** (~23%), **Anywhere / Remote** (~19%), and **Bengaluru** (~6%), ahead of Mumbai, Pune, Gurugram, and Chennai.
- **Role Requirements & Work Mode:** **64.3%** of Data Analyst postings in India do not explicitly mention a degree requirement (`False`), **17.2%** offer work-from-home/remote options, and **100.0%** in this subset lack explicit health insurance tags.
- **Top Hiring Organizations:** **SAZ India**, **S&P Global**, **Confidential** listings, **Prometrics Solutions**, and **PepsiCo** lead Data Analyst posting volume in the top-11 employer breakdown.
- **Most In-Demand Data Analyst Skills:** **SQL** appears in **52%** of Data Analyst postings (30% of top-5 skill mentions), followed by **Python** (36%), **Excel** (35%), **Tableau** (27%), and **Power BI** (21%).
- **Monthly Skill Trajectory:** SQL remains the #1 skill year-round (~48%–56% of monthly postings), while Power BI rises from ~15.5% in January to ~25% by December.
- **Salary Distribution by Role (India):** Median annual salaries (USD-normalized in the dataset) vary across top roles—with **Senior Data Engineer** around ~$148K, **Data Scientist** around ~$125K, **Data Engineer** around ~$100K, **Data Analyst** around ~$100K (with a narrower spread), **Machine Learning Engineer** spanning roughly ~$80K–$165K IQR, and **Software Engineer** lower around ~$65K–$78K.
- **Popular Data Analyst Skills Compensation (India):** Among the most frequently listed Data Analyst skills, **Spark** and **Power BI** lead around ~$111K median, followed by **Tableau** (~$108K), **Excel** (~$99K), **SQL** (~$96K), **Python** (~$96K), **Azure** (~$94K), and **R / AWS / Oracle** (~$79K).
- **Top Paying Skills Note (Sample Size Limitation):** In the Indian Data Analyst salary subset, relatively few postings include non-null `salary_year_avg` values. Because several niche skills appear in only a small number of postings with similar or identical salaries, the **Top Paying Skills** ranking looks nearly flat/tied across the top 10—so it should be interpreted cautiously due to limited sample size.

---

## 🛠️ Tech Stack & Workflow

- **Data Manipulation:** `pandas`, `ast` (parsing stringified skill lists), `datasets` (Hugging Face `lukebarousse/data_jobs`)
- **Visualization:** `matplotlib`, `seaborn`

### Workflow Steps
1. **Load & Clean:** Imported `lukebarousse/data_jobs`, converted `job_posted_date` to `datetime`, and parsed stringified `job_skills` into Python lists.
2. **Market Demand & Trend Analysis:** Filtered Indian postings (`job_country == 'India'`) to analyze top hiring locations, employers, degree/remote attributes, skill prevalence across top data roles, and month-over-month skill trends (`pivot_table` + `div`).
3. **Salary & Skill Analysis:** Filtered non-null `salary_year_avg` records for India to compare role-level salary distributions via boxplots and inspect median salaries across top-paying and most popular Data Analyst skills.

---

## 📊 Visual Highlights

| Visual | What It Shows |
| --- | --- |
| **Locations with Most Job Openings** | Percentage share across top 11 Indian locations/remote tags for Data Analysts |
| **Role Attributes (Degree, WFH, Health Insurance)** | Breakdown of degree mentions, remote/WFH availability, and health insurance flags |
| **Companies With Most Job Openings** | Top 11 hiring organizations by Data Analyst job posting count |
| **Top Technical Skills (Top 3 Data Roles)** | Skill prevalence (% of postings) and proportional share across Data Analyst, Data Engineer, and Data Scientist roles |
| **Trend of Top Skills Over the Months** | Monthly trajectory (Jan–Dec) of top 5 Data Analyst skills |
| **Salary Distribution Of Jobs In India** | Boxplot comparison of median salaries, spread, and outliers across top 6 roles |
| **Top Paying vs. Most Popular Skills** | Median annual salary comparison across top-paying and top-demanded Data Analyst skills (note: top-paying bars reflect low sample counts in India) |
```[cite: 12, 13]
