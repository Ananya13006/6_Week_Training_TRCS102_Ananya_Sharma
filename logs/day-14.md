# Day 14: Gradient Boosting Regressor
**Date:** July 06, 2026

## 1. Objective
- Learn how Gradient Boosting trains shallow decision trees sequentially so each tree corrects prior errors.
- Experiment with learning rate, number of estimators, and tree depth to see how they affect fit.

## 2. Learnings
- Gradient Boosting builds an additive model where each new tree fits remaining errors scaled by the learning rate.
- Tree ensembles capture non-linear curves and feature interactions naturally without manual feature polynomials.

## 3. Skills Practiced
- Trained a Gradient Boosting regressor and experimented with learning rate, tree depth, and estimator count.
- Observed how sequential trees refine predictions step by step.

## 4. Challenges
- Balancing learning rate and number of trees so training learns smoothly without memorizing noise.
- Keeping experiments structured when testing multiple parameter settings.

## 5. Conclusion
- Added Gradient Boosting as a strong non-linear regression option.
- Saw how sequential trees handle complex patterns that linear models miss.
