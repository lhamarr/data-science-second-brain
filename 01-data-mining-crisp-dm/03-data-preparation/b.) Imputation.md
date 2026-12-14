## Missing Data Identification

Before imputing fields with missing values, we must identify **why** these nulls exist, what might explain their presence, and how many missing values there are. Establishing the right criteria to select an imputation method is essential because we aim to generate values as faithful to the true underlying data as possible, avoiding bias that could distort model predictions or analytical goals.

We classify missing data into three mechanisms:

### 1. MCAR — Missing Completely at Random
Data is missing entirely at random—for example, due to accidental human entry errors or isolated system/connection glitches unrelated to any variable. The probability of a value being missing does not depend on either the observed variables or the missing value itself.

### 2. MAR — Missing at Random
The probability of a value being missing depends on **other observed variables** within the dataset. For instance, individuals in socioeconomic strata 1 to 3 (`stratum` variable) may frequently leave the `income` variable blank.

### 3. MNAR — Missing Not at Random
The missing values are explained by **the unobserved value of the variable itself**. For example, individuals with higher body weight often omit their `body_weight` measurements.

---

## Workflow

## Missing Values: Step 0 — Dataset Scale and Missingness Audit

Out of all preprocessing tasks, **imputation** is one of the most delicate steps. In practice, imputing means estimating missing values as faithfully as possible to the underlying reality—because if you impute blindly or poorly, the model trains on distorted data that does not represent the real phenomenon, and that is a serious flaw in professional practice.

Before deciding how to handle missing values, I start with **Step 0** to establish scale, proportions, and risk.

### 0.0 Identify Dataset Size and Missingness Rate per Variable
Dropping columns, dropping rows, or imputing values does not carry the same weight in a dataset with millions of rows as in a small dataset. Comparing two scenarios makes this clear:

* **Scenario A (Small dataset — e.g., 100 rows and 5% missing values in a variable):** Even though 5% is only 5 records, each observation carries substantial weight in a small sample. Losing or distorting those rows can noticeably affect analysis and model training.
* **Scenario B (Large dataset — e.g., 1,000,000 rows and 5% missing values in a variable):** Five percent equals 50,000 missing rows out of 1,000,000 (leaving 950,000 rows). Raw sample size is less of a bottleneck here, **but we must never dismiss those 50,000 rows lightly**: if they belong to a specific subpopulation or segment of interest, dropping or mis-imputing them can introduce serious selection or representation bias.

Do not drop data mechanically. Underestimating a 5% missingness rate can still erase meaningful subpopulations, and dropping multiple variables or subsets can compound information loss.

### Initial Missingness Tiers and Triage Rules
For every variable, I document the count and percentage of missing values and apply a practical triage based on missingness rate, dataset scale, and analytical importance:

* **1–2% missing:** Typically low volume, but never ignored. Still a candidate for mechanism diagnostics to understand where missingness comes from, or row removal when appropriate.
* **2–5% missing:** Scale-dependent—a small percentage can still mean many rows in large datasets or high relative weight in small ones. Candidate for diagnostics, and for row removal only when backed by statistical/analytical evidence that those rows add little value or risk for the modeling goal.
* **5–30% missing:** Requires thorough mechanism diagnostics. Here, bias risk becomes much more serious, so dropping rows often stops being an attractive option due to excessive data loss. Depending on context and model architecture, options include column removal, targeted imputation, or keeping missing values for models that handle them natively.
* **> 30% missing:** High-alert zone. First evaluate the variable's analytical importance and contribution to the problem. If it adds little or no value, it becomes a strong candidate to drop after documenting it; if it is important, follow a diagnostic and treatment workflow similar to the 5–30% range with extra caution around bias and computational cost.

## 0.1 Analyze Variable Importance and Roles

Before touching any missing values, it is essential to understand the operational "job" and analytical importance of each column in the dataset. Not all variables are handled the same way because they serve different analytical purposes.

We document each variable's role, analytical value, and baseline missing-data rule according to the following taxonomy:

| Variable Role | What It Represents | Missing Data Handling / Business Rule |
| :--- | :--- | :--- |
| **Dependent / Target ($y$)** | The outcome variable we aim to predict, classify, or explain in supervised learning. | **NEVER IMPUTE!**<br>• If missing rows are few and show no selection bias, drop them from the training/evaluation sets.<br>• If they represent a critical subpopulation (selection bias): **do not fabricate the target**. Search for ground-truth values in external/alternative sources, evaluate whether it is a time-window/censoring issue, or consider specialized methods (e.g., modeling missingness separately or semi-supervised learning with strict validation). |
| **Independent / Predictors ($X$)** | Input features selected to explain variance or predict the target. | **Primary focus of diagnostics and imputation:**<br>• Diagnose the missingness mechanism (MCAR, MAR, MNAR).<br>• Choose treatment based on dataset scale and missing rate: simple/multivariate imputation or controlled row deletion. |
| **Time / Sequence** | Dates, timestamps, ordering indices, or time periods. | **Respect temporal ordering:**<br>• If imputed, use sequence-aware techniques (e.g., forward fill, time-based interpolation). Never leak future information into the past.<br>• Crucial for auditing whether missingness rates drift or spike over time. |
| **Metadata / Provenance** | Operational collection details: branch, surveyor, form version, device, or acquisition channel. | **Key for MAR diagnostics:**<br>• Usually excluded from the final predictive model to prevent overfitting or operational dependency.<br>• Goldmine for auditing why nulls occur in other columns (e.g., *"form v1 lacked this field"*). |
| **Control / Stratification** | Variables dividing the population into natural subgroups: socioeconomic stratum, region, gender, cohort, or age bracket. | **Key for bias auditing:**<br>• Used to check whether missing values disproportionately affect specific subgroups.<br>• Used to stratify train/test splits and compare subpopulations.<br>• If included in the model, they act as predictors; if they contain nulls, prioritize diagnosing their pattern. |

---

## 0.2 Assess Potential Utility (Signal vs. Noise)

For every variable with missing values, ask four critical questions before investing computational effort or taking on imputation bias risk:

1. **Will this variable actually be used to train the model?**  
   Does it have a solid domain or logical rationale for explaining the phenomenon, or is it merely accessory? If it offers no predictive/explanatory value and suffers from heavy missingness, it is not worth rescuing.

2. **Is it noise, duplicated information, or redundant? (#Multicollinearity)**  
   Is its signal already captured by another cleaner variable (e.g., monthly vs. annual income, or highly correlated test scores)? Can we consolidate or drop one instead of imputing both separately?

3. **Does it help explain missingness in other variables?**  
   Even if it does not directly predict the target, does it help uncover *why* values are missing in another important column (diagnosing a MAR mechanism)?

4. **Is it our target variable ($y$)?**  
   Strict guardrail: never treat the target as just another feature. If it is missing, do not casually impute it.

---

## 0.3 Visual Diagnostic and Decision Schema

As the output of Step 0, we build a comprehensive triage overview that crosses **missingness percentage**, **variable role**, and **analytical importance** to assign a clear action per column:

* **Drop rows:** For very low missing rates ($<2\text{--}5\%$) in large datasets, or rows missing the target when no selection bias exists.
* **Drop column:** When missingness exceeds the critical threshold ($>30\%$) and domain/empirical checks show low value or high redundancy.
* **Diagnose and impute:** When the variable is a useful predictor ($X$), has a moderate missing rate ($2\text{--}30\%$), and its mechanism (MCAR/MAR) is understood.
* **Retain / assume missingness:** Leave nulls untouched for tree-based algorithms that handle them natively (e.g., XGBoost, LightGBM) or create an explicit missingness indicator (`missing_flag`).

![Table: Variable Roles and Missingness Diagnostic Sheet](images/table.webp)