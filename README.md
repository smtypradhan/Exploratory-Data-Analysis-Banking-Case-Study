# Exploratory Data Analysis: Loan Default Risk (Banking Case Study)

An end-to-end exploratory data analysis (EDA) of **307,511 loan applications** and **1.67 million previous applications** from a consumer finance lender. The goal is to find the applicant and loan characteristics that act as early indicators of payment difficulty (default), so the lender can refine approval, pricing and portfolio risk decisions.

Built in Python (pandas, NumPy, Matplotlib, Seaborn) as the Credit EDA assignment for the MS in Data Science programme (upGrad × IIIT Bangalore).

---

## Table of contents

1. [Business problem](#business-problem)
2. [Data](#data)
3. [Approach](#approach)
4. [Key findings](#key-findings)
5. [Business implications](#business-implications)
6. [Limitations and next steps](#limitations-and-next-steps)
7. [Repository contents](#repository-contents)
8. [How to run](#how-to-run)

---

## Business problem

A consumer finance company lends to clients who often have limited or no credit history. When an applicant struggles to repay, the company loses money. When a creditworthy applicant is rejected, it loses business. The analysis answers one question:

> **Which variables are strong indicators of default?**

Those drivers can support loan denial, loan reduction, or lending at a higher interest rate, and improve portfolio and risk assessment.

**Target variable:** `TARGET` — `1` = client had payment difficulties (defaulter), `0` = all other cases.

**Previous application outcomes** (`NAME_CONTRACT_STATUS`): Approved, Refused, Canceled (client cancelled during approval), Unused offer (client cancelled at a later stage).

## Data

| File | Rows | Columns | Description |
|---|---|---|---|
| `application_data.csv` | 307,511 | 122 | One row per current loan application: demographics, income, credit amount, employment, housing, region ratings, credit-bureau enquiries and `TARGET` |
| `previous_application.csv` | 1,670,214 | 37 | Earlier applications by the same clients (338,857 unique `SK_ID_CURR`), with contract status and loan details |

> **The CSV files are not stored in this repository** because of their size. The structure matches the public *Home Credit Default Risk* dataset on Kaggle. To rerun the notebook, place both files in the repo root (see [How to run](#how-to-run)).

**Class balance:** only **8.07%** of applicants are defaulters (24,825 vs 282,686 non-defaulters), roughly 1 in 12. The data is heavily imbalanced, which shaped the analysis: every comparison is made on rates or percentages within each group, not raw counts.

## Approach

| Stage | What was done |
|---|---|
| **1. Data understanding** | Shape, dtypes and summary statistics for both files |
| **2. Missing values** | Column-wise and row-wise null profiling. 33.6% of columns had more than 50% missing values. Columns above 40% missing were dropped (122 → 73 columns) |
| **3. Imputation review** | For the six `AMT_REQ_CREDIT_BUREAU_*` columns (about 13.5% missing, 41,519 rows), examined each distribution. Hour, day, week, month and quarter counts are 81–99% zeros, so mode (0) imputation is recommended. The yearly count is spread across 0–3+, so imputing would distort it and removing rows is recommended |
| **4. Cleaning and feature engineering** | Converted `DAYS_*` columns from negative days to positive years; created `AGE_GROUP` (decade bins) and `AMT_CATEGORY` (income bands from Low to Very High); dropped low-signal columns (contact flags, document flags, regional mismatch flags, `EXT_SOURCE_*` and others), leaving 38 analysis columns |
| **5. Outlier analysis** | IQR rule (1.5 × IQR) on the four main amount columns |
| **6. Univariate analysis** | Distributions of 27 categorical and 9 numerical variables, split by `TARGET` |
| **7. Correlation analysis** | Heatmaps and top-10 correlated pairs for all applicants, non-defaulters and defaulters |
| **8. Bivariate and multivariate analysis** | Default rate (mean of `TARGET`) by category; pivot heatmaps of gender × education against income type, income band and family status |
| **9. Previous application analysis** | Joined current and previous applications on `SK_ID_CURR` (about 1.41M merged rows), then profiled Approved, Refused, Canceled and Unused-offer groups |

**Outlier share (IQR rule):**

| Variable | Outliers |
|---|---|
| `AMT_GOODS_PRICE` | 4.79% |
| `AMT_INCOME_TOTAL` | 4.56% |
| `AMT_ANNUITY` | 2.44% |
| `AMT_CREDIT` | 2.13% |

## Key findings

### Who defaults more

Findings come from comparing defaulters with non-defaulters and from default rates by category.

| Variable | Higher default risk observed in |
|---|---|
| `CODE_GENDER` | Male applicants |
| `NAME_EDUCATION_TYPE` | Lower secondary and secondary education |
| `AGE_GROUP` | Applicants in their 20s and 30s; defaulters skew younger |
| `NAME_HOUSING_TYPE` | Renting, or living with parents |
| `NAME_INCOME_TYPE` | Unemployed applicants and those on maternity leave. Pensioners default less than average |
| `OCCUPATION_TYPE` | Low-skill laborers |
| `REGION_RATING_CLIENT` and `REGION_RATING_CLIENT_W_CITY` | Region rating 3 |
| `DAYS_LAST_PHONE_CHANGE` | Defaulters changed their phone number closer to the application date |
| `DAYS_ID_PUBLISH` | Defaulters changed their ID closer to the application date |
| `DAYS_REGISTRATION` | Defaulters changed their registration closer to the application date |

The report's summary shortlist of ten default indicators covers every row above except `DAYS_REGISTRATION`, which appears in the bivariate numerical analysis only.

### Correlation structure

The same pairs dominate for defaulters and non-defaulters; **8 of the top 10 correlated pairs are identical** across the two groups. This points to redundancy among features rather than to variables that separate the groups.

| Pair | Non-defaulters | Defaulters |
|---|---|---|
| `OBS_60_CNT_SOCIAL_CIRCLE` and `OBS_30_CNT_SOCIAL_CIRCLE` | 1.00 | 1.00 |
| `AMT_GOODS_PRICE` and `AMT_CREDIT` | 0.99 | 0.98 |
| `REGION_RATING_CLIENT_W_CITY` and `REGION_RATING_CLIENT` | 0.95 | 0.96 |
| `CNT_FAM_MEMBERS` and `CNT_CHILDREN` | 0.88 | 0.89 |
| `DEF_60_CNT_SOCIAL_CIRCLE` and `DEF_30_CNT_SOCIAL_CIRCLE` | 0.86 | 0.87 |
| `AMT_ANNUITY` and `AMT_CREDIT` | 0.77 | 0.75 |
| `AMT_GOODS_PRICE` and `AMT_ANNUITY` | 0.78 | 0.75 |
| `DAYS_EMPLOYED` and `DAYS_BIRTH` | 0.63 | 0.58 |

### Previous applications

Average current default rate by the outcome of the client's earlier application (merged data, one row per earlier application):

| Previous application status | Current default rate |
|---|---|
| Approved | 7.59% |
| Unused offer | 8.25% |
| Canceled | 9.17% |
| Refused | 12.00% |

Clients with a previously refused application default at about 1.6× the rate of those previously approved. Because the merge produces one row per earlier application, clients with many earlier applications are weighted more heavily here.

Profile of clients most likely to be **approved** earlier: married, in work, owning their home, no children, a family of two, aged 30–50. Cash loans are the contract type most associated with re-applications and cancellations.

## Business implications

These are inferred from the patterns above. They are not outputs of a trained model.

- **Risk-based pricing:** use the indicators above to price or cap loans for higher-risk segments instead of rejecting outright.
- **Verification triggers:** treat very recent phone, ID or registration changes before an application as a prompt for extra verification.
- **Prior-refusal history:** a previous refusal is a useful input for the risk assessment, given the 12.0% vs 7.6% gap.
- **Redundant features:** several feature pairs are almost duplicates (for example `AMT_GOODS_PRICE` and `AMT_CREDIT`), so a predictive model should drop or combine them.
- **Responsible use:** attributes such as gender and age are regulated in many jurisdictions, so findings here are descriptive and should not be used as direct decision inputs without legal and fairness review.

## Limitations and next steps

**Limitations in the current notebook**

- Findings are **associations in descriptive charts**, not causal effects and not tested for statistical significance.
- The imputation decisions (mode for most bureau columns, row removal for the yearly count) are **documented as recommendations**. The analysis in section 4 onward continues on all 307,511 rows.
- `AMT_CATEGORY` stops at 600,000, so incomes above that fall outside every band and appear as missing.
- Default-rate comparisons are unadjusted; the effect of one variable may be driven by another (for example age and income type).

**Possible next steps**

- Build a baseline classifier (logistic regression, gradient boosting) and compare against the EDA shortlist.
- Handle the 11:1 class imbalance with class weights or resampling, and evaluate with precision-recall metrics rather than accuracy.
- Add feature importance and a fairness check across gender and age groups.
- Aggregate previous-application history to one row per client to avoid the row weighting noted above.
- Bring in the remaining relational tables (bureau, instalment payments) for behavioural features.

## Repository contents

| File | Description |
|---|---|
| [`EDA Credit - Bank Case Study.ipynb`](./EDA%20Credit%20-%20Bank%20Case%20Study.ipynb) | Full analysis with code, charts and written interpretation (renders on GitHub) |
| [`Credit EDA Assignment submitted by Smriti Pradhan.pdf`](./Credit%20EDA%20Assignment%20submitted%20by%20Smriti%20Pradhan.pdf) | 18-slide summary report of the approach and findings |

## How to run

1. Clone the repo and add `application_data.csv` and `previous_application.csv` to the repo root.
2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Launch the notebook:

   ```bash
   jupyter notebook "EDA Credit - Bank Case Study.ipynb"
   ```

> **Version note:** the notebook was written against older library releases. It uses `np.bool` (removed in NumPy 1.24) and calls `.corr()` on mixed-type frames (an error in pandas 2.x). Run it with NumPy < 1.24 and pandas < 2.0, or update those cells to `bool` and `corr(numeric_only=True)`.

## Author

**Smriti Pradhan** · [GitHub](https://github.com/smtypradhan)
