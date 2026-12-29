# Learning Guide: Understanding the Titanic EDA Notebook

Read this next to the notebook. Before reading each explanation, try to answer the **"Try it"** prompts
yourself. If you can explain the project without notes, you own it.

---

## 1. What each major code block does

| Notebook section | What the code does | Key idea |
|---|---|---|
| 3.1 Imports & style | Loads libraries, sets one chart style, fixes colours (blue = survived, orange = died) | Consistency makes charts comparable |
| 3.2 `load_titanic()` | Tries `sns.load_dataset`, then a local CSV, then GitHub. Saves `df_raw` and works on the copy `df` | Reproducibility, and the original is kept for comparison |
| 3.3–3.5 | `head`, `tail`, `shape`, `info`, `describe` | First look: size, types, missing values, ranges |
| 4.1 `missing_report()` | Counts and percentages of missing values, then checks *who* is missing | Find out **why** data is missing before fixing it |
| 4.2 Duplicates | `df.duplicated().sum()`, then looks at the repeated rows | A duplicate is only an error if it is the *same entity* twice |
| 4.3–4.5 | Data types, unique values, consistency between redundant columns | Catch contradictions (e.g. `alive` vs `survived`) |
| 5.x Cleaning | Fill age by group median, fill embarked with mode, drop deck, convert types | Each step is justified, and no rows are deleted |
| 6 `survival_table()` | One reusable function: passengers, survivors, survival %, margin of error | Write a function once instead of copying code |
| 6.x | `groupby`, `pivot_table`, `pd.cut`, `pd.qcut` comparisons | Compare groups, then check combinations of groups |
| 7 `plot_rate_bars()` | One function draws every survival-rate bar chart the same way | Honest, consistent charts |
| 8 | Mean/median, percentage-point gaps, ratios | Put numbers on the size of differences |
| 9 | Builds the answer sentences from the computed tables | No number is typed in by hand |

---

## 2. Why each cleaning technique was used

**Age → median of the same class and sex**
- *Try it: why not just use the overall median age (28)?*
- The notebook showed that 77% of the missing ages belong to third-class passengers, and that typical ages differ
  by group: the median first-class man is 40 and the median third-class woman is 21.5. A group median is a closer
  guess for each person.
- Median, not mean, because the median is robust to extreme values.
- **The cost:** imputed values are all "typical", so they shrink the spread (the standard deviation fell from
  14.5 to 13.3) and all 177 land in the 19–40 band. That is why the age question is answered with known ages only.

**Embarked → mode ("S")**
- Only 2 rows are missing. Whatever we fill in cannot change a result. The mode is the simplest defensible choice.

**Deck → drop the column**
- 77% missing. Filling it would be inventing data. Dropping 688 *rows* would destroy the dataset.
  So we drop the *column*.

**Duplicates → keep**
- 107 rows are identical, but the dataset has **no name or passenger ID**. Most of these rows are third-class men
  with a missing age who paid a standard fare (e.g. £8.05). Different people can easily share those values.
  Deleting them would remove real third-class passengers and bias the class result.

**Types → category**
- `sex`, `embarked` and similar columns have only a few fixed values. The `category` type documents that, saves
  memory and keeps a sensible order.

---

## 3. How `groupby` and aggregation work

Think of **split → apply → combine**:

```python
df.groupby("sex")["survived"].agg(["count", "sum", "mean"])
```
1. **Split:** separate the rows into a female group and a male group.
2. **Apply:** in each group, take the `survived` column and compute `count`, `sum` and `mean`.
3. **Combine:** put the results into one table, with one row per group.

Variations used in the notebook:
- `groupby(["pclass", "sex"])` makes one group per *combination* (6 groups).
- `.transform("median")` returns the group's value **for every row** (used to fill ages row by row).
- `pivot_table(index=..., columns=..., values=..., aggfunc="mean")` gives the same result as a 2-D table.
- `pd.cut(age, bins)` creates groups from fixed edges (age bands). `pd.qcut(fare, 4)` creates groups with equal
  numbers of passengers (quartiles).
- `observed=True` tells Pandas to show only category combinations that actually occur.

*Try it:* what would `df.groupby("embarked")["fare"].median()` tell you?

---

## 4. How survival percentages are calculated

`survived` is 1 (survived) or 0 (died). For any group:

- `sum` = number of 1s = **survivors**
- `count` = number of rows = **passengers**
- `mean` = sum / count = **survival rate**

Women: 233 survivors / 314 passengers = 0.742 → **74.2%**.

**Comparing two rates**
- **Percentage-point difference:** 74.2 − 18.9 = **55.3 points**. Note that this is *not* "55% more".
- **Ratio:** 74.2 / 18.9 ≈ **3.9**, so women survived about 3.9 times as often.

**Margin of error** (`margin_95_%`): `1.96 × √(p(1−p)/n)`. A bigger *n* gives a smaller margin. For seniors
(n = 22) the margin is about ±18 points, so the 22.7% figure is uncertain.

---

## 5. How to read the charts

| Chart | What to look at | Main message |
|---|---|---|
| Survival count | Bar heights and labels | 61.6% died, 38.4% survived: the baseline |
| Survival by sex | Bars vs the dashed baseline | Women far above the baseline, men far below |
| Survival by class (+ sex) | Downward steps 1→2→3; purple vs green bars | Class ranking holds for both sexes, and women do better in every class |
| Age histogram | Shape, median line | Most passengers were 20–40. Overlaid densities show extra survivors aged 0–10 |
| Age-group bars | Children's bar, *n* labels | Children did best. Seniors are lowest but *n* = 22 |
| Fare histogram + log boxplot | Mean vs median gap; box positions | Fare is very skewed. Fare ≈ class |
| Correlation heatmap | Colour and sign of the `survived` column | is_female +0.54, pclass −0.34, fare +0.26, age ≈ 0 |

**Why the design choices matter**
- Survival-rate axes start at 0%. A cut-off axis exaggerates differences.
- Every bar shows *n*, so a tiny group cannot pretend to be a strong result.
- The age density plot uses `common_norm=False`. Otherwise the "Died" group (larger) would always look bigger.
- The fare boxplot uses a log scale because a few £500 tickets would squash everything else.

---

## 6. Questions a mentor might ask (with model answers)

1. **Why did you fill age by class and sex instead of dropping the rows?**
   Dropping 177 rows (20%) would mostly remove third-class passengers and bias the class comparison. Ages differ by
   class and sex, so a group median is more accurate than one overall value.
2. **Doesn't imputation distort your age analysis?**
   Yes. All 177 imputed ages fall in the 19–40 band and lower its rate from 38.8% to 36.0%. So I answered the age
   question using the 714 known ages and showed the imputed version as a check.
3. **You found 107 duplicates. Why not remove them?**
   There is no name or ID column, so identical rows are most likely different people with common values (e.g.
   third class, standard fare). Removing them would delete real passengers.
4. **Does being female *cause* survival?**
   No. The data shows an association. The likely mechanism is the evacuation policy ("women and children first"),
   but this dataset cannot prove that.
5. **Is the class effect just because first class had more women?**
   No. Within each sex, first class still survived more (men: 36.9% vs 13.5%). Both factors matter.
6. **Age correlation is −0.08. Does that mean age doesn't matter?**
   Correlation only measures a *straight-line* relationship. Children had a clear advantage while adult ages
   differed little. That is a non-linear pattern, which a single coefficient misses.
7. **Why median instead of mean for fare?**
   Fare is heavily skewed (mean £32.20, median £14.45). The median represents a typical ticket better.
8. **Why is survival higher for Cherbourg passengers?**
   Probably not because of the port. Cherbourg had a larger share of first-class passengers. This is an example of
   confounding.
9. **What are the limitations?**
   It is a sample of 891 (not all aboard), 20% of ages are imputed, there are no names or cabins, some groups are
   small, and the results are correlational only.
10. **What would you do next?**
    Run chi-square tests on the differences, get the full dataset with names (to extract titles like "Master" for
    better age imputation), and then build a simple logistic regression to hold factors constant.

*Try it:* answer question 5 using the class × sex table in the notebook, without looking at the answer.

---

## 7. A 2-minute presentation script

> "I analysed 891 Titanic passenger records to find which characteristics were associated with survival.
> Overall, 38.4% survived.
>
> First I checked data quality. Age was missing for 20% of passengers, mostly in third class, so I filled each
> missing age with the median age of the same class and sex. I dropped the deck column because 77% of it was
> empty. I kept 107 identical rows, because without names they are most likely different people.
>
> I asked three questions. **Sex:** women survived at 74% versus 19% for men, and this held in every class.
> **Class:** survival fell from 63% in first class to 24% in third. **Age:** children under 13 survived at 58%
> versus 39% for young adults, but beyond childhood age had little effect, which is why the correlation is near
> zero.
>
> These are associations, not causes, and the factors overlap. Next steps would be significance tests and a
> simple model that holds each factor constant."

---

## 8. Making it your own (important for academic integrity)

The guide says *"write your own solution"*. Before you submit, you should:
- Re-run the notebook yourself (*Restart & Run All*) and read every output.
- Change at least one thing and see what happens. For example, try different age bins or fill age with the overall
  median, and see how the age table changes.
- Rewrite the conclusion in your own words.
- Be ready to explain any line of code. If you cannot explain a line, study it until you can.
