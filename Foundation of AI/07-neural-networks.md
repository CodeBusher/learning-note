# Neural Networks and Backpropagation

Linear and logistic regression struggle with complex, non-linear data. Linear regression predicts a straight-line (or flat-plane) relationship, and logistic regression's decision boundary is a line (see [Regularization and Newton's Method](06-newtons-method.md#the-decision-boundary-is-a-line)). A **neural network** builds a more flexible model by composing many simple pieces. This chapter builds one step by step, then derives how to train it.

## Hidden features: the house-price picture

Predict a house's price from three inputs: x1 = size, x2 = zip code, x3 = number of rooms. Buyers don't really pay for "zip code"; they pay for things the inputs *suggest*, such as nearby grocery stores, the school district, and how many people live in the area. These intermediate quantities are **hidden features**: never observed directly, but computable from the inputs.

Model each hidden feature as its own weighted sum of the inputs. Write `z_i^[j]` for the i-th **hidden unit** (or **neuron**) in layer j:

```text
z1^[1] = w11^[1] x1 + w12^[1] x2 + w13^[1] x3 + b1^[1]     (grocery stores)
z2^[1] = w21^[1] x1 + w22^[1] x2 + w23^[1] x3 + b2^[1]     (school district)
z3^[1] = w31^[1] x1 + w32^[1] x2 + w33^[1] x3 + b3^[1]     (people living there)
z4^[1] = w41^[1] x1 + w42^[1] x2 + w43^[1] x3 + b4^[1]     (green spaces)
```

Weight `w_ik^[j]` connects input k to unit i of layer j. The **bias** `b_i^[j]` is a constant offset; the lecture describes it as accounting for unobserved features. Every input feeds every unit, so the layer is **fully connected**.

The four equations stack into one matrix equation:

`z^[1] = W^[1] x + b^[1]`, with dimensions `(4×1) = (4×3)(3×1) + (4×1)`.

Row i of W^[1] holds unit i's weights. A useful rule: **W^[j] has one row per unit in layer j and one column per unit (or input) feeding it.**

Add a second hidden layer of 3 units (e.g. "safety") on top of the first, then a single output for the price:

```text
z^[2] = W^[2] z^[1] + b^[2]     (3×1) = (3×4)(4×1) + (3×1)
ŷ     = W^[3] z^[2] + b^[3]     (1×1) = (1×3)(3×1) + (1×1)
```

## Why stacking linear layers is not enough

Substitute each layer into the next:

```text
ŷ = W^[3] z^[2] + b^[3]
  = W^[3](W^[2] z^[1] + b^[2]) + b^[3]
  = W^[3]W^[2](W^[1]x + b^[1]) + W^[3]b^[2] + b^[3]
  = (W^[3]W^[2]W^[1]) x + (W^[3]W^[2]b^[1] + W^[3]b^[2] + b^[3])
  =        W        x +                  b.
```

The product of the weight matrices is just one 1×3 matrix W, and the collected biases form one number b. **Three linear layers collapse into a single linear model**, which is plain linear regression. Depth adds nothing unless something non-linear sits between the layers.

## Activation functions add the non-linearity

Apply a non-linear function g **element-wise** after each linear step. Its outputs are called **activations**, written `a^[j]`:

```text
z^[1] = W^[1] x   + b^[1],    a^[1] = g1(z^[1])
z^[2] = W^[2] a^[1] + b^[2],  a^[2] = g2(z^[2])
z^[3] = W^[3] a^[2] + b^[3],  ŷ    = g3(z^[3])
```

Calculating these from input to output is the **forward pass**. Written as one expression, the network is a nested composition:

`ŷ = g3(W^[3] g2(W^[2] g1(W^[1]x + b^[1]) + b^[2]) + b^[3])`.

Because g bends between layers, the substitution that collapsed the stack above no longer works.

Common activation functions:

| Name | Formula | Shape |
|---|---|---|
| ReLU (rectified linear unit) | `max(x, 0)` | zero for negatives, identity for positives: a hinge |
| GeLU | smooth approximation of ReLU | like ReLU with a rounded corner |
| Sigmoid | `1/(1+e^(−x))` | S-curve into (0,1) |
| SiLU | `x·σ(x)` | smooth, ReLU-like, slightly negative dip |

The house-price scatter in the lecture was flat near zero and then rose linearly. A single ReLU produces exactly that hinge, while sums of shifted ReLUs can trace more complicated piecewise-linear curves.

**Choosing the output activation** depends on what ŷ must be:

- Binary classification (spam/not spam): sigmoid, so ŷ is a probability in (0,1).
- House price: ReLU, so predictions are never negative.
- Temperature: a linear (identity) output, since any real number is allowed.

## Training: choose weights that minimize a loss

The unknowns are all the W^[j] and b^[j]. As before, "best" is defined by a loss function:

- Linear regression used `½‖Xβ−y‖₂²`.
- Logistic regression used the negative log-likelihood.

The convention is to **minimize**. Most software packages are written as minimizers, and maximizing f is the same as minimizing −f. That is why log-likelihood appears with a minus sign as cross-entropy loss.

### The lecture's network: happy or unhappy

A binary classifier with four input features, labels happy=1 and unhappy=0. It has one hidden layer of 3 sigmoid units and a single sigmoid output unit:

```text
z^[1] = W^[1] x + b^[1]      (3×1) = (3×4)(4×1) + (3×1)
a^[1] = σ(z^[1])             (3×1), σ applied to each entry
z^[2] = W^[2] a^[1] + b^[2]  (1×1) = (1×3)(3×1) + (1×1)
ŷ     = σ(z^[2])             (1×1)
```

Writing out every dimension first is the lecture's recommended habit: most bugs in network code are shape mismatches.

Candidate losses over a dataset `{(x^(i), y^(i))}`, i=1…n:

| Loss | Formula |
|---|---|
| Mean squared error (MSE) | `(1/n) Σ_i (ŷ^(i) − y^(i))²` |
| Mean absolute error | `(1/n) Σ_i |ŷ^(i) − y^(i)|` |
| Cross-entropy | `−Σ_i [y^(i) ln ŷ^(i) + (1−y^(i)) ln(1−ŷ^(i))]` |

The lecture chose MSE to keep the derivation simple:

`min over W^[1], W^[2], b^[1], b^[2] of L = (1/n) Σ_i (ŷ^(i) − y^(i))²`.

Cross-entropy is the more usual choice for a sigmoid output; see the remark after the derivation. Below, derivatives are shown for **one example** with `L=(ŷ−y)²`. For the averaged loss, average the per-example gradients.

## Backpropagation: the chain rule, organized

Gradient descent needs `∂L/∂W^[2], ∂L/∂b^[2], ∂L/∂W^[1], ∂L/∂b^[1]`. Each parameter affects L only through a chain of intermediate values, so each derivative is a product along that chain. **Backpropagation** computes these products starting at the output and working backward, reusing shared factors.

### Output bias b^[2]

The chain is `b^[2] → z^[2] → ŷ → L`:

```text
∂L/∂b^[2] = (∂L/∂ŷ)(∂ŷ/∂z^[2])(∂z^[2]/∂b^[2])
```

- `∂L/∂ŷ`: with `c=ŷ−y`, `d(c²)/dŷ = 2c·1 = 2(ŷ−y)`.
- `∂ŷ/∂z^[2]`: the sigmoid derivative, `σ(z^[2])(1−σ(z^[2])) = ŷ(1−ŷ)`.
- `∂z^[2]/∂b^[2] = 1`, since b^[2] is added directly.

So `∂L/∂b^[2] = 2(ŷ−y)·ŷ(1−ŷ)`. Call this shared factor **δ^[2]**. It is the error signal at the output unit, and it appears in every gradient below.

### Output weights W^[2]

W^[2] is 1×3, so its gradient is also 1×3, one entry per weight. Expand `z^[2] = w1^[2]a1^[1] + w2^[2]a2^[1] + w3^[2]a3^[1] + b^[2]`. Then `∂z^[2]/∂w_k^[2] = a_k^[1]`, and:

```text
∂L/∂w_k^[2] = δ^[2] · a_k^[1],   k = 1,2,3
∂L/∂W^[2]   = δ^[2] · [a1^[1], a2^[1], a3^[1]] = 2(ŷ−y)ŷ(1−ŷ) a^[1]ᵀ.
```

Each weight's gradient is the output error times **the activation that weight multiplies**. A weight attached to a unit that was barely active gets only a small update. The gradient-descent step is `W^[2] ← W^[2] − α ∂L/∂W^[2]`, with both sides 1×3.

### Hidden biases b^[1]

`b1^[1]` reaches L through a longer chain. It changes z1^[1], which changes a1^[1], which enters z^[2] only through the term `w1^[2]a1^[1]`:

`b1^[1] → z1^[1] → a1^[1] → z^[2] → ŷ → L`.

Multiply one factor per arrow:

```text
∂L/∂b_k^[1] = (∂L/∂ŷ)(∂ŷ/∂z^[2]) · (∂z^[2]/∂a_k^[1]) · (∂a_k^[1]/∂z_k^[1]) · (∂z_k^[1]/∂b_k^[1])
            =        δ^[2]        ·     w_k^[2]       ·   a_k^[1](1−a_k^[1])  ·        1.
```

The first two factors are the same δ^[2] computed for the output layer. That reuse is the "back" in backpropagation: later-layer results feed earlier-layer gradients.

### Completing the pattern: W^[1] (added for completeness)

The lecture stopped after b^[1]. The remaining gradient follows the same pattern. Collect the three hidden-unit error signals into a 3×1 vector:

`δ^[1] = (W^[2]ᵀ δ^[2]) ⊙ a^[1] ⊙ (1−a^[1])`,

where ⊙ means element-wise multiplication. Entry k is exactly `∂L/∂b_k^[1]` from above, so `∂L/∂b^[1] = δ^[1]`. Weight `w_km^[1]` multiplies input `x_m` inside `z_k^[1]`, so `∂z_k^[1]/∂w_km^[1] = x_m`, giving:

`∂L/∂W^[1] = δ^[1] xᵀ`   (3×1)(1×4) = 3×4, the same shape as W^[1].

The pattern for any layer: **weight gradient = (this layer's error) × (this layer's input)ᵀ**, and the error passes backward through `W^ᵀ` and the activation's derivative.

### Worked numerical step

Use a tiny network with one input, one hidden sigmoid unit, and one sigmoid output. Set x=1, y=1, W^[1]=0, b^[1]=0, W^[2]=2, b^[2]=−1, and α=1.

**Forward:** `z^[1]=0`, `a^[1]=σ(0)=0.5`, `z^[2]=2(0.5)−1=0`, `ŷ=0.5`, `L=(0.5−1)²=0.25`.

**Backward:**

| Quantity | Calculation | Value |
|---|---|---:|
| δ^[2] | 2(0.5−1)(0.5)(0.5) | −0.25 |
| ∂L/∂b^[2] | δ^[2] | −0.25 |
| ∂L/∂W^[2] | δ^[2]·a^[1] = −0.25(0.5) | −0.125 |
| δ^[1] = ∂L/∂b^[1] | δ^[2]·W^[2]·a^[1](1−a^[1]) = −0.25(2)(0.25) | −0.125 |
| ∂L/∂W^[1] | δ^[1]·x | −0.125 |

**Update** (subtract α × gradient): W^[2]=2.125, b^[2]=−0.75, W^[1]=0.125, b^[1]=0.125.

**Check:** a new forward pass gives `a^[1]=σ(0.25)≈0.562`, `z^[2]≈0.445`, `ŷ≈0.609`, and `L≈0.153`. The prediction moved toward the label 1, and the loss fell from 0.25 to about 0.153. Every gradient was negative, so every parameter increased, and each increase raises ŷ.

### Why cross-entropy usually pairs with a sigmoid output (supplementary)

With MSE, δ^[2] contains the factor ŷ(1−ŷ). If the network is confidently wrong, for example ŷ≈0.001 when y=1, that factor is nearly zero, so learning stalls exactly when the error is largest. With cross-entropy loss, the sigmoid derivative cancels and the output error becomes simply `δ^[2]=ŷ−y`. This is the same `p−y` that appeared in the [logistic gradient](05-classification.md#deriving-the-logistic-gradient). A one-layer network with a sigmoid output and cross-entropy loss *is* logistic regression.

## Sources and references

**Primary:** Prof. Nadim Saad, *CS 5100 Foundations of Artificial Intelligence*, Northeastern University, Silicon Valley Campus. These independent study summaries are based on student-provided lecture notes; they are not official course publications.

**Supplementary:** [UC Berkeley CS188 Online Textbook](https://inst.eecs.berkeley.edu/~cs188/textbook/).

- [Logistic Regression](https://inst.eecs.berkeley.edu/~cs188/textbook/ml/logistic.html)
- [Optimization](https://inst.eecs.berkeley.edu/~cs188/textbook/ml/optimization.html)

CS188 extensions and added teaching examples are supplementary explanations, not claims about what was taught in the Northeastern lectures.
