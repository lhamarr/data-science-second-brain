## Scaling and Normalization

Many machine learning models and data preparation techniques base their calculations on **distances between observations**. However, this creates a problem when variables have very different scales. Imagine three points where the first coordinate is age and the second is income:

* $A = (26,\ 1{,}500{,}000)$
* $B = (40,\ 1{,}600{,}000)$
* $C = (60,\ 1{,}600{,}000)$

Without scaling, the model will practically ignore differences in the first coordinate (`age`), because the second (`income`) has much larger magnitudes and dominates the distance calculation. In data science, **a larger numeric magnitude does not imply greater real-world importance**.

---

### When NOT to Scale

Before applying any scaler, review these questions. If you answer **yes** to any of the following, **do not scale**:

* Do you need to keep the **original units** so the model or analysis remains directly interpretable?
* Are the variables **already in the same units** and comparable ranges?
* Are you using a model that **does not rely on distances** or magnitudes (e.g., Decision Trees, Random Forest, or XGBoost)?
* Do variables have vastly different **variances** that reflect meaningful signal versus nearly constant or noisy columns (especially in distance-based methods or **PCA**, where forcing equal variance can give artificial weight to uninformative features)?

You should also avoid scaling these types of variables:

* Target variable ($y$) — except in specific cases where a model-dependent transformation applies.
* Categorical variables or codes/identifiers (such as `id`).
* Binary variables (e.g., `0` and `1`).

*(In general, scaling is applied to continuous or wide-range discrete numeric variables).*

---

### Scaling Techniques

#### 1. Min-Max Scaling (`MinMaxScaler`)
Linearly transforms data so that the minimum value maps to `0`, the maximum maps to `1`, and all other values preserve their relative positions within that interval:

$$x_{\text{norm}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

* **When to use it:** When there are no severe *outliers* and you need values bounded to a fixed range (such as `[0, 1]`).

#### 2. Standardization / Z-Score (`StandardScaler`)
Centers the data by subtracting the mean and dividing by the standard deviation, resulting in a variable with a mean close to `0` and a standard deviation/variance close to `1`:

$$x_{\text{standardized}} = \frac{x - \bar{x}}{s}$$

Where $\bar{x}$ is the sample mean and $s$ is the sample standard deviation of the variable.

* **When to use it:** When data follows an approximately normal or symmetric distribution and the algorithm requires centered features in standard deviation units.

#### 3. Robust Scaling (`RobustScaler`)
Works similarly to standardization, but instead of using the mean and standard deviation, it uses the **median** ($Q_2$) and the **interquartile range** ($\text{IQR} = Q_3 - Q_1$):

$$x_{\text{robust}} = \frac{x - Q_2}{Q_3 - Q_1}$$

* **When to use it:** When data contains *outliers* or skewness, since the median and $\text{IQR}$ are much less sensitive to extreme values. Keep in mind that this method does not directly preserve the original relationship between mean and standard deviation.

> **Note on distribution shape:** None of these scaling methods change the **shape** of the distribution (if it is skewed, it stays skewed). To reduce skewness or change the distribution shape, use non-linear transformations such as the **natural logarithm** (`log` / `log1p`), Box-Cox, or Yeo-Johnson.

---

### Covariance Matrix and Impact of *Outliers*

In a **covariance matrix**, the main diagonal shows the **variance** of each variable, and the off-diagonal entries show the **covariance** between pairs of variables. If one variable has a much larger variance than another, it can dominate variance- or distance-based calculations.

* **`MinMaxScaler`:** By setting the ceiling to `1`, an extreme *outlier* gets pinned at `1` and forces the rest of the observations into a very narrow range, compressing the visible separation among normal data points.
* **`StandardScaler`:** An *outlier* inflates the standard deviation, so dividing by it shrinks the relative dispersion of normal observations.
* **`RobustScaler`:** By relying on the median and $\text{IQR}$, it better isolates the effect of the *outlier* on the center and scale of the bulk of the data, avoiding artificial compression of the rest of the distribution.

![Distributions](images/distribuciones.png)

![Covariance Matrix](images/covarianzas.png)