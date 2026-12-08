## Theoretical Distributions

Graphically, the distribution of our data follows a specific shape that we can visualize as a smooth curve. In this context, **theoretical probability distributions** represent idealized mathematical curves that follow a defined probabilistic behavior. Depending on the nature of the variable, we can select one of these distributions and fit its parameters to match the shape of our empirical data.

### Why Fit a Theoretical Distribution?

1. **Better Data Summarization:** A single metric like the mean often loses too much structural information. By fitting a probability distribution, we summarize the overall shape and behavior of the data using just a few parameters.
2. **Synthetic Data Generation:** We can generate realistic simulated data grounded in the probabilistic pattern captured by the fitted distribution.
3. **Probability and Quantile Estimation:** Once fitted, the curve allows us to calculate the probability of observing values within specific ranges or to estimate exact quantiles (e.g., percentiles).

---

### How to Choose and Validate a Distribution

There are many probability distributions available, so how do we choose the right one? To illustrate the selection criteria, let us look at three of the most fundamental distributions in statistics (**Beta**, **Gamma**, and **Normal**).

#### Step 1: Filter by Domain Context and Variable Support
First, we ask which distribution makes the most sense given the real-world context and boundaries of the variable:

* **Beta Distribution:** Used when the data is bounded between two values, typically $[0, 1]$. It is especially useful for percentages, rates, and proportions—such as task completion progress, click-through rates (CTR), defect rates, or the proportion of approved samples. Its shape is highly flexible: data concentration can sit in the center or shift toward the left or right boundary.
* **Gamma Distribution:** Used when there is only a lower bound at zero, $[0, +\infty)$—meaning negative values cannot occur. Examples include monetary amounts or waiting times, where there is no strict upper ceiling, but values cannot drop below zero. Typically, most observations cluster on the left (smaller values) with a long right tail extending toward larger values.
* **Normal Distribution:** Can the variable take negative values, and does its shape look balanced and symmetric around a central value? If so, the **Normal** distribution is the natural candidate.

The goal of this first step is to narrow the options down to **3 or 4 reasonable candidates** before moving forward. Below is a reference table of the most common continuous distributions used in practice:

| Distribution | Support / Range | Typical Workplace Use | Key Intuition |
| :--- | :--- | :--- | :--- |
| **Normal (Gaussian)** | $(-\infty, +\infty)$ | Measurement errors, large-sample averages, variables balanced around a center | Symmetric bell curve; most values cluster near the mean and extreme values drop off quickly |
| **Log-normal** | $(0, +\infty)$ | Incomes, prices, transaction amounts, file sizes, right-skewed response times | Taking the logarithm of the variable yields a Normal distribution; ideal for positive values with a right tail |
| **Gamma** | $(0, +\infty)$ | Waiting times, process durations, claim amounts, cumulative rainfall or demand | Flexible for positive skewed variables; ranges from sharp decay near zero to more bell-like shapes |
| **Exponential** | $[0, +\infty)$ | Time between event arrivals (customers, tickets, calls) or simple memoryless lifetimes | Special case of the Gamma distribution; memoryless property (elapsed time does not affect remaining wait time) |
| **Weibull** | $[0, +\infty)$ or shifted $\ge \gamma$ | Equipment/component reliability and failure times, survival analysis, wind speeds | Models decreasing, constant, or increasing failure/hazard rates over time |
| **Beta** | $[0, 1]$ (or bounded) | Conversion rates, percentages, proportions, prior distributions in Bayesian models | Lives on a bounded interval; very flexible for modeling ratios or fractions between $0$ and $1$ |
| **Student's t** | $(-\infty, +\infty)$ | Small-sample inference, symmetric variables with heavier tails than the Normal | Resembles the Normal distribution but with heavier tails (higher propensity for extreme values) |
| **Continuous Uniform** | $[a, b]$ | Simulations, base random number generation, scenarios where all values in a range are equally likely | Constant density across $[a, b]$ and zero outside the interval |

#### Step 2: Parameter Fitting with `fit()`
In Python (e.g., via `scipy.stats`), the `.fit()` method estimates the parameters of each candidate distribution so that the theoretical curve matches our empirical data as closely as possible. However, **a close visual match alone does not guarantee that the model is valid or useful yet**.

#### Step 3: Goodness-of-Fit Evaluation with QQ-Plots
Finally, we evaluate each candidate using a **Quantile-Quantile Plot (QQ-Plot)**. In simple terms, if the plotted points follow a straight reference line—it does not need to be mathematically perfect—the distribution explains the data well. If the points curve away sharply at the ends, the distribution fails to capture the tails properly and should be discarded.

![Normal distribution](images/normal-qqplots-teorical-ajustes.png)