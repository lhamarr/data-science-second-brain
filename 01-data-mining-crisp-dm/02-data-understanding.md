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

![Normal distribution](01-data-mining-crisp-dm/images/normal-distribution.png)

Chebyshev:
