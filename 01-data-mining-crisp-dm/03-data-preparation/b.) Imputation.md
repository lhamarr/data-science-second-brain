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


## Diagnostics and Imputation

If we decide to impute, we first run diagnostics to uncover where the missing values originate. Formal missing-data diagnostics (especially to distinguish between **MCAR** and **MAR**) rely on turning data absence into an observable variable and statistically testing whether it depends on other columns in the dataset. **MNAR** is not identifiable through these statistical tests alone.

### a.) Create a Binary Indicator Flag
Create a binary indicator column (`missing_flag`) for the target variable we intend to impute. This column flags whether each row is missing a value in that variable:
* `1` (or `True`): The value is missing (`NaN`).
* `0` (or `False`): The value is present.

### b.) Iterate and Apply Hypothesis Tests Across Variables
We iterate across the remaining variables in the dataset and run hypothesis tests comparing the two groups (`0` vs. `1`):
* **$H_0$ (Null Hypothesis):** The distribution of the other variable is identical when the value is missing and when it is present (supports **MCAR** with respect to that variable).
* **$H_1$ (Alternative Hypothesis):** There is a statistically significant difference between both groups (evidence of **MAR**).

#### Choosing an Appropriate Significance Threshold ($\alpha$)
We do not blindly rely on the classic $\alpha = 0.05$ threshold here. Running multiple tests increases the probability of false positives (Type I errors), which could lead to misclassifying MCAR as MAR. Instead, we scale $\alpha$ according to sample size ($n$) and accompany large-sample tests with effect-size checks:
* **Small samples ($n < 1,000$):** $\alpha = 0.05$
* **Medium samples ($1,000 \le n \le 20,000$):** $\alpha = 0.01$
* **Large samples ($n > 20,000$):** $\alpha = 0.0001$ *(paired with effect-size evaluation, since large sample sizes make $p$-values overly sensitive to trivial differences)*

When performing multiple comparisons across $k$ variables, we adjust the chosen threshold using the **Bonferroni correction**:

$$\alpha_{\text{adjusted}} = \frac{\alpha}{k}$$

All hypothesis tests listed below follow the exact same $H_0$ and $H_1$ logic defined above; the specific test selected depends on the data type and distribution of the variable being evaluated in each iteration:

| Variable Crossed Against Flag (`0` vs. `1`) | Data Condition | Recommended Hypothesis Test | What It Evaluates |
| :--- | :--- | :--- | :--- |
| **Continuous / discrete numeric** (e.g., `age`, `score`, `time`) | **Non-normal / Skewed / With outliers** (*most common in real-world data*) | **Mann-Whitney U test** (*Wilcoxon rank-sum*) | Whether the medians/ranks of the numeric variable differ between the missing group and the complete/present group. |
| **Continuous numeric** | **Normality verified** and similar variances | **Student's *t*-test** (*or Welch's *t*-test if variances differ*) | Whether the means of both groups are significantly different. |
| **Categorical** (e.g., `stratum`, `region`, `registration_channel`) | Sufficient expected frequencies ($\ge 5$ per cell) | **Chi-square test of independence ($\chi^2$)** | Whether the proportion of missing values depends on the category (e.g., if stratum 1 has far more nulls than stratum 5). |
| **Categorical ($2 \times 2$ table)** | Small sample or cells with frequency $< 5$ | **Fisher's exact test** | Exact independence between missingness and the category. |

---

### Supporting Diagnostic Visualizations

#### Missingness Matrix
![Missingness Matrix](images/nulos.png)

Provides a visual overview of where missing values occur across rows and columns, helping identify whether nulls are scattered randomly or appear in synchronized blocks. It is also useful for tracking progress as missing values are progressively resolved during preprocessing.

#### Missingness Heatmap / Dendrogram
![Missingness Correlation](images/correlation.png)

Serves as a complementary diagnostic showing the nullity correlation (ranging from $[-1, 1]$) between pairs of variables:
* Close to $+1$: When variable $X$ is missing, variable $Y$ is also likely to be missing.
* Close to $-1$: When variable $X$ is missing, variable $Y$ is likely to be present.
* Close to $0$: No linear relationship between their missingness patterns.

#### Comparative Boxplot (`0` vs. `1`)
![Comparative Boxplot](images/boxplot.png)

Allows us to visually inspect how the missing (`1`) and non-missing (`0`) groups behave across numeric variables. If the distributions (medians and interquartile ranges) shift substantially between both groups, this provides visual evidence supporting **MAR**.

---

> **Note:** While **MAR** can be identified through these statistical tests, failing to find evidence of MAR requires carefully evaluating whether the column is genuinely **MCAR** or potentially **MNAR**.

#### Steps to Rule Out or Assess MNAR
* Rely on domain knowledge and subject-matter experts.
* Analyze systematic patterns or structural gaps in missing records.
* Audit the data collection context (e.g., sensitive questions, self-reporting incentives, sensor limits).
* Run sensitivity analyses (testing outcomes under different plausible missing-data assumptions).