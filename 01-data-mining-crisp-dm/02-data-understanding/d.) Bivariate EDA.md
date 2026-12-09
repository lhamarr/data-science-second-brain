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

