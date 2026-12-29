# Project 01: Titanic EDA — Submission Summary

**Notebook link:** https://github.com/akshat017-beep/titanic-eda  ·  **HTML export:** `reports/titanic_eda.html`

## Overview
I analysed 891 Titanic passenger records with Pandas to find which characteristics were associated with survival.
The overall survival rate was **38.4%** (342 of 891).

**Cleaning, with no rows deleted:**
- Missing ages (177, 19.9%) were filled with the median age of the same class and sex. Ages were mostly missing
  for third-class passengers, so one overall median would have been biased.
- The 2 missing `embarked` values were filled with the most common port (Southampton).
- The `deck` column was dropped because 77.2% of it was missing.
- 107 identical rows were kept, because without a name or ID column they cannot be confirmed as the same person.

## Three key findings
1. **Sex.** Female passengers survived at **74.2%** (233 of 314) compared with **18.9%** for males (109 of 577),
   a gap of 55.3 percentage points. Women survived more often than men in every class
   (first class 96.8% vs 36.9%, third class 50.0% vs 13.5%).
2. **Passenger class.** Survival fell from **63.0%** in first class to **47.3%** in second and **24.2%** in
   third, so first-class passengers survived about 2.6 times as often as third-class passengers. Fare shows the
   same pattern: 19.7% survival in the cheapest quarter of fares vs 58.1% in the most expensive.
3. **Age.** Among the 714 passengers with a recorded age, children aged 12 or under survived at **58.0%**,
   compared with **38.8%** for adults aged 19–40 and **22.7%** for those over 60 (only 22 people). The overall
   age–survival correlation is weak (**r = −0.08**), so age mattered mainly for young children, not as a
   steady trend.

These are associations observed in the data, not proof of cause. Sex, class, fare and age also overlap with
each other.
