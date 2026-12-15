### Classical Imputation

Consists of summarizing missing values into a single central-tendency value (**mean**, **median**, or **mode**) computed from the observed values of that same variable:

* **Mode:** Used for **categorical** variables (or discrete variables with few categories).
* **Median and Mean:** Used for **numeric** variables. The **median** is recommended whenever the distribution is skewed/non-normal or contains outliers.

**Only recommended when missingness is very low ($< 5\%$, ideally $< 2\%$)** and the missingness mechanism aligns with **MCAR** without strong suspicion of **MNAR**. **MNAR** requires extra caution, though a very small percentage of missing values may still be handled carefully depending on the context.

### Conditional Imputation

Consists of estimating missing values as a function of other variables or subgroups present in the dataset or record.

#### Simple Conditional Imputation
Follows the same logic as classical imputation with a key refinement: when missingness is very low ($< 2\%$) and clear subgroups exist in the data, we compute central-tendency values **per group** rather than imputing a single global value across the entire column.

---

The following two approaches apply under the **MAR** assumption:

### MICE (*Multiple Imputation by Chained Equations*)

#### When to Use It
* **Multiple MAR variables** with missing values that are **interrelated with one another** so they can help predict and refine each other across iterations. If this condition is not met, use other imputation methods.

#### How It Works

```text
Step 1: Initial imputation (e.g., mean/median/mode) -> All NaNs are temporarily filled
        (TARGET COLUMNS TO UPDATE ARE THE MAR VARIABLES)
   │
   ▼
Step 2: For each target MAR variable:
        - Temporarily restore original NaNs in the target variable
        - Use OTHER variables to predict missing values (ML model) -> predictor types:
            * Complete (no nulls) -> used directly without issue
            * MCAR nulls -> ideally impute first, or predict only where predictors are observed
            * MAR nulls -> ideal case for MICE so variables inform each other
        - Update imputations for the target variable
   │
   ▼
Step 3: Repeat Step 2 across multiple rounds (iterations)
   │
   ▼
Step 4: Stop when imputations stabilize (changes between iterations become negligible) -> DONE

```

| Variable Type | Example | Typical Model | Alternatives |
| :--- | :--- | :--- | :--- |
| **Continuous** | Income, age | Linear regression | Ridge, Lasso, Random Forest, Bayesian Ridge |
| **Binary** | Yes-no, 0-1 | Logistic regression | Classifiers (Random Forest, XGBoost) |
| **Categorical** | City, Gender | Multinomial regression | Multiclass classifiers |
| **Discrete** | Number of children | Poisson regression | Count data models |



#### Key nots mice


MICE can assign different predictor models per target MAR column depending on the data type and nature of the variable being imputed.

We can customize which predictors are used for each column in each iteration, though ideally the MAR columns of interest act as predictors for one another so predictions meaningfully update across iteration

### KNN Imputation (*k*-Nearest Neighbors)

Applies under the **MAR** assumption when missing values can be estimated from **local similarity** between observations. Unlike MICE—which fits predictive equations across variables in iterative cycles—KNN imputes by geometric proximity in a selected feature space.

#### How It Works (Step-by-Step Workflow)

1. **Select the target column and only relevant reference variables:**
   Identify the variable to impute and select **only the variables genuinely related to it** as reference features (the "axes" used to position observations). **Do not blindly include all columns in the dataset**—here, *more variables is not better*, because irrelevant or noisy features dilute real similarity and bias which observations appear close to one another.
2. **Scale numeric reference features and encode categoricals:**
   Numeric reference variables must be scaled (e.g., standardization or min-max scaling) before computing distances; otherwise, variables with large numeric ranges (e.g., income) completely dominate distance calculations over small-range variables.
3. **Locate observations in space and compute distances:**
   For each observation with a missing value in the target column, compute its distance (commonly Euclidean distance) to candidate observations that have an observed value in that target column.
4. **Select the $K$ nearest neighbors:**
   Rank candidate observations from smallest to largest distance and select the **$K$ closest records**—forming a local reference group tailored specifically to that observation.
5. **Aggregate the local group to impute the missing value:**
   Compute the imputed value from the target values of those $K$ neighbors (optionally weighting closer neighbors more heavily):
   * **Numeric target:** Use the **mean** (or **median** if local values are skewed or contain outliers).
   * **Categorical target:** Use the **mode** (most frequent class among the $K$ neighbors).
   * Repeat this process **observation by observation**—each missing row gets its own local $K$-neighbor estimate rather than a single global value.

---

#### Handling Missing Values in Reference Variables ("Axes")

* **Low missingness (manageable):** Ideally, impute light missingness in reference variables first. If not pre-imputed, implementations like `KNNImputer` compute pairwise distances using only the dimensions where both observations have present values and apply a dimension-based weighting/adjustment to compensate for fewer shared features.
* **Severe missingness (critical risk):** Two scenarios compromise reliability:
  1. **Row-level loss of dimensions:** A specific observation is missing values across most reference features, leaving too few shared coordinates to measure meaningful similarity.
  2. **Column-level heavy missingness:** A reference variable itself has a very high proportion of nulls, reducing shared information across many pairs.
  * In either severe case, drop that reference variable or reconsider whether KNN is viable.

---

#### How to Choose $K$

$K$ is a hyperparameter controlling the bias–variance trade-off of local neighborhoods:
* **Default starting point:** $K = 5$ usually provides a balanced baseline.
* **Small $K$ (e.g., $K = 3\text{–}5$):** Better when datasets are small or local subgroups are tightly defined, though $K = 1\text{–}2$ is overly sensitive to noise and outliers.
* **Moderately larger $K$ (e.g., $K = 7\text{–}15$):** Smooths out noisy data and outliers, though an excessively large $K$ mixes dissimilar observations and collapses toward a global average.
* **Odd $K$ for categorical targets:** Helps avoid exact majority-vote ties when neighbors are unweighted.
* **Data-driven selection (recommended):** Within the training set, temporarily mask a subset of known observed values in the target column, run KNN imputation across candidate values (e.g., $K \in \{3, 5, 7, 11\}$), and pick the $K$ that minimizes error (**MAE/RMSE** for numeric targets; **accuracy** for categorical targets) without excessive computational cost.

---

#### Key Precautions
* **Prevent data leakage:** Always fit scalers and `KNNImputer` exclusively on the **training set** (and inside each cross-validation fold), then apply `.transform()` to validation/test sets.
* **High dimensionality:** Performance degrades when too many dimensions are included (*curse of dimensionality*), reinforcing strict selection of relevant reference variables.