# Day 16: Train/Test Split
**Date:** July 08, 2026

## 1. Objective
- Split data into training and testing sets and keep the test set untouched until evaluation.
- Use a fixed random seed so splits stay reproducible across experiments.

## 2. Learnings
- Testing a model on the same data it trained on gives an inflated view because it has already seen those answers.
- A held-out test set gives a much more honest check on unseen data.

## 3. Skills Practiced
- Created reproducible train/test splits and checked row counts and target ranges in both sets.
- Kept model fitting strictly on training data and evaluation on test data.

## 4. Challenges
- Making sure both splits cover the target range reasonably well, especially on smaller datasets.
- Avoiding the temptation to tune repeatedly against test scores.

## 5. Conclusion
- Built a disciplined train/test habit for checking real generalization.
- Ready to diagnose overfitting and underfitting.
