## Normality Tests

From this point onward in our workflow, checking whether a variable aligns with the Normal distribution is often key to guiding analytical decisions, as many traditional procedures and statistical choices branch depending on how normality behaves. For that reason, here I explain the methods I use to evaluate whether there is evidence against normality—or whether a Normal model is a reasonable working assumption—in a given context.

### A. Normality Tests

Statistical normality tests can only point in one of two directions: either there is evidence against normality (we reject $H_0$), or **we do not have enough evidence to reject normality** (we fail to reject $H_0$). Because failing to reject $H_0$ does not *prove* that the data is Normal, hypothesis tests are never the only tool we use.

#### Shapiro–Wilk Test (typically used for smaller samples, e.g., $n < 50$)
* **$H_0$:** The sample comes from a Normal distribution.
* **$H_1$:** The sample does not come from a Normal distribution.
* **Decision rule:** If $p\text{-value} < 0.05$, we reject the null hypothesis $H_0$ (evidence against normality).

#### Kolmogorov–Smirnov Test (used for larger samples)
* **$H_0$:** The sample comes from a Normal distribution.
* **$H_1$:** The sample does not come from a Normal distribution.
* **Decision rule:** If $p\text{-value} < 0.05$, we reject the null hypothesis $H_0$ (evidence against normality).

---

### B. Graphical Evidence

Failing to reject $H_0$ only means we lack evidence to rule out normality—it does not confirm it. To build stronger intuition about whether a Normal model is reasonable, we combine formal tests with visual diagnostics.

#### QQ-Plots (Quantile–Quantile Plots)
* 🟢 **Straight or nearly straight line:** Positive signal for normality.
* 🔴 **Curved or "banana-shaped" pattern:** Negative signal for normality (deviations in location, spread, skewness, or tail behavior).

![QQ-Plot Normal](images/normarqq.png)

![QQ-Plot Non-Normal](images/-normalqq.png)

#### Boxplots
A boxplot can also help us spot clues about normality by focusing on two key features:
* The box and whiskers appear reasonably symmetric around the center.
* The mean and the median are roughly close to each other.

![Boxplot Normal](images/normalboxplot.png)

![Boxplot Non-Normal](images/-normalboxplot.png)

#### Histograms
We fit a theoretical Normal distribution curve over the empirical distribution of the data and compare them:
* 🟢 **Empirical distribution closely matches the fitted Normal curve:** Positive signal for normality.
* 🔴 **Curves differ noticeably:** Negative signal for normality.