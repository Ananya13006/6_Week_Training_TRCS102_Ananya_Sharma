# Day 9: Features & Targets
**Date:** June 30, 2026

## 1. Objective
- Separate input features (X) from the target variable (y) and watch out for data leakage.
- Format numeric and categorical columns cleanly so models receive consistent inputs.

## 2. Learnings
- Features should only include information that would realistically be known at prediction time.
- Leaking target information or post-outcome details into X creates fake accuracy that fails in real use.

## 3. Skills Practiced
- Defined feature sets (X) and targets (y), checked column relevance, and formatted inputs cleanly.
- Practiced keeping feature names, types, and units consistent.

## 4. Challenges
- Spotting subtle column relationships or redundant variables that could bias or leak information.
- Keeping feature selection tied to domain sense rather than throwing in every column.

## 5. Conclusion
- Built cleaner feature-target definitions with fewer leakage or formatting traps.
- Set up a strong bridge into repeatable preprocessing and regression.
