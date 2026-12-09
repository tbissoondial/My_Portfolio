# Customer Churn Prediction (Beta Bank)

**Notebook:** [customer_churn_prediction.ipynb](customer_churn_prediction.ipynb)
**Tools:** Python, pandas, scikit-learn, Matplotlib

## Problem
Beta Bank was losing customers every month, and keeping an existing customer costs less than winning a new one. The goal was to predict which customers are likely to leave, so the bank can step in before they do.

**Target:** an F1 score of at least 0.59 on held-out test data, with AUC-ROC reported alongside it.

## Data
10,000 bank customers with credit score, geography, gender, age, tenure, balance, number of products, card ownership, activity status, and estimated salary. About 20% of customers had left, so the classes were imbalanced at roughly 4 to 1.

## Approach
1. **Cleaning:** filled 909 missing tenure values with the median after confirming the missing rows churned at the same rate as the rest (20.1% vs. 20.4%). Dropped identifier columns so the model learns behavior, not individuals.
2. **Preparation:** one-hot encoded geography and gender, split the data 60/20/20 with stratification, and scaled numeric features using the training set only to avoid leakage.
3. **Baseline:** showed that a model predicting "nobody leaves" is 80% accurate but has an F1 of 0, which is why F1 was the right metric.
4. **Fixing the imbalance:** compared class weighting, upsampling, downsampling, and threshold adjustment across logistic regression, decision tree, and random forest, tuning each on the validation set.
5. **Final model:** a random forest with balanced class weights (200 trees, max depth 11), retrained on training plus validation data and scored once on the test set.

## Results
| Metric | Test set |
|---|---|
| F1 | **0.606** (target 0.59) |
| AUC-ROC | **0.859** |
| Recall | 0.671 (caught 273 of 407 customers who left) |
| Precision | 0.553 |

- Age was the strongest predictor of churn, followed by number of products and account balance.
- Correcting the imbalance mainly fixed where the decision cutoff sat. The models already ranked customers well (similar AUC-ROC), but at the default cutoff they missed most customers who were leaving.

## Why it matters
The same approach applies to healthcare. Predicting which clients are likely to drop out of care or miss appointments is the same kind of problem, and the trade-off between catching more at-risk clients and raising more false alarms is one program leaders weigh in practice.

*Completed as part of the TripleTen Data Science bootcamp.*
