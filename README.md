# Remote Work Intelligence Dashboard 2020-2021

**An end-to-end data analytics project analyzing remote-work participation, employee preferences, productivity, barriers, time allocation, and employer support across the 2020 and 2021 surveys.**

[![Status](https://img.shields.io/badge/status-complete-success.svg)](#)
[![Data](https://img.shields.io/badge/records-3%2C019-blue.svg)](#dataset-summary)
[![Years](https://img.shields.io/badge/coverage-2020--2021-purple.svg)](#project-scope)
[![Tools](https://img.shields.io/badge/tools-Python%20%7C%20Power%20BI-orange.svg)](#technology-stack)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Executive Summary](#executive-summary)
- [Key Findings](#key-findings)
- [Dashboard Deliverable](#dashboard-deliverable)
- [Repository Structure](#repository-structure)
- [Dataset Summary](#dataset-summary)
- [Data Dictionary](#data-dictionary)
- [Analysis and Transformation Workflow](#analysis-and-transformation-workflow)
- [Technology Stack](#technology-stack)
- [How to Reproduce the Analysis](#how-to-reproduce-the-analysis)
- [Using the Power BI Report](#using-the-power-bi-report)
- [Deliverables](#deliverables)
- [Quality and Interpretation Notes](#quality-and-interpretation-notes)
- [Author](#author)

---

## Project Overview

This project evaluates how remote working changed during and after the peak of the COVID-19 disruption. It combines the 2020 and 2021 survey responses into a consistent analytical model and presents the resulting insights through:

- A reproducible Python/Jupyter cleaning and preparation workflow
- A standardized 3,019-record combined CSV
- Analytical summary tables for dashboard consumption
- A multi-page Power BI dashboard
- A concise written intelligence report

The analysis is organized around the following questions:

1. How did actual and preferred remote-work participation change?
2. Did employees report greater or lower productivity while working remotely?
3. Which barriers were most significant in each survey year?
4. How did commuting, working, personal/family, and caring/domestic time differ at home and in the workplace?
5. How did employer encouragement, preparedness, permission, and post-COVID support expectations evolve?

---

## Executive Summary

The surveys show a clear shift from emergency remote working toward a more flexible, employee-driven hybrid model.

- **The flexibility gap widened substantially:** in 2021, employees preferred **51.14%** remote work but reported **29.42%** actual remote work, on average.
- **Demand for more flexibility increased:** the share wanting more remote work rose from **26.46% in 2020** to **57.66% in 2021**.
- **Remote productivity remained positive overall:** 53.48% reported being more productive in 2021, although this was lower than the 63.89% recorded in 2020.
- **Barriers shifted in character:** in 2021, lack of motivation was the largest selected barrier, followed by difficulty collaborating and feeling isolated.
- **Employer readiness improved visibly:** 76.42% agreed or strongly agreed that their organisation encouraged remote work, 76.63% felt it was prepared, and 80.49% reported that obtaining permission was easy during the last three months.
- **Commuting time fell for remote working:** average daily preparation/commuting time decreased from 1.18 hours in 2020 to 0.67 hours in 2021 for remote days.

---

## Key Findings

### 1. Remote-work participation and preference

| Metric | 2020 | 2021 | Change |
|---|---:|---:|---:|
| Actual remote work | 54.61% | 29.42% | -25.19 percentage points |
| Preferred remote work | 51.74% | 51.14% | -0.60 percentage points |
| Flexibility gap | -2.87 pp | 21.97 pp | +24.84 percentage points |
| Wanting more remote work | 26.46% | 57.66% | +31.21 percentage points |

In 2020, reported actual remote work and preferred remote work were close to one another. By 2021, employees preferred substantially more remote work than they were actually receiving.

### 2. Productivity

| Response | 2020 | 2021 |
|---|---:|---:|
| More productive | 63.89% | 53.48% |
| About the same | 21.83% | 29.00% |
| Less productive | 14.29% | 17.52% |
| Average reported change | +17.37% | +13.03% |

Remote work was still associated with a net positive productivity outcome in both years. However, fewer employees reported strong gains in 2021, and the average productivity lift declined.

### 3. Barriers

#### 2020: active barrier percentage

The highest recorded active barriers in 2020 were:

1. Organisation software and systems - 84.52%
2. Motivation - 84.46%
3. IT equipment - 84.13%
4. Difficulty collaborating remotely - 82.61%
5. Workplace setup - 82.14%

#### 2021: MaxDiff share

The leading 2021 barriers were:

1. Lack of motivation - 14.67%
2. Difficulty collaborating remotely - 11.70%
3. Feeling left out or isolated - 10.36%
4. IT equipment - 8.62%
5. Connectivity - 7.66%

The methodologies differ for the barrier measures, so direct 2020-to-2021 percentage comparisons should be interpreted cautiously.

### 4. Time allocation

Average daily hours in 2020 and 2021 show that remote work was associated with less commuting/preparation time and slightly more working and personal/family time.

| Activity | 2020 Workplace | 2020 Remote | 2021 Workplace | 2021 Remote |
|---|---:|---:|---:|---:|
| Commuting/preparation | 2.25 | 1.18 | 1.80 | 0.67 |
| Working | 7.83 | 8.11 | 7.53 | 7.83 |
| Personal/family | 3.85 | 4.34 | 3.97 | 4.66 |
| Caring/domestic | 2.80 | 3.03 | 2.30 | 2.63 |

### 5. Employer policy and hybrid support

For the 2021 survey, combined agreement (strongly agree plus somewhat agree) was:

| Employer policy indicator | Strong/positive agreement |
|---|---:|
| Encouraged remote work - last 3 months | 76.42% |
| Prepared for remote work - last 3 months | 76.63% |
| Easy to obtain permission - last 3 months | 80.49% |
| Expected employer support post-COVID | 57.79% |
| Expected more personal choice post-COVID | 60.65% |

These results indicate increasing organisational maturity and strong expectations for a durable hybrid-work option.

---

## Dashboard Deliverable

The Power BI report provides interactive views of:

- Remote participation versus preference
- Productivity distribution and average productivity change
- Barrier comparisons
- Employee time allocation
- 2021 employer policy and hybrid-work sentiment
- Demographic, industry, organisation-size, and metro/regional comparisons

Open the dashboard here:

- [Power BI dashboard](./AnalystLab_Week7_Remote_Work_Survey_Dashboard.pbix)
- [Written intelligence report](./Week%207%20Remote%20Work%20Intelligence%20Report%20%282020%E2%80%932021%29.pdf)

---

## Repository Structure

```text
.
├── AnalystLab_Week7_Remote_Work_Survey_Dashboard.pbix
├── WEEK_7_SURVEY_CLEANING.ipynb
├── Week 7 Remote Work Intelligence Report (2020–2021).pdf
├── barriers_summary.csv
├── combined_rws_2020_2021.csv
├── processed_rws_2020.csv
├── processed_rws_2021.csv
├── productivity_summary.csv
├── remote_work_preferences_summary.csv
├── task6_employer_policies_summary.csv
├── time_allocation_summary.csv
├── RAW FILES/
│   ├── 2020_rws.csv
│   ├── 2021_rws.csv
│   └── CLEANED/
│       ├── 2020_rws.xlsx
│       └── 2021_rws.xlsx
└── remote-work-intelligence-2020-2021/
    └── packaged copy of the primary deliverables
```

The top-level files are the primary working artifacts. The `remote-work-intelligence-2020-2021` directory contains a packaged copy of the report, notebook, dashboard, and generated data files.

---

## Dataset Summary

| Dataset | Survey year | Respondents | Source shape |
|---|---:|---:|---:|
| 2020 survey | 2020 | 1,512 | 109 columns |
| 2021 survey | 2021 | 1,507 | 73 columns |
| Combined processed dataset | 2020-2021 | 3,019 | 13 standardized columns |

The original 2020 and 2021 surveys contain different question sets and column structures. The cleaning notebook identifies common concepts, standardizes categories, converts text-based survey responses to percentages, and creates a harmonized year field.

---

## Data Dictionary

The combined processed data includes:

| Column | Description |
|---|---|
| `Response ID` | Survey response identifier |
| `Survey_Year` | Survey period: 2020 or 2021 |
| `Age` | Respondent age |
| `Age_Group` | Standardized age band |
| `Gender` | Respondent gender |
| `Metro_Regional` | Metro or regional location |
| `Industry` | Respondent industry |
| `Organisation_Size` | Employee count category |
| `Actual_Remote_Percentage` | Reported percentage of work performed remotely |
| `Preferred_Remote_Percentage` | Preferred future or intended remote-work percentage |
| `Remote_Flexibility_Gap` | Preferred percentage minus actual percentage |
| `Productivity_Category` | More productive, about the same, or less productive |
| `Productivity_Change_Percentage` | Numeric productivity-change estimate |

Key summary CSVs:

| File | Grain | Purpose |
|---|---|---|
| `processed_rws_2020.csv` | 2020 respondent | Standardized 2020 analysis model |
| `processed_rws_2021.csv` | 2021 respondent | Standardized 2021 analysis model |
| `combined_rws_2020_2021.csv` | Combined respondent | Cross-year comparison model |
| `remote_work_preferences_summary.csv` | Year | Actual, preferred, and flexibility-gap averages |
| `productivity_summary.csv` | Year | Productivity category and average change |
| `barriers_summary.csv` | Year and barrier | Barrier rankings using year-appropriate metrics |
| `time_allocation_summary.csv` | Year, setting, activity | Average hours by setting |
| `task6_employer_policies_summary.csv` | Policy and response category | 2021 employer-support distributions |

---

## Analysis and Transformation Workflow

The Jupyter notebook follows this workflow:

1. Import the 2020 and 2021 raw CSV files.
2. Inspect columns and compare the survey structures.
3. Identify common and year-specific questions.
4. Investigate missing values and duplicate response IDs.
5. Standardize suitable response categories and numeric percentages.
6. Add a consistent `Survey_Year` field.
7. Derive age groups and remote flexibility gaps.
8. Categorize productivity responses.
9. Analyze participation, preferences, barriers, time use, and employer policy.
10. Export respondent-level, combined, and summary datasets.
11. Supply the prepared tables to Power BI.

Core derived fields include:

- `Age_Group`
- `Actual_Remote_Percentage`
- `Preferred_Remote_Percentage`
- `Remote_Flexibility_Gap`
- `Productivity_Category`
- `Productivity_Change_Percentage`

---

## Technology Stack

- **Python 3** - cleaning and analytical processing
- **Pandas** - data transformation and aggregation
- **NumPy** - numerical preparation
- **gdown** - optional notebook source download support
- **Jupyter / Google Colab** - notebook execution
- **Microsoft Excel** - cleaned source workbooks
- **Power BI Desktop** - interactive dashboard and visual analysis

---

## How to Reproduce the Analysis

### 1. Clone or download the project

```bash
git clone <repository-url>
cd remote-work-intelligence-2020-2021
```

### 2. Create a Python environment

```bash
python -m venv .venv
```

Activate it:

- Windows:

```powershell
.venv\Scripts\activate
```

- macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install the notebook dependencies

```bash
pip install pandas numpy gdown jupyter openpyxl
```

### 4. Run the notebook

Place or update the paths for `2020_rws.csv` and `2021_rws.csv`, then run:

```bash
jupyter notebook WEEK_7_SURVEY_CLEANING.ipynb
```

The notebook exports the processed and summary CSV files in the working directory.

> Google Colab users can upload the raw CSV files or use the download cells that reference the provided Google Drive source IDs.

---

## Using the Power BI Report

1. Install **Microsoft Power BI Desktop**.
2. Open `AnalystLab_Week7_Remote_Work_Survey_Dashboard.pbix`.
3. If prompted to update source paths, point Power BI to the CSV files in this repository.
4. Refresh the data model.
5. Use report filters and slicers to explore the results by survey year, age, gender, industry, organisation size, and location.

If Power BI shows missing values after moving the project:

- Confirm that the CSV filenames have not changed.
- Update the source path in **Transform Data > Data Source Settings**.
- Refresh the report model.

---

## Deliverables

- [Cleaning and preparation notebook](./WEEK_7_SURVEY_CLEANING.ipynb)
- [Interactive Power BI dashboard](./AnalystLab_Week7_Remote_Work_Survey_Dashboard.pbix)
- [Written intelligence report](./Week%207%20Remote%20Work%20Intelligence%20Report%20%282020%E2%80%932021%29.pdf)
- [Combined respondent dataset](./combined_rws_2020_2021.csv)
- [2020 processed dataset](./processed_rws_2020.csv)
- [2021 processed dataset](./processed_rws_2021.csv)
- [Remote-work preference summary](./remote_work_preferences_summary.csv)
- [Productivity summary](./productivity_summary.csv)
- [Barrier summary](./barriers_summary.csv)
- [Time-allocation summary](./time_allocation_summary.csv)
- [Employer-policy summary](./task6_employer_policies_summary.csv)

---

## Quality and Interpretation Notes

- This is a cross-sectional survey comparison, not a matched panel of identical employees across years.
- Response distributions and denominator sizes can affect apparent change.
- Barrier measures were calculated differently in 2020 and 2021 and are therefore not perfectly methodologically interchangeable.
- `Remote_Flexibility_Gap` is positive when preferred remote work exceeds actual remote work.
- Productivity findings are self-reported perceptions and should not be treated as independently measured business performance.
- All averages and percentages are descriptive and should not be interpreted as causal estimates.

---

## Author

**Andre Philip Nyanjahia**

AnalystLab Africa - Experience Lab Internship

Project: **Remote Work Trends, Employee Experience and Productivity Dashboard**
