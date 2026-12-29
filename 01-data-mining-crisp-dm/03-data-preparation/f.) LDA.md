# LDA — Supervised Dimensionality Reduction

`LDA` (Linear Discriminant Analysis) → **Dimensionality Reduction** → **Supervised**

It shares PCA's goal of reducing dimensions, but with a different objective. Here we look for a direction—a new variable—that summarizes two things about our observations. To make sense of that, we have to keep in mind that we are now in a supervised setting: there is a category variable that labels the data.

We want the projection onto this new axis to achieve two things:

- **Minimize within-class variance:** when we look at the projections, observations from the same class form tight, compact groups.
- **Maximize between-class variance:** those compact groups stay far apart from one another.

The payoff is having fewer variables while still keeping the information needed to tell the labels apart. From there, you can take one of two paths:

a. Use the reduced dataset to train a classification model.
b. Use LDA itself as a classifier for new observations.

## How LDA Works

### 1. Compute Class Means and the Global Mean

Start with your observations as vectors containing the $p$ features of the dataset. For each group defined by the labels, compute its mean, and also compute the global mean across all observations:

- **Class $c$ mean:**
  $$\mu_c = \frac{1}{N_c} \sum_{x \in D_c} x$$

  | Symbol | Meaning |
  |:---:|---|
  | $\mu_c$ | Mean or centroid of class $c$. |
  | $\mu$ | Greek letter mu, representing a mean. |
  | $c$ | Identifier for a class. |
  | $N_c$ | Number of observations belonging to class $c$. |
  | $\sum$ | Summation: adds multiple values together. |
  | $x$ | A single observation or feature vector. |
  | $\in$ | Belongs to. |
  | $D_c$ | Set of observations belonging to class $c$. |
  | $\frac{1}{N_c}$ | Scaling factor that computes the average by dividing by the class count. |

- **Global mean:**
  $$\mu = \frac{1}{N} \sum_{i=1}^{N} x_i$$

  | Symbol | Meaning |
  |:---:|---|
  | $\mu$ | Global mean across all observations. |
  | $N$ | Total number of observations in the dataset. |
  | $\sum$ | Summation: adds multiple values together. |
  | $i$ | Index identifying each observation. |
  | $x_i$ | The $i$-th observation. |
  | $\frac{1}{N}$ | Scaling factor that computes the average by dividing by the total count. |

![Biplot centroids](images/lda1.png)

Here you can see the class centroids alongside the overall center.

### 2. Measure Scatter Matrices

- **Within-class scatter ($S_W$):** how spread out each group is around its own centroid.

  $$S_W = \sum_{c=1}^{C} \sum_{x \in D_c} (x - \mu_c)(x - \mu_c)^T$$

- **Between-class scatter ($S_B$):** how far apart the class centroids are from the global mean.

  $$S_B = \sum_{c=1}^{C} N_c (\mu_c - \mu)(\mu_c - \mu)^T$$

Both $S_W$ and $S_B$ are matrices: their main diagonals hold the variance of each feature, and the off-diagonal entries hold the covariances between features.

### 3. Project, Maximize Fisher's Criterion, and Solve for Axes

The projection of the dataset onto a projection matrix $W$ is:

$$Z = X W$$

- $X$: observations (rows)
- $W$: projection axes/vectors
- $Z$: projected data

To compute the within- and between-class scatter of the projected observations along a direction $w$, we use:

$$w^T S_B w$$

$$w^T S_W w$$

> **Note:** Sandwiching $S_W$ or $S_B$ between $w^T$ and $w$ turns matrices into scalars that measure the dispersion of the **projected** observations.

We combine those two quantities into Fisher's criterion:

$$J(w) = \frac{w^T S_B w}{w^T S_W w}$$

This is a maximization problem: find the direction $w$ that pushes the numerator as large as possible and the denominator as small as possible.

Taking the derivative of $J(w)$ with respect to $w$ and setting it to $0$ leads to the generalized eigenvalue problem, which (when $S_W$ is invertible) can be written as:

$$S_W^{-1} S_B w = \lambda w$$

Letting $A = S_W^{-1} S_B$, this matches the eigenvalue/eigenvector structure seen in PCA:

$$A w = \lambda w$$

- $A = S_W^{-1} S_B$: matrix combining between-class and within-class scatter.
- $w$: unknown vector (eigenvector / projection direction).
- $\lambda = \frac{w^T S_B w}{w^T S_W w}$: eigenvalue (Fisher ratio measuring separation along that direction).

Using linear algebra, maximizing Fisher's criterion reduces to solving the eigenvalue/eigenvector problem for $S_W^{-1} S_B$ (or $S_B w = \lambda S_W w$) and picking the eigenvectors paired with the largest eigenvalues as the projection axes.

![LDA projection](images/lda2.png)

![LDA decision boundaries](images/lda3.png)

## Assumptions for Applying LDA

- **Multivariate normality within each class:** assumes each category behaves like a Gaussian cloud across dimensions.
- **Homoscedasticity (shared covariance matrix):** assumes all classes share the same shape, relative spread, and feature correlations ($\Sigma_1 = \Sigma_2 = \dots = \Sigma_C = \Sigma$).
- **Conditional independence of observations:** assumes each row is independent, with no unmodeled time autocorrelation or clustering.
- **Continuous variables and coherent scale:** assumes a continuous numeric space where means and geometric distances make sense, rather than arbitrary codes.
- **No perfect collinearity / sufficient rank:** duplicate features or exact linear combinations make the within-class scatter matrix rank-deficient and numerically unstable.
