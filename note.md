# Learning Notes

## 2026-12-31 — One-Hot Encoding and Linear Regression

After working with other models for so long, I almost forgot about this concept in linear regression.

When using one-hot encoding with an intercept, we need to drop one category to avoid perfect multicollinearity (the dummy variable trap).

### Real-World Machine Learning (Part 1)

I can't remember the last time I read a long piece of text so patiently. It feels good to read something written by a human, from before AI became so dominant.

There isn't anything particularly new to me here, but I'll keep going. I'll see what I can learn and try out whatever I can find.

## 2027-01-01 — Extrapolation: Linear Models vs. Tree-based Models

**Source:** [Hybrid Models — Kaggle](https://www.kaggle.com/code/ryanholbrook/hybrid-models)

### A Different View of Regression Models
The distinction between feature-transforming and target-transforming models made me think of conditional probability and the Bayesian perspective.

Decision Trees seem to work by grouping observations based on their features and estimating the target from each group. This reminds me of estimating conditional distributions. 

I wonder if the same idea applies to state transition models. For example, an empirical Markov transition matrix estimates transition probabilities by grouping historical observations according to their current states.

Would this also be considered target-transforming? What about parameterized transition models that learn a function of the current state and other feature?
