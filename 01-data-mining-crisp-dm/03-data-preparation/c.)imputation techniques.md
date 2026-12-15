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

#### Key nots mice


MICE can assign different predictor models per target MAR column depending on the data type and nature of the variable being imputed.

We can customize which predictors are used for each column in each iteration, though ideally the MAR columns of interest act as predictors for one another so predictions meaningfully update across iteration

