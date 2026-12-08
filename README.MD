# Indian Data Job Market Analysis — Python & EDA

Exploratory data analysis of data job postings in India using **Python**, **Pandas**, **Matplotlib**, and **Seaborn** on the `lukebarousse/data_jobs` dataset (`data_jobs` Hugging Face dataset).

## 📌 Project Overview

This project analyzes demand patterns, hiring locations, top employers, role requirements, and monthly skill trends across data roles in India, with a focused deep dive into **Data Analyst** openings.

### Key Findings at a Glance
- **Top Hiring Hubs:** Among the top 11 locations in India for Data Analyst postings, **India** (broad/unspecified city) accounts for ~37% of openings, followed by **Hyderabad** (~23%), **Anywhere / Remote** (~19%), and **Bengaluru** (~6%), alongside major hubs like Mumbai, Pune, Gurugram, and Chennai.
- **Role Requirements & Work Mode:** **64.3%** of Data Analyst postings in India do not explicitly mention a degree requirement (`False`), **17.2%** advertise work-from-home/remote options, and **100.0%** in this filtered slice show `False` for health insurance mentions.
- **Top Hiring Organizations:** **SAZ India**, **S&P Global**, **Confidential** listings, **Prometrics Solutions**, and **PepsiCo** lead Data Analyst posting volume in the top-11 employer breakdown.
- **Most In-Demand Data Analyst Skills:** **SQL** leads in **52%** of Data Analyst postings (30% share of top-5 skill mentions), followed by **Python** (36%), **Excel** (35%), **Tableau** (27%), and **Power BI** (21%)—contrasting with cloud/big-data stacks for Data Engineers and Python/SQL/R for Data Scientists.
- **Seasonal Skill Trends:** SQL remains the #1 skill year-round (~48%–56% of monthly postings), while Power BI shows noticeable upward momentum from ~15.5% in January to ~25% by December.

---

## 🛠️ Tech Stack & Workflow

- **Data Manipulation:** `pandas`, `ast` (parsing stringified skill lists), `datasets` (Hugging Face `lukebarousse/data_jobs`)
- **Visualization:** `matplotlib`, `seaborn`

### Workflow Steps
1. **Load & Clean:** Imported the dataset, converted `job_posted_date` to `datetime`, and parsed `job_skills` strings into Python lists.
2. **Filter & Segment:** Isolated Indian job postings (`job_country == 'India'`) and sliced **Data Analyst** roles (`job_title_short == 'Data Analyst'`).
3. **Aggregate & Normalize:** Computed location shares, company posting counts, role-level skill penetration (`skill_count / jobs_total`), proportional skill share, and monthly skill demand (`pivot_table` + `div`).
4. **Visualize:** Built multi-panel and trend charts with direct data labels and clean formatting.

---

## 📊 Visual Highlights

| Visual | What It Shows |
| --- | --- |
| **Locations with Most Job Openings** | Percentage share across top 11 Indian locations/remote tags for Data Analysts |
| **Role Attributes (Degree, WFH, Health Insurance)** | Side-by-side breakdown of degree mentions, remote/WFH availability, and health insurance flags |
| **Companies With Most Job Openings** | Top 11 hiring organizations by Data Analyst job posting count |
| **Top Technical Skills (Top 3 Data Roles)** | Skill prevalence (% of postings) and proportional share across Data Analyst, Data Engineer, and Data Scientist roles in India |
| **Trend of Top Skills Over the Months** | Monthly trajectory (Jan–Dec) of top 5 Data Analyst skills in India |

---

## 📁 Repository Structure

```text
├── notebooks_or_scripts/   # EDA scripts / Jupyter notebooks
├── img/                    # Exported chart images
└── README.md