# Healthcare-Dataset.
This is a cleaned healthcare dataset containing 49,903 hospital admission records across 17 columns. Each row represents a single patient admission, and the data appears to span several years (roughly 2019 to 2024). The file has already been through a cleaning and enrichment process, with derived fields such as Age Group and Length of Stay added.
#  Healthcare Analytics Dashboard (Power BI)

An end-to-end analysis of **49,903 hospital admissions** (May 2019 – May 2024), cleaned in Excel and visualised in an interactive **Power BI** dashboard. The project explores patient volume, billing, admission patterns, clinical test outcomes and insurance coverage.

![Healthcare Dashboard](images/dashboard.png)

---

## Table of Contents
1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Data Cleaning & Preparation](#-data-cleaning--preparation)
5. [Dashboard Features](#-dashboard-features)
6. [Key Metrics](#-key-metrics)
7. [Detailed Findings](#-detailed-findings)
8. [Insights & Recommendations](#-insights--recommendations)
9. [Limitations](#-limitations)
10. [Tools & Skills](#-tools--skills)
11. [Repository Structure](#-repository-structure)
12. [How to Use](#-how-to-use)
13. [Author:)

---

## Project Overview
Hospital administrators need a quick, reliable view of who is being admitted, why, how long they stay and what it costs. This project turns a raw patient-admissions file into a single-page dashboard that answers those questions and lets users slice the data by **admission date, admission type, gender and insurance provider**.

##![Healthcare Dashboard](images/dashboard.png)
<img src="./overview.png" alt="Healthcare-Dataset" width="100%">
## Business Questions
- How many patients are admitted, and how has volume changed over time?
- What is the total and average billing, and which insurers account for the most revenue?
- How are admissions split between Elective, Urgent and Emergency?
- Which medical conditions are most common, and what do their test results look like?
- How long do patients stay on average?

## Dataset
| Item | Detail |
|---|---|
| File | `CLEAN_1.xlsx` (sheet: `CLEAN`) |
| Rows × Columns | 49,903 × 17 |
| Period covered | 8 May 2019 – 7 May 2024 |
| Granularity | One row per admission |

**Columns:** Name, Age, Age Group, Gender, Blood Type, Medical Condition, Date of Admission, Doctor, Hospital, Insurance Provider, Billing Amount, Room Number, Admission Type, Discharge Date, Medication, Test Results, Length of Stay.

**Scale of the data:** 40,167 unique patient names · 38,062 unique hospital names · 40,276 unique doctor names · patient ages 18–85 (mean 51.6).

## Data Cleaning & Preparation
The workbook was cleaned before modelling. The final file passes these checks:
- No missing values in any of the 17 columns
- No duplicate rows
- No negative billing amounts (range 9.24 – 52,764.28)
- Correct data types (dates as dates, billing as numeric)
- Derived fields added: **Age Group** (18-35, 36-50, 51-65, 65+) and **Length of Stay** (Discharge Date − Date of Admission, 1–30 days)

## Dashboard Features
| Visual | Purpose |
|---|---|
| KPI cards | Total Patients, Total Billing, Avg Billing per Patient, Avg Length of Stay |
| Bar chart – Billing by Insurance Provider | Compare revenue across payers |
| Donut chart – Patients by Admission Type | Elective vs Urgent vs Emergency mix |
| Stacked bar – Condition × Test Result | Normal / Abnormal / Inconclusive share per condition |
| Bar chart – Patients by Medical Condition | Condition prevalence |
| Table – Billing by Hospital | Drill-down on hospital billing |
| Line chart – Patients by Year | Trend over time |
| Slicers | Date of Admission, Admission Type, Gender, Insurance Provider |

## Key Metrics
| Metric | Value |
|---|---|
| Total patients (admissions) | **49,903 (~50K)** |
| Total billing | **1,277,798,965 (~1.28bn)** |
| Average billing per patient | **25,606** (median 25,593) |
| Average length of stay | **15.50 days** (range 1–30) |

## Detailed Findings

### 1. Billing by insurance provider
| Provider | Patients | Total Billing | Avg Bill |
|---|---|---|---|
| Medicare | 10,038 | 257.75M | 25,678 |
| Cigna | 10,069 | 257.64M | 25,588 |
| Blue Cross | 9,987 | 256.54M | 25,688 |
| United Healthcare | 9,984 | 254.19M | 25,459 |
| Aetna | 9,825 | 251.67M | 25,616 |

Medicare is the largest payer by billing, but the gap between highest and lowest provider is only ~2.4%, so revenue is evenly spread across insurers.

### 2. Admission type
| Type | Patients | Share | Avg Stay |
|---|---|---|---|
| Elective | 16,795 | 33.7% | 15.51 |
| Urgent | 16,748 | 33.6% | 15.39 |
| Emergency | 16,360 | 32.8% | 15.60 |

Emergency admissions have the slightly longest average stay, but all three types are almost identical in volume and cost.

### 3. Medical conditions
| Condition | Patients | Total Billing | Avg Bill |
|---|---|---|---|
| Arthritis | 8,430 | 215.08M | 25,514 |
| Diabetes | 8,366 | 215.09M | 25,710 |
| Cancer | 8,277 | 209.27M | 25,284 |
| Obesity | 8,275 | 213.81M | 25,838 |
| Hypertension | 8,301 | 212.09M | 25,550 |
| Asthma | 8,254 | 212.44M | 25,738 |

Arthritis is the most common condition; Obesity has the highest average bill; Cancer the lowest.

### 4. Test results
Overall split: **Abnormal 33.5% (16,736) · Normal 33.4% (16,660) · Inconclusive 33.1% (16,507)**. Arthritis has the most abnormal results (2,905), while Asthma has the most normal results (2,851).

### 5. Demographics
- **Gender:** Female 24,956 vs Male 24,947: a near-perfect split.
- **Age group:** 65+ is the largest group (14,649 patients, 29%, and 374M in billing), followed by 18-35 (13,041).
- Average bill is ~25.5–25.7K across every age group, so age drives *volume*, not *cost per patient*.

### 6. Trend over time
| Year | Patients | Billing |
|---|---|---|
| 2019* | 6,616 | 170.6M |
| 2020 | 10,142 | 258.3M |
| 2021 | 9,864 | 253.4M |
| 2022 | 9,914 | 253.6M |
| 2023 | 9,913 | 254.0M |
| 2024* | 3,454 | 87.9M |

\*The dashboard's sharp drop at 2024 and the lower 2019 start are **data-coverage effects, not real declines**: 2019 begins in May and 2024 ends on 7 May. Full years (2020–2023) are stable at roughly 9,900–10,100 admissions.

## Insights & Recommendations
1. **Demand is stable.** ~10K admissions per year from 2020 to 2023 supports steady capacity planning.
2. **Revenue is diversified.** No insurer dominates (each is 19.7%–20.2% of billing), which lowers payer-concentration risk.
3. **Older patients drive volume.** The 65+ group is the biggest segment; geriatric services deserve resource priority.
4. **One-third of results are inconclusive.** A consistent ~33% inconclusive rate across all conditions is worth investigating for repeat-testing costs and diagnostic turnaround.
5. **Long stays (avg 15.5 days)** are a lever: even a 1-day reduction across ~50K admissions would free a large number of bed-days.
6. **Interpret the 2024 dip carefully** and always filter to full years when reporting trends.

## Limitations
- Distributions across gender, condition, admission type, insurer and test result are **almost perfectly uniform**, which suggests the dataset is likely **synthetic or simulated**. Findings show the analysis method rather than real-world clinical conclusions.
- Hospital and doctor names are almost all unique (≈38K hospitals), so hospital-level comparisons are not statistically meaningful.
- Currency is not stated in the source data, so billing is shown as plain numbers.
- No cost-vs-outcome or readmission data, so quality of care cannot be assessed.

## Tools & Skills
**Microsoft Excel** (data cleaning) · **Power BI** (modelling, DAX measures, dashboard design) · **Python / pandas** (validation of figures) · Data storytelling & KPI design.

## Repository Structure
```
healthcare-dashboard/
├── README.md
├── data/
│   └── CLEAN_1.xlsx
├── dashboard/
│   └── healthcare_dashboard.pbix   # add your Power BI file here
└── images/
    └── dashboard.png
```

## How to Use
1. Clone the repo: `git clone https://github.com/<your-username>/healthcare-dashboard.git`
2. Open `dashboard/healthcare_dashboard.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to `data/CLEAN_1.xlsx`.
4. Use the slicers (Date of Admission, Admission Type, Gender, Insurance Provider) to explore.

## Author
**(Name:Osunwa Justin Izuchukwu)** · [Email:Osunwajustin99@gmail.com)
 If you found this project useful, consider giving it a star!

