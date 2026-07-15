# Day 22: R² Score
**Date:** July 15, 2026

## 1. Objective
- Compute and interpret R² (coefficient of determination) to see how much target variance the model explains.
- Understand how R² compares a model against simply predicting the average target.

## 2. Learnings
- R² shows the share of target variance explained by the model relative to a mean baseline.
- A decent R² still needs MAE and RMSE next to it so you know how big errors are in actual units.

## 3. Skills Practiced
- Calculated R² alongside MAE and RMSE across candidate regression models.
- Practiced explaining what R² captures and why error metrics are still essential.

## 4. Challenges
- Understanding edge cases where low or negative R² happens on noisy or poorly fitting splits.
- Not treating R² by itself as proof that a model is accurate enough in practice.

## 5. Conclusion
- Paired R² with MAE and RMSE for a more balanced evaluation view.
- Ready to combine all metrics into a single model selection routine.
