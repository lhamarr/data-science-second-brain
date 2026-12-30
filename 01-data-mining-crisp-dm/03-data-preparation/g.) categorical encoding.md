# Categorical Encoding

Encoding categorical variables means translating text or labels (such as `"low"`, `"medium"`, `"high"`, or `"Bogotá"`, `"Medellín"`, `"Cali"`) into numbers so that algorithms, matrix operations, and machine learning models can work with them.

## Why Encoding Is Necessary
- Most models (regressions, SVMs, neural networks, PCA/LDA, distance-based calculations) expect numeric inputs.

## Why Choosing the Right Technique Matters
- Raw text has no magnitude or geometric direction: you cannot add `"coffee" + "tea"` or compute the average of postal codes as if they were real distances.
- Assigning numbers arbitrarily to categories can fabricate averages that do not exist or distort the nature of identifiers with numeric values that do not represent them.

---

## One-Hot Encoding

Creates one column per category and assigns binary values (`1`/`0`). Each new column answers "yes" or "no" to whether that row belongs to that category:

- **`0`:** the column does not represent that row's category.
- **`1`:** the column represents that row's category.

![onehot](images/onehot.png)

**Multicollinearity:** if all visible columns are `0` for a row, you already know without checking the remaining column that it must be `1`. That is why 1 one-hot column is often dropped to mitigate multicollinearity.

**When to use it?**
- **Unordered** variables (colors, preferences, foods, cities).
- Variables with **few categories** (avoid on high cardinality: 500 categories produce 500 columns).

---

## Ordinal Encoding

Labels categories with numbers (`0, 1, 2, 3, ...`) according to a hierarchical order.

**Important:**
- Use it when categories have a clear **hierarchical order** (for example: *high school*, *bachelor's*, *graduate degree*).

**Drawbacks and solutions:**
- **Assumes equal distances:** Ordinal Encoding assumes the distance between consecutive categories is identical (for example, that the distance between *bad* and *good* is the same as between *good* and *amazing*, because they become `1, 2, 3, 4`).
  - *How to fix it?* Switch to One-Hot Encoding; use decision trees; or, if you know the real distances between categories, assign representative values (`1`, `2.3`, `5.3`, ...).
- **Unseen categories or missing values in production:** if training only had *bad*, *average*, and *good*, but new data introduces a `NaN` or *very bad*, it can hurt the model.
  - *How to fix it?* Impute missing values and define a rule to assign a fallback value to unseen categories or `NaN`.

---

## Target Encoding

To discuss this technique, we need to address **data leakage**: it happens when a target column ($y$) containing the answer we want to predict or classify is improperly handled during Target Encoding, leaking those answers into the input features ($X$). As a result, the model looks perfect during training because it memorized implicit answers, but fails in real-world deployment.

Target Encoding computes the average of the numeric target column ($y$) grouped by each category of the feature being encoded. Without proper safeguards, a row's own target enters its average and the model "cheats" during training.

### Target Encoding Formula with Smoothing

$$\text{Encoded}(c) = \frac{n_c \cdot \bar{y}_c + m \cdot \bar{y}_{\text{global}}}{n_c + m}$$

#### Symbol Legend
- **$\text{Encoded}(c)$**: Final numeric value assigned to category $c$.
- **$c$**: A specific category of the categorical variable (for example: *Bogotá*, *Medellín*, *Cali*).
- **$n_c$**: Number of rows (records) belonging to category $c$ in the training set.
- **$\bar{y}_c$**: Mean of the target variable ($y$) restricted to rows in category $c$.
- **$\bar{y}_{\text{global}}$**: Overall mean of the target variable ($y$) across the entire training set.
- **$m$**: Smoothing hyperparameter; controls how much weight is given to the global mean versus the category mean (larger $m$ pulls the result closer to $\bar{y}_{\text{global}}$ when $n_c$ is small).

### Workflow to Mitigate Data Leakage (Timeline)

```mermaid
flowchart LR
    P1["1. Initial split<br/>Divide dataset into<br/>TRAIN and TEST"] --> P2["2. Split TRAIN<br/>into shuffled folds<br/>(A, B, C, D...)"]
    P2 --> P3["3. Compute means<br/>Calculate per-category<br/>average in each fold"]
    P3 --> P4["4. Cross-fill<br/>Use one fold's means<br/>to encode another"]
    P4 --> P5["5. Merge TRAIN & map TEST<br/>Recompute global maps<br/>to encode TEST"]