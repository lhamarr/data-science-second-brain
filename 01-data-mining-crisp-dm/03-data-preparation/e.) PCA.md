# PCA — Linear — Unsupervised

PCA (Principal Component Analysis) is a dimensionality reduction technique (the more columns/variables we have, the higher the dimensions we are working in). When we apply PCA, the goal is to go from having $n$ variables to having far fewer variables while keeping as much of the information (variance) from our original variables as possible.

---

## What is it useful for?

- Reducing large datasets.
- Visualizing high-dimensional data.
- Mitigating redundancy and noise from variables that explain almost the same thing.
- Preparing the dataset so that training models is computationally cheaper (preprocessing).

---

## When is it worth using?

| Scenario | Worth using PCA? |
| :--- | :---: |
| Strong multicollinearity and using ML models sensitive to it | **Yes** |
| Strong multicollinearity and using non-sensitive models (e.g., tree-based models) | **No** |
| Datasets with high dimensionality and noise | **Yes** |
| Small datasets | **No** |

### Cases worth explaining

- **Initial EDA:** It is worth using when we want to visualize data in plottable dimensions (we will explain these plots later), all for the purpose of doing an initial exploration of the data's behavior.
- **Non-linear relationships:** PCA only works for *(linear relationships — finish this thought as needed)*.

---

## How does it work?

Before explaining it, it is important to clarify that PCA works ideally with **numerical variables**. If we have categorical variables, even though we could apply PCA by encoding them, we must keep certain criteria in mind before choosing which variables we want to reduce. **WE choose which variables to reduce.**

- **Are there few categories, and do they have a real order?** → Use them in PCA.
- **Do you only want to check later if this variable helps separate natural groups?** → Use them in PCA.

---

## The 5 Steps of PCA

### 1. Center and Standardize

We start with an initial matrix $X$ where rows are the observations in the dataset and columns are the variables. We subtract the mean from each variable, and if they are in different units, we divide by their standard deviation. This ensures each column ends up with a mean of $0$ and a variance of $1$, guaranteeing that no column weighs more just because of its scale. Graphically, even though we cannot see it in high dimensions, this moves the cloud of points to the origin, making later calculations easier.

$$Z_{ij} = \frac{X_{ij} - \mu_j}{\sigma_j}$$

---

### 2. Compute the Covariance Matrix

Using the centered matrix, we compute the covariance matrix $\Sigma$:

$$\Sigma = \frac{1}{n - 1} Z^\top Z$$

- $Z$ = centered (and standardized) matrix
- $n$ = number of rows (observations)
- $p$ = number of columns (variables)

The **main diagonal** of this matrix contains the variance of each variable. **Off the diagonal** are the covariances between variables (positive numbers for positive relationships, negative numbers for negative relationships, and numbers close to $0$ mean no linear relationship between them).

---

### 3. Solve for Eigenvectors and Eigenvalues

We want to find a vector onto which we can "flatten" (project) the data from the other dimensions. Here a problem arises: there are infinitely many vectors, with countless directions and lengths. So how do we solve this?

First, think about what we want to find: **a vector where, once we project the data onto it, the projected points have the highest possible variance**, because that indicates it retained the greatest amount of information.

#### Key PCA Formulas

- Projection (scores):
$$s = Z w$$

- Variance of the scores in direction $w$:
$$w^\top \Sigma w = \text{Var}(s)$$

Where:
- $s$ = all the points projected onto $w$
- $w$ = the vector we are currently analyzing
- $Z$ = centered and standardized matrix
- $\Sigma$ = covariance matrix

To find the vector (or vectors) $w$ with the highest variance, we use **Lagrange multipliers** with the following formula:

- Lagrangian (maximizing variance subject to $w^\top w = 1$, comparing only unit-length vectors so that the projected dispersion follows the same rules for every vector and the comparison is fair):

$$\mathcal{L}(w, \lambda) = w^\top \Sigma w - \lambda (w^\top w - 1)$$

This Lagrange formulation gives us pairs:

$$(w_1, \lambda_1),\ (w_2, \lambda_2),\ (w_3, \lambda_3),\ \dots,\ (w_p, \lambda_p)$$

that satisfy the equation below:

- Taking the derivative with respect to $w$ and setting it equal to $0$:

$$2\Sigma w - 2\lambda w = 0 \implies \Sigma w = \lambda w$$

This formula tells us that the vectors we found are special vectors—why? Normally, when we multiply a vector by the covariance matrix, it changes both its direction and its magnitude. However, the ones we found with Lagrange are **eigenvectors**:

- **Eigenvector ($w$):** A vector that, when multiplied by the covariance matrix, only changes its magnitude (not its direction).
- **Eigenvalue ($\lambda$):** Indicates how much the eigenvector was stretched when multiplied by the covariance matrix; in this case, it is interpreted as the **variance**.

The idea is to sort all the pairs found by Lagrange from highest to lowest based on their eigenvalues. We call them **Principal Components** ($PC_1, PC_2, \dots, PC_i$), and those are the best $w$ vectors for PCA (dimensionality reduction).
## PCA (Principal Component Analysis)

> **Note:** All principal components are mutually orthogonal (perpendicular to each other).

### Visual Intuition

![PCA centered data and components](images/pca1.png)

This plot shows centered data (simulating a 2D dataset, since we cannot directly visualize more than 3 columns) along with the principal components, indicating their directions and how much variance they explain.

![PCA 2D projection](images/pca2.png)

In most real-world cases, data starts in more than 3 dimensions. After running PCA and keeping only two principal components, we can project and visualize the observations in 2D—one of the main practical uses of the technique.

We can also overlay the original variables onto this projection (a **biplot**). Principal components are new axes built as linear combinations of the original features (not raw features themselves), and the arrows show where each original variable points in that space.

![PCA biplot](images/pca3.png)

#### Reading Arrows (*Loadings*) and Points
* **Long arrows:** Variables with higher contribution to those PCs.
* **Arrows pointing in the same direction:** Positively correlated variables.
* **Opposite arrows:** Negatively (inversely) correlated variables.
* **Point–arrow relationship:**
  * An observation aligned with an arrow tends to have a **high value** in that original variable.
  * An observation opposite to an arrow tends to have a **low value**.

---

### How Many Principal Components Should I Keep?

#### 1. Kaiser Criterion ($\lambda > 1$)
Every principal component has a corresponding eigenvalue ($\lambda$), which represents the variance of the data projected onto that component—not directly the percentage of variance explained, though both move positively together (higher $\lambda$ means more variance captured toward 100%).

![Kaiser criterion](images/kaiser.png)

Under Kaiser's rule, you keep components with $\lambda > 1$ (valid on standardized/correlation-based PCA). Avoid relying on it rigidly when:
* Data is **not standardized**.
* There are **many variables**.
* There are **very few variables**.
* Many eigenvalues sit **just below 1** (borderline cases).

#### 2. Scree Plot (Elbow Criterion) & Cumulative Variance Threshold (80%–90%)
In a scree plot, principal components go on the x-axis and their eigenvalues ($\lambda$)—or variance explained—go on the y-axis. The **elbow** is the point where the drop stops being steep and flattens out; keeping components beyond it mostly adds noise.

![Elbow / scree plot](images/codo.png)

Because real-world elbow plots are often ambiguous, pair them with a **cumulative explained variance threshold** (commonly **80%–90%**): keep the minimum number of components needed to reach your chosen cutoff.