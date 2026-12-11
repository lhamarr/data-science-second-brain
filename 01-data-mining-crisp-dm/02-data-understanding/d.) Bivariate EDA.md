## Bivariate EDA

Up to this point, we have focused on understanding how a single variable behaves on its own. Now, we move to **bivariate exploratory data analysis**, examining two variables at the same time. In practical data work, we can group variables broadly into **numerical** and **categorical** (other types like dates exist, of course, but grouping them this way helps structure our initial analysis).

Depending on which pair of variables we are analyzing, the right technique changes.

---

### Correlation: Numerical vs. Numerical Variables

To study the relationship between two numerical variables, we rely on three main correlation coefficients: **Pearson ($r$)**, **Spearman ($\rho$)**, and **Kendall ($\tau$)**. Each has assumptions and limitations that determine when it should be used.

#### Pearson Correlation ($r$)
We use **Pearson ($r$)** when the scatterplot shows a reasonably **linear relationship** and there are **no extreme outliers**. Pearson specifically measures linear association—if the true relationship follows a curve or another non-linear shape, $r$ can fail to capture it properly and produce misleading impressions.

* **Range:** $[-1, 1]$
  * Values closer to **$0$**: little or no linear correlation.
  * Values closer to **$-1$**: stronger negative linear correlation.
  * Values closer to **$+1$**: stronger positive linear correlation.
* **Positive correlation ($r > 0$):** As $X$ increases, $Y$ tends to increase as well.
* **Negative correlation ($r < 0$):** As $X$ increases, $Y$ tends to decrease.
* **No correlation ($r \approx 0$):** No clear linear pattern between the variables.

![Scatterplot positive correlation](images/positive.png) ![Scatterplot negative correlation](images/negative.png) ![Scatterplot no correlation](images/nocorrelation.png)

#### Spearman Rank Correlation ($\rho$)
**Spearman ($\rho$)** is very useful when there is a **monotonic non-linear relationship**—meaning the trend consistently moves in a single direction (always increasing or always decreasing, without reversing), even though it is not a straight line. It is also helpful when data contains **outliers** or **strongly skewed distributions**, since it works on ranks rather than raw distances.

* **Range:** $[-1, 1]$
  * Closer to **$0$**: weak or no monotonic association.
  * Closer to **$-1$**: strong negative monotonic association.
  * Closer to **$+1$**: strong positive monotonic association.

#### Kendall Rank Correlation ($\tau$)
**Kendall ($\tau$)** applies to the same general scenarios as Spearman (monotonic relationships, non-linearity, outliers, or skewed data), but is often preferred in two specific situations:
* **Very small sample sizes.**
* **Many ties in the data:** Because rank-based methods order observations and assign ranks/positions, having multiple identical values creates **ties**—and Kendall handles tied ranks cleanly and reliably.

* **Range:** $[-1, 1]$
  * Closer to **$0$**: weak or no monotonic association.
  * Closer to **$-1$**: strong negative concordance/monotonic trend in opposite directions.
  * Closer to **$+1$**: strong positive concordance/monotonic trend in the same direction.

---

### Causality

Correlation does **not** imply causation. Just because $X$ and $Y$ are correlated does not mean $X$ causes $Y$ or $Y$ causes $X$—a third variable (*confounder*) or coincidence may be driving the pattern. As data scientists, it is our responsibility to distinguish statistical association from true causal mechanisms rather than jumping to causal claims from a correlation coefficient alone.

---

### Correlation Heatmaps

Instead of computing and inspecting variable pairs one by one manually, we can build a **correlation heatmap** using **Pearson ($r$)**, **Spearman ($\rho$)**, or **Kendall ($\tau$)** to visualize pairwise correlations across numerical variables in a dataset at a glance. Below is an example using Pearson correlation:

![Correlation heatmap](images/mapa-calor-pearson.png)

### Association: Categorical vs. Categorical Variables

#### Contingency Tables
A **contingency table** (or cross-tabulation) is a tool used to examine how observations are distributed across two or more categorical variables at once, allowing us to see how categories intersect.

![Contingency table](images/contingencia .png)

In a hypothesis testing workflow, we work with two versions of this table:
* **Observed table ($O$):** The actual counts from our dataset showing how the categories occur together in reality.
* **Expected table ($E$):** The counts we would expect to see under the assumption that the variables are **independent** (meaning one variable does not affect or relate to the other).

The expected count for each cell under independence is calculated as:

$$E = \frac{(\text{Row Total}) \times (\text{Column Total})}{\text{Grand Total}}$$

---

#### Chi-Square ($\chi^2$) Test of Independence
The core idea is to compare observed vs. expected frequencies using a hypothesis test:
* **$H_0$ (Null hypothesis):** Independence — there is no association between the categorical variables.
* **$H_1$ (Alternative hypothesis):** Association — there is a relationship (lack of independence) between the variables.

The **Chi-square ($\chi^2$) test statistic** is:

$$\chi^2 = \sum \frac{(O - E)^2}{E}$$

with **degrees of freedom**:

$$\text{df} = (\text{rows} - 1) \times (\text{columns} - 1)$$

The $\chi^2$ statistic ranges from **$0$** to **$+\infty$**: values closer to **$0$** align with independence, while larger values indicate stronger departure from independence. However, $\chi^2$ alone does not tell us how strong the association is in practical terms—so when we reject $H_0$, we use **Cramér's V ($V$)** to measure the strength of the association.

---

#### Cramér's V ($V$)
We use **Cramér's V ($V$)** because the $\chi^2$ statistic grows with sample size and table dimensions, meaning large samples can produce very large $\chi^2$ values and reject $H_0$ even for small differences, while $\chi^2$ itself is not bounded to a standard effect-size scale:

$$V = \sqrt{\frac{\chi^2}{n(k - 1)}}$$

where $n$ is the total sample size and $k = \min(\text{rows}, \text{columns})$ (the smaller dimension between rows and columns; note that in some conventions $k$ is defined directly as $\min(\text{rows} - 1, \text{columns} - 1)$, yielding the same denominator).

Common rule-of-thumb benchmarks for interpreting $V$ (keeping context and table size in mind):
* `0.0 - 0.1`: Negligible association
* `0.1 - 0.3`: Weak association
* `0.3 - 0.5`: Moderate association
* `> 0.5`: Strong association

#### Pearson Residuals Heatmap
A **residuals heatmap** is a visual and numerical way to inspect a contingency table by comparing **observed ($O$)** versus **expected ($E$)** counts across category intersections:
* **Strong, vivid colors (values far from $0$):** Indicate a notable discrepancy between what was observed and what would be expected under independence.
* **Neutral/white tones (values close to $0$):** Indicate that the observed counts closely match the independence assumption.

The standardized Pearson residual for each cell is calculated as:

$$r_{ij} = \frac{O_{ij} - E_{ij}}{\sqrt{E_{ij}}}$$

![Pearson Residuals Heatmap](images/residuos.png)

---

#### Yates' Continuity Correction
**Yates' continuity correction** is an adjustment applied to the Chi-square ($\chi^2$) test statistic in **$2 \times 2$ contingency tables** (where both categorical variables have exactly two categories) when sample sizes or expected cell counts are small:

$$\chi^2_{\text{Yates}} = \sum \frac{(|O - E| - 0.5)^2}{E}$$

---

### Dependence: Categorical vs. Numerical Variables

To evaluate whether a relationship exists between a categorical variable and a numerical variable, we group the numerical values by each category and check whether the distributions differ meaningfully across groups. If the numerical values shift noticeably from one group to another, there is evidence of **dependence**; otherwise, group membership does not meaningfully affect the numerical outcome.

To choose the appropriate hypothesis test, we follow a decision flow based on the **number of categories (groups)** and whether the **numerical variable within each group** meets **normality** and **equal variance (homoscedasticity)** assumptions:

```mermaid
flowchart TD
    A["How many categories (groups) does the categorical variable have?"] --> B["2 groups"]
    A --> C["More than 2 groups (> 2)"]

    B --> D{"Is the numerical variable Normal in BOTH groups AND are variances equal?"}
    D -- "Yes (Parametric)" --> E["Student's t-test"]
    D -- "No (Non-parametric)" --> F["Mann–Whitney U test"]

    C --> G{"Is the numerical variable Normal in ALL groups AND are variances equal?"}
    G -- "Yes (Parametric)" --> H["One-Way ANOVA"]
    G -- "No (Non-parametric)" --> I["Kruskal–Wallis test"]
```

* **2 Groups:**
  * **Normal distribution in both groups + equal variances (Parametric):** Use **Student's t-test** *(note: if variances differ while normality holds, Welch's t-test is used)*.
  * **Non-normal in at least one group (Non-parametric):** Use the **Mann–Whitney U test**.
* **More than 2 Groups ($> 2$):**
  * **Normal distribution across all groups + equal variances (Parametric):** Use **One-Way ANOVA** *(note: if even one group violates normality, we do not treat the full set as normal)*.
  * **Non-normal in at least one group (Non-parametric):** Use the **Kruskal–Wallis test**.

In short, **parametric tests** (*Student's t-test*, *ANOVA*) rely on distributional assumptions like normality and equal variance, whereas **non-parametric tests** (*Mann–Whitney U*, *Kruskal–Wallis*) rely on ranks and do not require normality.

---

### Pre-Test Checklist & Group Comparison Summary

Before choosing which test to run for a **Categorical vs. Numerical** relationship, we check:

1. **Number of categories (groups):** Whether the categorical variable has **2 groups** or **more than 2 groups**.
2. **Within-group normality (and sampling):** Check normality of the numerical variable **within each group** (referencing our normality methods above) and verify that observations are independent/sampled appropriately (such as simple random sampling / independent groups for ANOVA).
3. **Homoscedasticity (equal variances across groups):** Checked with **Levene's test**:
   * **$H_0$:** All groups have equal variances.
   * **$H_1$:** At least one group has a different variance.
   * **Decision rule:** If $p\text{-value} < 0.05$, we reject $H_0$ (evidence of unequal variances).

#### Hypotheses by Test Family

* **2 Groups — Student's t-test & Mann–Whitney U test:**
  * **$H_0$:** Group membership has no effect on the numerical variable (no difference between the two groups).
  * **$H_1$:** Group membership has an effect on the numerical variable (the two groups differ).
* **More than 2 Groups ($> 2$) — One-Way ANOVA & Kruskal–Wallis test:**
  * **$H_0$:** All groups are equivalent (group membership does not change the numerical values across groups).
  * **$H_1$:** At least one group differs in its numerical values compared to the others.

#### How the Test Statistics & Formulas Fit Together

In practice, libraries compute these statistics automatically, and each one compares **between-group signal** against **within-group variation/noise** (or ranks):

* **Student's t-test ($2$ groups, parametric):**
  $$t = \frac{\bar{x}_1 - \bar{x}_2}{s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}}$$
* **Mann–Whitney U test ($2$ groups, non-parametric):**
  $$U_1 = n_1 n_2 + \frac{n_1(n_1 + 1)}{2} - R_1$$
* **One-Way ANOVA ($> 2$ groups, parametric):**
  $$F = \frac{\text{MSB}}{\text{MSW}}$$
* **Kruskal–Wallis test ($> 2$ groups, non-parametric):**
  $$H = \frac{12}{N(N + 1)} \sum_{i=1}^{k} \frac{R_i^2}{n_i} - 3(N + 1)$$

#### Post-Hoc Tests ($> 2$ Groups)

When comparing more than two groups and we reject $H_0$ ($p\text{-value} < 0.05$), we know **at least one group differs**, but not **which specific pairs** differ. **Post-hoc tests** compare group pairs while controlling for multiple comparisons:

* **One-Way ANOVA:** **Tukey's HSD** is the standard go-to when assumptions hold (with **Games–Howell** as a helpful option if equal variances are violated).
* **Kruskal–Wallis:** **Dunn's test** with **Holm** or **Bonferroni** $p$-value adjustment.