# 🎓 Student Performance Analytics & Interactive Tableau Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning%20%26%20EDA-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)

An end-to-end data analytics and Business Intelligence (BI) project evaluating prior academic scores, study habits, extracurricular participation, and interactive Tableau dashboard architecture for student **Performance Index** (**n = 9,873** validated records).

---

## 🔗 Project Links & Quick Access

* 📊 **Interactive Tableau Public Dashboard:** [`View Live Dashboard on Tableau Public`]([https://public.tableau.com/](https://public.tableau.com/views/StudentPerformanceAnalytics_17976894154230/Student-Performance-Analytics?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))
* 📓 **Jupyter Notebook (Preprocessing & EDA):** [`Student_Performance_Analysis.ipynb`](./notebooks/Student_Performance_Analysis.ipynb)
* 📄 **Full Executive Report (PDF):** [`Student_Performance_Analytics_Report.pdf`](./reports/Student_Performance_Analytics_Report.pdf)
* 📂 **Raw Dataset:** [`Student_Performance.csv`](./data/Student_Performance.csv)
* 📂 **Cleaned Dataset:** [`Student_Performance_Cleaned.csv`](./data/Student_Performance_Cleaned.csv)

---

## 📌 Executive Summary & Business Questions

From **10,000 raw records**, deduplication removed **127 exact duplicates (1.27%)**, leaving **9,873 clean records** across **7 columns** with zero missing or negative values. **Previous Scores** exhibit the strongest linear correlation with `Performance Index` (**r = 0.9151**), followed by **Hours Studied** (**r = 0.3753**), whereas **Sleep Hours** (**r = 0.0504**) and **Sample Question Papers Practiced** (**r = 0.0434**) are weakly correlated. **Extracurricular Activities** (`Yes` vs. `No`) show only a **+1.00-point** mean difference (**55.72** vs. **54.72**) with an identical median (**55.0**).

Because `Student ID` is synthetic and the dataset lacks longitudinal timestamps or experimental controls, all findings are **associative** rather than causal.

### Core Business Questions
1. **Baseline & Study Drivers:** To what extent do prior scores (`Previous Scores`) and study intensity (`Hours Studied`) explain variation in `Performance Index`?
2. **Segment Profiling:** How do student characteristics differ across **Low (<40)**, **Medium (40-70)**, and **High (>70)** performance segments to prioritize academic support?
3. **Extracurricular Impact:** Is participation in extracurricular activities associated with lower or higher aggregate performance?

---

## 🗂️ Data Understanding & Preprocessing Pipeline

The initial dataset (`Student_Performance.csv`) was enriched with a synthetic `Student ID` (`STU-00001` to `STU-10000`), yielding **10,000 rows** and **7 columns** (**4 integers**, **1 float**, **2 strings**).

| Column Name | Dtype | Role | Raw Summary / Audit Finding | Remediation Strategy |
| :--- | :--- | :--- | :--- | :--- |
| `Student ID` | `object` | Identifier | Synthetic unique IDs (`STU-00001`–`STU-10000`) | Retained as unique record key (**9,873** post-dedup) |
| `Hours Studied` | `int64` | Predictor | Mean **4.99**, median **5.0**, SD **2.59**, range **1–9** | Validated; no missing or negative values |
| `Previous Scores` | `int64` | Predictor | Mean **69.45**, median **69.0**, SD **17.34**, range **40–99** | Validated; post-clean mean **69.44** (SD **17.33**) |
| `Extracurricular Activities` | `object` | Predictor | `No`: **5,052 (50.52%)**, `Yes`: **4,948 (49.48%)** | Validated; post-clean `No`: **4,986**, `Yes`: **4,887** |
| `Sleep Hours` | `int64` | Predictor | Mean **6.53**, median **7.0**, SD **1.70**, range **4–9** | Validated; no missing or negative values |
| `Sample Question Papers Practiced` | `int64` | Predictor | Mean **4.58**, median **5.0**, SD **2.87**, range **0–9** | Validated; no missing or negative values |
| `Performance Index` | `float64` | Target | Mean **55.22**, median **55.0**, SD **19.21**, range **10.0–100.0** | Validated; **127** exact duplicates removed (`keep='first'`) |

### Key Preprocessing Highlights
* **Deduplication & Validation:** Removed **127 exact duplicate rows**, exporting `Student_Performance_Cleaned.csv` (**9,873 rows × 7 columns**) with **0 missing values** and **0 duplicates**.
* **Distribution Stability:** `Performance Index` remained at mean **55.22** and median **55.0** (SD **19.21**).

---

## 🔍 Key EDA Findings

* **Hours Studied & Performance:** Mean `Performance Index` rises from **43.98** (median **44.0**, *n* = 1,133) at **1 study hour** to **65.81** (median **65.0**, *n* = 1,099) at **9 study hours** (**+21.83 points**), with within-group SD between **17.49** and **18.15**.
* **Extracurricular Participation:** Students with `Yes` (*n* = 4,887) average **55.72** (SD **19.26**) versus **54.72** (SD **19.15**) for `No` (*n* = 4,986), both with a median of **55.0**.
* **Linear Correlations with `Performance Index`:** `Previous Scores` (**r = 0.9151**), `Hours Studied` (**r = 0.3753**), `Sleep Hours` (**r = 0.0504**), and `Sample Question Papers Practiced` (**r = 0.0434**).

### Performance Segmentation (`n = 9,873`)

| Segment | Students | Share | Mean / Med Perf. | Hours (Mean/Med) | Prev. Scores | Sleep / Papers |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Low (<40)** | 2,530 | 25.63% | 30.70 / 32.0 | 3.78 / 3.0 | 49.13 | 6.42 / 4.46 |
| **Medium (40-70)** | 4,875 | 49.38% | 55.36 / 55.0 | 5.01 / 5.0 | 69.51 | 6.54 / 4.57 |
| **High (>70)** | 2,468 | 25.00% | 80.06 / 79.0 | 6.21 / 7.0 | 90.13 | 6.63 / 4.73 |

---

## 📊 Tableau Dashboard Preview & Architecture

![Student Performance Analytics Dashboard](./assets/dashboard_overview.png)

### Dashboard Design Features
* **KPI Cards:** `55,22` Average Performance Score, `69,44` Average Previous Score, `5 hours` Average Hours Studied, and `9.873` Total Students.
* **Core Visuals & Filters:** Scatter/trend plot of `Previous Scores` vs. `Performance Index`, segment study-hour bar chart (**+2.43 hours** High vs. Low), study-hour line chart (**43,98** to **65,81**), extracurricular comparison (**54,72** vs. **55,72**), and cross-filters for **Performance Segment** and **Extracurricular Activities**.
* **Audit Note:** The workbook (`Interactive Dashboard Student Performance.twb` / packaged Hyper extract) was not line-audited from raw XML in this report.

---

## 💡 Actionable Operational / Business Recommendations

1. **Baseline-Driven Intervention Triage:** Prioritize remediation and mentoring for **Low (<40)** students (**2,530 students**, **25.63%**, mean `Previous Scores` **49.13**) and bridge coaching for **Medium (40-70)** students approaching **70**.
2. **Targeted Study-Hour Progression:** Encourage structured study-time increases (e.g., from **≤3 hours** to **5–7 hours**), aligning with higher average `Performance Index` across study tiers.
3. **Audit Practice Quality & Sleep Balance:** Given weak linear correlations for `Sample Question Papers Practiced` (**r = 0.0434**) and `Sleep Hours` (**r = 0.0504**), review question-bank quality, exam pacing, and extracurricular workload boundaries.

---

## 📁 Repository Structure

```text
├── assets/
│   └── dashboard_overview.png
├── data/
│   ├── Student_Performance.csv
│   └── Student_Performance_Cleaned.csv
├── notebooks/
│   └── Student_Performance_Analysis.ipynb
├── reports/
│   └── Student_Performance_Analytics_Report.pdf
└── README.md
