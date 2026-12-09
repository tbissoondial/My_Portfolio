# Which Plan Brings in More Revenue? (Megaline)

**Notebook:** [telecom_plan_revenue_analysis.ipynb](telecom_plan_revenue_analysis.ipynb)
**Tools:** Python, pandas, NumPy, SciPy, Matplotlib

## Problem
Megaline's commercial team wanted to know which of its two prepaid plans, Surf ($20/month) or Ultimate ($70/month), brings in more revenue, so it could adjust its advertising budget.

## Data
2018 records for 500 customers across five tables: user profiles, calls, text messages, internet sessions, and plan terms.

## Approach
1. **Cleaning:** converted date columns to proper date types and treated missing cancellation dates as still-active customers.
2. **Billing logic:** rounded each call up to the next minute and monthly data up to the next gigabyte, matching how the carrier bills, then calculated each user's monthly revenue including overage charges.
3. **Behavior analysis:** compared calls, texts, and data use by plan with descriptive statistics and box plots.
4. **Hypothesis testing:** used Welch's t-tests (alpha 0.05) to test whether average revenue differs by plan, and whether customers in the New York–New Jersey area differ from other regions.

## Results
- **Ultimate users brought in more revenue:** $72.31 per month on average vs. $60.71 for Surf. The difference was statistically significant (p < 0.001).
- **Ultimate revenue was far more predictable:** its variance was about 20 times smaller than Surf's, because almost no Ultimate users exceeded their allowance.
- **Customers used their phones the same way on both plans.** Calling and data use were nearly identical, so Surf users often paid overage charges while Ultimate users left most of their allowance unused.
- **No regional difference:** NY–NJ revenue was not significantly different from other regions (p = 0.107).

**Recommendation:** prioritize advertising for Ultimate, which brings in more and steadier revenue, while noting that heavy data users on Surf are a meaningful source of overage revenue.

*Completed as part of the TripleTen Data Science bootcamp.*
