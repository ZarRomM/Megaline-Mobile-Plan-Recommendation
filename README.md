# Megaline: Mobile Plan Recommendation

## Problem
Recommend the Smart or Ultra plan from a customer's monthly usage. Requirement: accuracy ≥ 0.75 on the test set.

## Data
3,214 customers with monthly calls, minutes, messages and data usage.

## Approach
1. Train / validation / test split.
2. Hyperparameter tuning of decision tree, Random Forest and logistic regression on validation.
3. Final evaluation on test and sanity check against a majority-class baseline.

## Results

| Metric | Value |
|---|---|
| Model | Random Forest (20 trees, depth 6) |
| Test accuracy | 0.820 |
| Baseline accuracy | 0.689 |

## Notebook
[`megaline_plan_recommendation.ipynb`](megaline_plan_recommendation.ipynb)

## How to run
The dataset is not redistributed in this repository. The notebook keeps the outputs of the original run so results can be reviewed without executing it.

## Tech stack
Python · pandas · scikit-learn

---
Author: **Mauricio Zárate Romero** · [LinkedIn](https://www.linkedin.com/in/mzarom) · [GitHub](https://github.com/ZarRomM)
