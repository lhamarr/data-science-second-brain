## Feature Selection: Filter Methods

When choosing which predictors ($X$) to keep for a predictive model, **filter methods** evaluate each feature against the target ($y$) independently of the final estimator.

> **Core limitation:** Filter methods typically measure **marginal (individual) relevance** between $X$ and $y$. A feature with weak individual signal can still become informative in combination with other predictors (interaction/synergy effects) or when suppressing multicollinearity.

---

### 1. Absolute Correlation ($|r|$)

* **When to use:** Numeric predictor (continuous) with a numeric target (continuous or binary).
* **Limitations:** Captures only **linear** relationships; misses strong non-linear patterns.

$$r_{xy} = \frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2 \cdot \sum_{i=1}^{n}(y_i-\bar{y})^2}}$$

Use the absolute value because both positive and negative linear associations matter:

* $|r| > 0.3$ → Moderate-to-strong linear association (candidate to keep).
* $|r| < 0.1$ → Weak linear association (candidate to drop *only* if it adds no value in combination with other features).

![Pearson correlation example](images/r.png)

---

### 2. Chi-Square Statistic ($\chi^2$)

* **When to use:** Categorical or discrete numeric predictor with a categorical target; requires **non-negative** values and sufficiently populated contingency cells.
* **Limitations:** Not directly suited to continuous numeric features without discretization.

Connects back to observed vs. expected contingency tables ([Ver Bivariate EDA](<../02-data-understanding/d.) Bivariate EDA.md>)), testing departure from independence:

* High $\chi^2$ with $p < 0.05$ → Statistically significant association.
* Low $\chi^2$ with $p > 0.05$ → Insufficient evidence of dependence.

---

### 3. Mutual Information ($I(X; Y)$)

* **When to use:** Fallback or general-purpose screen when linearity (Pearson) or contingency assumptions ($\chi^2$) do not fit, including non-linear relationships.

$$I(X;Y) = \sum_{x,y} p(x,y)\log\left(\frac{p(x,y)}{p(x)p(y)}\right)$$

* $p(x,y)$: Joint probability estimated from empirical counts/proportions.
* $p(x)p(y)$: Product of marginal probabilities under independence.
* $I(X;Y) = 0$ → Independence (knowing $X$ reduces no uncertainty about $Y$); higher values indicate stronger shared information.

Because its scale depends on the logarithm base and estimation setup, treat it primarily as a **relative ranking** (minimum is $0$).

![Mutual information ranking](images/rank.png)

---

### Combining Filter Criteria into a Summary Score

To compare heterogeneous statistics side by side:

1. Rescale each applicable test's score to $[0, 1]$ so unbounded statistics (like $\chi^2$) do not drown out bounded ones (like $|r|$).
2. Average the normalized scores **only across the tests that validly apply** to that feature (skipping missing/inapplicable metrics rather than imputing zeros).

![Combined filter table](images/table01.png)

---

### Dropping Features: Trade-Offs

* **Pros:** Lower dimensionality (faster, simpler models), less noise (potential generalization gain), better interpretability.
* **Cons:** Jointly useful features can be missed; univariate filters do **not** guarantee the optimal subset for a given model.