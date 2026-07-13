# Day 20: Mean Absolute Error (MAE)
**Date:** July 13, 2026

## 1. Objective
- Compute and interpret Mean Absolute Error (MAE) as the average absolute prediction error.
- Connect MAE directly back to the real-world units of what is being predicted.

## 2. Learnings
- MAE gives an average error in the exact same units as the target, which makes it easy to explain clearly.
- Because errors are not squared, MAE is less pulled by occasional extreme outliers than squared-error metrics.

## 3. Skills Practiced
- Calculated MAE on predictions and interpreted the number in real domain units.
- Compared MAE across baseline, linear, and gradient boosting runs.

## 4. Challenges
- Keeping in mind that MAE weighs every unit of error equally and penalizes big misses less than RMSE.
- Making sure actual and predicted arrays match in length and order.

## 5. Conclusion
- Added MAE as a clear, unit-friendly error metric.
- Ready to look at RMSE and large-error sensitivity.
