### Linear Regression (Brief Overview)

**Linear regression** is a supervised statistical/predictive model used to estimate a **dependent variable** ($Y$, the target we want to predict or explain) from one or more **independent variables** ($X$, the predictors or features).

* **Simple Linear Regression:** Uses a single predictor ($X$) to fit the best-fitting **straight line**.
* **Multiple Linear Regression:** Uses multiple predictors ($X_1, X_2, \dots, X_p$) to fit the best-fitting **plane or hyperplane**.

#### Model Equations
For **simple linear regression**:

$$\hat{y}_i = \beta_0 + \beta_1 x_i$$

For **multiple linear regression**:

$$\hat{y}_i = \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \dots + \beta_p x_{ip}$$

* **$\beta_0$ (Intercept):** The expected value of $Y$ when all predictors equal $0$ (though $x = 0$ may not always have a practical meaning in context).
* **$\beta_j$ (Slope / Coefficient):** The expected change in $Y$ for a **one-unit increase** in $X_j$, holding the other predictors constant in the multiple case.

#### How the "Best" Line/Hyperplane Is Chosen (OLS)
For each observation $i$, the residual (prediction error) is $e_i = y_i - \hat{y}_i$. We square the residuals so positive and negative errors do not cancel each other out and penalize larger errors more heavily. **Ordinary Least Squares (OLS)** finds the coefficients that minimize the **Sum of Squared Residuals (SSR / RSS)**:

$$\min_{\beta_0, \beta_1, \dots, \beta_p} \sum_{i=1}^{n} \left(y_i - \hat{y}_i\right)^2$$

*(We establish this baseline first because when predictors in a multiple regression are strongly correlated with each other—**multicollinearity**—estimating and interpreting these $\beta_j$ coefficients becomes unstable).*

### Multicollinearity vs. Redundancy

* **Redundancy:** Occurs when a column/variable in a dataset carries essentially the same information as other variables or can be inferred/derived from them—it is a property of the dataset / feature set.
* **Multicollinearity:** A statistical symptom in a multiple linear regression model where an independent variable is correlated with one or more other independent variables, adding noise to the estimated $\beta$ coefficients without contributing distinct predictive value.

These two concepts are closely related: redundant features often lead to multicollinearity, though the focus shifts from **information overlap in the dataset** to **coefficient instability in the regression model**.

#### Detecting Multicollinearity
We typically start with a visual overview of pairwise relationships across predictors using a **correlation heatmap** to spot suspicious pairs—ignoring the main diagonal, since each variable correlates with itself ($1.0$).

![Correlation Heatmap](sospechosas/residuos.png)

In practice, we distinguish two angles:
* **Baseline / Essential Multicollinearity:** Comes from collinearity already present among the original predictors (handled with VIF, dropping/combining variables, or feature engineering).
* **Structural Multicollinearity:** Arises when we create new terms from existing variables—such as interaction or polynomial/quadratic terms—addressed primarily through **mean centering**.

#### Variance Inflation Factor (VIF)
**VIF** acts as a stability gauge for each estimated $\beta$ coefficient: the more strongly a predictor correlates linearly with other predictors, the higher its VIF:

$$\text{VIF}_i = \frac{1}{1 - R_i^2}$$

$$R^2 = 1 - \frac{\text{SSR}}{\text{SST}}$$

$$\text{SST} = \sum (y_i - \bar{y})^2$$

$$\text{SSR} = \sum (y_i - \hat{y}_i)^2$$

*(Note: In computing $\text{VIF}_i$, $R_i^2$ measures how well predictor $X_i$ is explained by the other predictors; $\text{SSR}$ and $\text{SST}$ are shown here as the standard residual and total sum-of-squares notation).*

Rule-of-thumb benchmarks:
* **$\text{VIF} = 1$:** Zero collinearity (the variable is independent/unique).
* **$\text{VIF} > 5$:** Concerning (moderate redundancy/collinearity).
* **$\text{VIF} > 10$:** Red alert! High instability; the predictor behaves almost like an "echo" of others and should be addressed.

**Iterative elimination workflow:** Compute the VIF across predictors, drop **only the single highest-VIF predictor**, recalculate VIFs for the remaining predictors, and repeat until the stability criterion is met.

#### Decision Criteria: Keep vs. Drop
* **Conservative criterion ($\text{VIF} < 5$):** Common in stricter inferential/academic settings; a value like $5.10$ is considered outside the threshold and typically dropped or transformed.
* **Flexible criterion ($\text{VIF} < 10$):** Common in engineering or predictive modeling where a value like $5.10$ is often acceptable and manageable.
* **Domain / Theoretical criterion:** If a core research question focuses on how a specific variable affects the target (for example, engine power on fuel efficiency / `mpg`), we do not blindly drop it over a borderline difference like $0.10$ in VIF.

#### Feature Engineering & Mean Centering
Dropping a variable is not the only path. When two collinear variables carry meaningful joint information—such as `Horsepower` and `Weight`—we can combine them via arithmetic operations (sum, product, ratio, etc.), such as a power-to-weight ratio:

$$\text{Ratio\_HP\_Weight} = \frac{\text{Horsepower}}{\text{Weight}}$$

For **structural multicollinearity** when creating new terms, **mean centering** subtracts the mean from the base variables first:

$$X_{\text{centered}} = X_i - \bar{X}$$

and then builds the new term from those centered columns. Shifting the mean to $0$ helps reduce structural collinearity and lower VIF among those terms.

#### Natural Log Transformation
We apply a natural logarithm transformation to a strictly positive variable ($X > 0$):

$$X' = \ln(X)$$

as a separate step when a positive variable has **strong right-skewness** and its variance/scale could introduce noise or distort a regression model.

#### End-to-End Practical Workflow
1. **Compute VIF** across predictors.
2. **Evaluate business/domain importance** for variables with high VIF.
3. **Drop** non-essential high-VIF variables; if a variable **is important**, either **combine it** with another variable or **keep it** and manage collinearity according to the modeling goal.
4. **Apply mean centering** when creating combined/interaction/quadratic terms, then **re-check VIF**.
5. **Assess net value** if VIF remains high after centering—keep the new feature only if it adds real signal rather than noise.
6. **Apply $\ln(X)$** as a separate step for positive variables with strong right-skewness that may affect the regression model.