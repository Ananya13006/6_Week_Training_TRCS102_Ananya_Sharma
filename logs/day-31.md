# Day 31: Core Payback & ML Module
**Date:** July 25, 2026

## 1. Objective
- Build the core prediction, forecasting, and payback calculation logic in `ml_model.py`.
- Keep model training/inference and payback math cleanly separated from Streamlit UI code.

## 2. Learnings
- Keeping `ml_model.py` independent from UI widgets makes testing formulas and model behavior much easier.
- Validating inputs and guarding edge cases inside the calculation layer prevents bad numbers from spreading.

## 3. Skills Practiced
- Implemented model prediction/forecasting and payback calculation helpers in `ml_model.py`.
- Checked outputs across normal inputs, boundary values, and evaluation metrics.

## 4. Challenges
- Handling edge cases like zero/negative payback or extreme inputs cleanly without crashes.
- Keeping units and formulas consistent across every helper in `ml_model.py`.

## 5. Conclusion
- Built the core ML and payback calculation module (`ml_model.py`).
- Ready to connect `auth.py` and `database.py` (`npa.db`).
