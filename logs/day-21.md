# Day 21: Root Mean Squared Error (RMSE)
**Date:** July 14, 2026

## 1. Objective
- Compute and interpret Root Mean Squared Error (RMSE) and see how squaring gives more weight to big errors.
- Compare RMSE alongside MAE to spot whether a few large mistakes are driving error up.

## 2. Learnings
- RMSE takes the square root of MSE, keeping error in original units while penalizing larger errors more strongly.
- When RMSE is noticeably higher than MAE, large deviations are occurring in the predictions.

## 3. Skills Practiced
- Computed MSE and RMSE and compared RMSE directly against MAE on model predictions.
- Checked how big misses shifted RMSE relative to average absolute error.

## 4. Challenges
- Keeping units straight between MSE (squared units) and RMSE (original units).
- Reading RMSE alongside MAE instead of relying on either one alone.

## 5. Conclusion
- Added RMSE to capture large-error sensitivity during evaluation.
- Ready to examine R².
