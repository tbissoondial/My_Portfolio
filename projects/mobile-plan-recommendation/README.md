# Mobile Plan Recommendation Model (Megaline)

**Notebook:** [mobile_plan_recommendation.ipynb](mobile_plan_recommendation.ipynb)
**Tools:** Python, pandas, scikit-learn, Matplotlib

## Problem
Megaline, a mobile carrier, wanted to move subscribers off legacy plans by recommending one of its two new plans, Smart or Ultra. The task was to build a classification model that predicts the right plan from a customer's monthly usage.

**Target:** at least 0.75 accuracy on held-out test data.

## Data
3,214 users who had already switched plans, with monthly calls, minutes, text messages, and mobile data used. About 69% were on Smart and 31% on Ultra.

## Approach
1. **Split:** 60% training, 20% validation, 20% test, stratified so each set kept the same Smart/Ultra ratio.
2. **Model comparison:** tuned a decision tree (depth 1 to 15) and a random forest (10 to 100 trees, depth 1 to 15), and fit logistic regression as a linear reference.
3. **Final test:** scored the best model once on the untouched test set.
4. **Sanity check:** compared against a baseline that always predicts the most common plan, and reviewed precision, recall, and feature importance.

## Results
| Model | Validation accuracy |
|---|---|
| Random forest (40 trees, depth 9) | **0.821** |
| Decision tree (depth 8) | 0.803 |
| Logistic regression | 0.739 |

- The random forest reached **0.81 test accuracy**, above the 0.75 target and 11.5 points above the 0.69 baseline. Retrained on training plus validation data, it reached 0.83.
- Deep single trees overfit (training accuracy near 0.96, validation falling to about 0.75); averaging many trees fixed that.
- When the model recommended Ultra it was right 76% of the time, but it found only 54% of actual Ultra users. If finding Ultra customers matters most, the next step would be balancing the classes or lowering the decision threshold.
- Mobile data usage was the most important feature.

*Completed as part of the TripleTen Data Science bootcamp.*
