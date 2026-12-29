# Exploratory Data Analysis on the Titanic Dataset

> Which passenger characteristics were associated with survival on the Titanic?
> A reproducible EDA project using Pandas, NumPy, Matplotlib and Seaborn.

**Project 01 · Data Science & AI Internship**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akshat017-beep/titanic-eda/blob/main/titanic_eda.ipynb)

---

## Overview

The notebook analyses **891 passenger records** from the Seaborn `titanic` dataset. It inspects data quality,
cleans the data without deleting any rows, and compares survival rates across sex, class, age, fare, port and
family. Every cleaning decision is explained, and every number in the findings is computed by the notebook.

### Research questions
1. Did female passengers have a higher survival rate than male passengers?
2. Did passenger class influence survival rates?
3. Was passenger age associated with survival?

## Key findings

| # | Finding |
|---|---|
| 1 | **Sex:** women survived at **74.2%** (233 of 314) vs **18.9%** for men (109 of 577), a gap of **55.3 percentage points**. Women did better in every class. |
| 2 | **Class:** survival was **63.0%** in first class, **47.3%** in second and **24.2%** in third. First class survived about **2.6×** as often as third. |
| 3 | **Age:** children aged 12 or under survived at **58.0%** vs **38.8%** for adults aged 19–40 (known ages, n = 714). The overall linear correlation is weak (**r = −0.08**), so age mattered mainly at the extremes. |

These are **associations, not causes**. Overall survival rate: **38.4%** (342 of 891).

![Survival by class and sex](reports/figures/03_survival_by_class.png)

## Repository structure

```
titanic-eda/
├── titanic_eda.ipynb          # Main notebook (executed, with outputs)
├── data/
│   └── titanic.csv            # Offline copy of the dataset (fallback)
├── reports/
│   ├── titanic_eda.html       # Executed notebook exported to HTML
│   └── figures/               # All charts as PNG files
├── SUBMISSION_SUMMARY.md      # Short written summary for submission
├── LEARNING_GUIDE.md          # Explanations, chart reading, viva questions
├── requirements.txt
├── .gitignore
└── README.md
```

## Methods

| Step | What was done | Why |
|---|---|---|
| Inspection | `head`, `tail`, `shape`, `info`, `describe`, data dictionary | Understand columns and spot issues |
| Missing values | `age` (19.9%) filled with the **median of the same class and sex** | Missing ages are concentrated in third class, so one overall median would be biased |
| | `embarked` (2 rows) filled with the **mode** (S) | Too few rows to affect any result |
| | `deck` (77.2% missing) **column dropped** | Mostly empty; filling it would be invention |
| Duplicates | 107 identical rows found and **kept** | The dataset has no name or ID column, so these are different passengers who share common values |
| Types | Text columns converted to `category` | Correct semantics and less memory |
| Analysis | `groupby`, `agg`, `pivot_table`, `pd.cut`, `pd.qcut`, rough 95% margins | Compare survival across at least 3 factors |
| Age check | Age analysed on **known ages**, with the imputed version as a check | Imputation places all 177 filled ages in one age band |

## How to run

### Option A: Google Colab (no install)
1. Open the notebook in Colab (badge above, or *File → Open notebook → GitHub* and paste the repository URL).
2. Click *Runtime → Run all*. The dataset downloads automatically. If the download fails, the notebook falls back
   to the raw CSV on GitHub.

### Option B: Locally
```bash
git clone https://github.com/akshat017-beep/titanic-eda.git
cd titanic-eda
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook titanic_eda.ipynb  # then Kernel → Restart & Run All
```

### Re-run everything and export HTML from the command line
```bash
jupyter nbconvert --to notebook --execute --inplace titanic_eda.ipynb
jupyter nbconvert --to html titanic_eda.ipynb --output-dir reports
```

The notebook was tested end to end with Python 3.13, pandas 3.0, numpy 2.5, matplotlib 3.11 and seaborn 0.13.2.
It ran with no errors and the offline CSV fallback was also tested. The code avoids pandas-3-only features, so it
also runs on the pandas 2.x installed in Colab.

## Limitations
- 891 passengers is a sample, not everyone on board (crew and the remaining passengers are absent).
- About 20% of ages are imputed, and deck/cabin information is mostly missing.
- There are no names or ticket IDs, so duplicates cannot be verified.
- Small subgroups (for example, the 22 passengers over 60) give uncertain rates.
- All results are correlational.

## Tools
Python · Jupyter · Pandas · NumPy · Matplotlib · Seaborn

**Dataset:** Seaborn `titanic` dataset ([mwaskom/seaborn-data](https://github.com/mwaskom/seaborn-data)), derived
from the Kaggle *Titanic: Machine Learning from Disaster* training set.
