# Regularization and Newton's Method

This chapter continues from [Machine Learning and Classification](05-classification.md). The lectures raised a practical problem: on some data, gradient ascent for logistic regression **did not converge**. They offered two responses. One changes the objective (**regularization**); the other changes the training algorithm (**Newton's method**). Both are covered below, along with what each can and cannot fix.

## Logistic regression in vector form

Training code needs the probabilities and the gradient for all n examples at once. Put each feature vector `x^(i)` (including the leading 1) into row i of the **design matrix** X. Row i times β is the score `x^(i)ᵀβ`, so all scores together are the vector `Xβ`. Apply the sigmoid element-wise:

```python
p = 1 / (1 + np.exp(-X @ beta))     # n probabilities, one per example
```

The gradient `Σ_i (y^(i)−p^(i)) x^(i)` is a weighted sum of feature vectors. Xᵀ has those same vectors as its columns, and multiplying a matrix by a vector produces a weighted sum of its columns:

```text
Xᵀ(y−p) = [x^(1) x^(2) … x^(n)] [y^(1)−p^(1), …, y^(n)−p^(n)]ᵀ
        = (y^(1)−p^(1))x^(1) + … + (y^(n)−p^(n))x^(n).
```

So the gradient is `X.T @ (y - p)`, and one ascent step is `beta = beta + alpha * X.T @ (y - p)`. With three coefficients, β and the gradient are both 3×1.

## The decision boundary is a line

The classifier switches labels where p=0.5. Solve for the points where this happens:

```text
1/(1+e^(−βᵀx)) = 0.5  ⇒  1+e^(−βᵀx) = 2  ⇒  e^(−βᵀx) = 1  ⇒  βᵀx = 0.
```

With `x=[1,x1,x2]ᵀ`, this is `β0+β1x1+β2x2=0`, a straight line in the (x1,x2) plane. A positive score puts a point on the p>0.5 side. Logistic regression bends probabilities through the sigmoid, but its boundary is still linear in the features. This limitation motivates [neural networks](07-neural-networks.md).

## Why training can fail to converge

Suppose one class sits entirely in the lower left and the other entirely in the upper right. Many lines separate them perfectly. Choose any separating line and scale β by a factor c>1. The boundary stays the same, every score moves further from zero, and every correct-class probability moves closer to 1. The log-likelihood therefore keeps increasing as ‖β‖ grows, never reaching a maximum at a finite β. Gradient ascent follows that increase indefinitely, so the coefficients never settle.

This is a property of the **objective**, not of the optimizer. Switching optimizers can change speed, but no method can converge to a maximum that does not exist. For separable data, the objective itself has to change.

## Regularization: penalize large coefficients

**Regularization** adds a penalty to the objective that grows with the size of β. In the lecture's form, for maximizing log-likelihood:

`max_β  log L(β) − γ‖β‖`, with γ>0.

- `log L(β)` rewards fitting the observed labels.
- `γ‖β‖` charges a cost for large coefficients. The strength γ sets the trade-off: γ=0 recovers the original problem, and larger γ pushes β toward zero harder.

On separable data, growing ‖β‖ now yields diminishing likelihood gains, which the penalty keeps charging for. The two forces balance at a finite β, so the optimum exists.

Regularization is a general technique, not specific to logistic regression. Linear regression with a penalty minimizes:

`L(β) = ½‖Xβ−y‖₂² + γ‖β‖`.

The penalty is **subtracted** when maximizing a reward and **added** when minimizing a loss. In both cases it pushes toward smaller coefficients.

**Supplementary note on the penalty.** The lecture wrote a general norm. A common choice is the squared 2-norm `γ‖β‖₂²` (ridge regression for linear models), which is differentiable everywhere and adds `2γβ` to the loss gradient. The 1-norm (lasso) tends to set some coefficients exactly to zero. Practitioners usually leave the intercept β0 unpenalized. Note also that γ here is unrelated to the discount factor γ in [MDPs](03-mdps.md).

## Newton's method as a root finder

Newton's method solves a different problem first: find x with `h(x)=0`.

Start from a guess x0. Near x0, replace the curve with its tangent line, which is easy to solve:

```text
tangent at x0:  y = h′(x0)(x−x0) + h(x0)
set y = 0:      h′(x0)(x−x0) = −h(x0)
                x1 = x0 − h(x0)/h′(x0).
```

x1 is where the tangent crosses the axis. Repeat from there:

`x_{i+1} = x_i − h(x_i)/h′(x_i)`.

Geometrically, each step slides down the tangent to the axis. When the curve is close to straight near the root, the tangent's crossing is close to the true root.

**Worked example: √2.** Take `h(x)=x²−2`, so `h′(x)=2x`, starting at x0=2:

| i | x_i | h(x_i) | h′(x_i) | x_{i+1} |
|---:|---:|---:|---:|---:|
| 0 | 2 | 2 | 4 | 1.5 |
| 1 | 1.5 | 0.25 | 3 | 1.41667 |
| 2 | 1.41667 | 0.00694 | 2.83333 | 1.414216 |

The true value is 1.414214. After three steps the answer is correct to about six digits. Near a simple root, Newton's method typically roughly **doubles the number of correct digits each step** (quadratic convergence), provided the start is close enough and h′ is not zero there. A start where h′(x)=0 makes the tangent horizontal, so the update divides by zero.

## Newton's method for optimization

An interior minimum or maximum of a smooth f has `f′(x)=0`. That turns an optimization into root finding: apply Newton's method to `h=f′`, whose derivative is `h′=f″`:

`x_{i+1} = x_i − α f′(x_i)/f″(x_i)`.

The lecture adds a step size α. Pure Newton uses α=1; a smaller α trades speed for caution. Compare gradient descent:

`x_{i+1} = x_i − α f′(x_i)`.

| | Gradient descent | Newton's method |
|---|---|---|
| Uses | first derivative only | first and second derivatives |
| Knows | which way is downhill | also how sharply the slope changes (curvature) |
| Cost per step | cheap | more expensive |
| Steps needed | often many | often few |

Dividing by f″ turns the step size into something the function itself determines. Where the curve is sharply bent (large f″), Newton steps cautiously; where it is flat (small f″), it steps boldly. Gradient descent applies the same α everywhere, which is why the [learning-rate analysis for x²](05-classification.md#learning-rate-why-a-large-step-can-fail) found that α>1 diverges.

**Worked example.** Minimize `f(x)=x−ln x` for x>0. Then `f′=1−1/x` and `f″=1/x²`, so with α=1:

`x_{i+1} = x_i − (1−1/x_i)x_i² = 2x_i − x_i²`.

Starting at 0.5, the iterates are 0.75, 0.9375, 0.99609, 0.9999847. The minimum is x=1. The distance to 1 goes 0.5, 0.25, 0.0625, 0.0039, 0.000015: each error is the square of the previous one.

**Caution.** Newton's method seeks any point where f′=0, so it can converge to a maximum or saddle point as easily as a minimum. For minimization, it moves downhill when f″>0. Gradient descent always moves downhill for a small enough step.

### Quadratics: one step from anywhere

For linear regression, `f(β)=½‖Xβ−y‖₂²`. The gradient is `Xᵀ(Xβ−y)` and the Hessian is `XᵀX`, derived in [Linear Algebra and Optimization](04-math-for-ml.md). One Newton step with α=1 from any β0 gives:

```text
β1 = β0 − (XᵀX)⁻¹ Xᵀ(Xβ0 − y)
   = β0 − β0 + (XᵀX)⁻¹Xᵀy
   = (XᵀX)⁻¹Xᵀy,
```

which is exactly the normal-equation solution. Newton's method is built from a quadratic approximation, and when f *is* quadratic the approximation is exact. This is why the lecture says Newton's method converges in one iteration for linear regression, regardless of the starting point.

## Many variables: the Hessian replaces f″

With a vector x, the gradient replaces f′ and the Hessian matrix `∇²f` replaces f″:

| | One variable | Many variables |
|---|---|---|
| Gradient descent | `x − αf′(x)` | `x − α∇f(x)` |
| Newton | `x − αf′(x)/f″(x)` | `x − α(∇²f(x))⁻¹∇f(x)` |

Dividing by a matrix means multiplying by its inverse. Computing that inverse explicitly is both **expensive** and **sensitive to numerical error**. Instead, name the step `z=(∇²f)⁻¹∇f` and multiply both sides by the Hessian:

`∇²f(x_k) z = ∇f(x_k)`.

That is a linear system, which `np.linalg.solve` handles directly without forming the inverse:

```python
z = np.linalg.solve(hessian, gradient)
x = x - alpha * z
```

This is the same advice as solving the normal equations with `np.linalg.solve(X.T @ X, X.T @ y)`.

**Supplementary: Newton's method for logistic regression.** Chapter 05's extension gives `∇ℓ=Xᵀ(y−p)` and `∇²ℓ=−XᵀWX`, where W is diagonal with entries `p_i(1−p_i)`. Maximizing ℓ with Newton's method gives:

`β ← β + (XᵀWX)⁻¹ Xᵀ(y−p)`, computed with `np.linalg.solve(X.T @ W @ X, X.T @ (y - p))`.

On separable data, this still diverges. As probabilities approach 0 or 1, W's entries approach 0, and XᵀWX approaches a singular matrix. A faster optimizer reaches the same nonexistent optimum faster; regularization is what repairs the objective. With a squared-norm penalty, the Hessian gains a `2γI` term and stays invertible.

## Sources and references

**Primary:** Prof. Nadim Saad, *CS 5100 Foundations of Artificial Intelligence*, Northeastern University, Silicon Valley Campus. These independent study summaries are based on student-provided lecture notes; they are not official course publications.

**Supplementary:** [UC Berkeley CS188 Online Textbook](https://inst.eecs.berkeley.edu/~cs188/textbook/).

- [Optimization](https://inst.eecs.berkeley.edu/~cs188/textbook/ml/optimization.html)
- [Logistic Regression](https://inst.eecs.berkeley.edu/~cs188/textbook/ml/logistic.html)

CS188 extensions and added teaching examples are supplementary explanations, not claims about what was taught in the Northeastern lectures.
