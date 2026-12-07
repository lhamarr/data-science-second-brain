## Univariate EDA: Central Tendency and Dispersion

Here we begin our statistical analysis of the dataset by examining each variable individually. To do this, we first compute summary metrics that condense the behavior of a variable into single representative numbers.

### 1. Measures of Central Tendency
Measures of central tendency summarize which quantitative value best represents the center of our data:

* **Mean ($\mu$ or $\bar{x}$):** Represents what each data point would equal if the total sum were distributed equally across all observations.
  * *Key trait:* Highly sensitive to extreme values (outliers).
* **Median:** The middle value that splits the sorted dataset in half—50% of the data falls below this point, and 50% falls above it.
  * *Key trait:* Robust and insensitive to outliers.
* **Mode:** The most frequently occurring value (or values) in the dataset. Useful for both numerical and categorical variables.

---

### 2. Measures of Dispersion (Spread)
Measures of dispersion tell us how spread out the data is—in other words, **how much we can trust our measures of central tendency** as a reliable summary:

* **Range:** The total span covered by the data, calculated as the difference between the maximum and minimum values ($\text{Max} - \text{Min}$).
  * *Key trait:* Extremely sensitive to outliers.
* **Variance ($\sigma^2$ or $s^2$):** The average of the squared differences from the mean. While mathematically essential for modeling and statistical inference, it is **not directly interpretable in the original context** because its units are squared (e.g., squared dollars or squared years).
* **Standard Deviation ($\sigma$ or $s$):** The square root of the variance. Because it returns to the **original units of our context**, it tells us, on average, how far individual observations deviate from the mean (our supposed representative number).



### Shape of a Distribution

Before diving deeper, let's understand what the **shape of a variable's distribution** means. Every variable has categories or numerical values—whether discrete or continuous—and we will call these **data**. Each data point has a certain probability of appearing:

* **X-axis:** Represents the value or category itself (for example, `"red"` or `120`).
* **Y-axis:** Represents its probability mass (or density)—how frequent or likely it is to observe that value.

When we plot this across all our data points, a curve or distribution shape emerges. What matters most is that if this shape takes a **bell curve** form—as we'll see below—it is an early indicator (though not proof on its own) that it may follow a very special distribution we call the **Normal distribution**, which will be crucial throughout this entire workflow.

![Normal distribution](images/normal-distribution.png)

### Chebyshev's Inequality vs. Empirical Rule

Using the standard deviation—for **any** distribution, whether normal or not—we can apply **Chebyshev's inequality** where $k$ is the number of standard deviations from the mean ($k > 1$ for a non-trivial lower bound). With this formula, we find that within $k$ standard deviations of the mean, there will be **at least** this proportion of data:

$$P(|X - \mu| < k\sigma) \ge 1 - \frac{1}{k^2}$$

#### Summary: Chebyshev's Inequality (Any Distribution)
* **$\pm 1$ standard deviation ($k = 1$):** At least $0\%$ of the data (the formula yields $1 - \frac{1}{1^2} = 0$, so it gives no lower guarantee beyond trivial bounds).
* **$\pm 2$ standard deviations ($k = 2$):** At least $75\%$ of the data ($1 - \frac{1}{2^2} = 0.75$).
* **$\pm 3$ standard deviations ($k = 3$):** At least $88.9\%$ of the data ($1 - \frac{1}{3^2} \approx 0.8889$).

#### Empirical Rule (68–95–99.7 Rule)
If the distribution is **Normal** (bell-shaped and symmetric), we can rely on tighter approximations around the mean:
* **$\pm 1$ standard deviation:** Approximately $68.3\%$ of the data.
* **$\pm 2$ standard deviations:** Approximately $95.4\%$ of the data.
* **$\pm 3$ standard deviations:** Approximately $99.7\%$ of the data.

### Shannon Entropy

**Shannon Entropy** measures uncertainty or diversity within a categorical variable. If all passengers on the Titanic belonged to 1st class, entropy would equal $0$ (complete certainty). Conversely, if observations are distributed evenly across all categories, entropy reaches its **maximum value**.

Entropy is defined as:

$$E = -\sum_{i=1}^{M} p_i \log_2\left(p_i\right)$$

where $M$ represents the number of categories and $p_i$ is the proportion of each category for $i = 1, \ldots, M$ (with $0 \log_2(0) = 0$ by convention).

#### Maximum Entropy
Maximum entropy occurs when all $M$ categories have the **exact same proportion** ($p_i = \frac{1}{M}$ for every category):

$$E_{\max} = \log_2(M)$$

* **Example:** If a variable has $M = 4$ categories with equal proportions ($p_i = 0.25$ each), the maximum entropy is $E_{\max} = \log_2(4) = 2$ bits.

