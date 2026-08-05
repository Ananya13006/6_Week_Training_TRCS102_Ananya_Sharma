# 6-Week Training (TRCS102) — Nature Payback Analyzer Diary

Daily training logs (Days 1–40, **June 20, 2026 – August 5, 2026**) covering Python, Machine Learning, evaluation metrics, Streamlit, SQLite, and the **Nature Payback Analyzer** project.

## Schedule

| Days | Content |
| :--- | :--- |
| 1–5 | Python, Libraries and Basic Project Environment |
| 6–10 | AI, ML, Supervised Learning, Datasets, Features and Targets |
| 11–15 | Regression, Linear Regression and Gradient Boosting |
| 16–19 | Training/Testing Split, Overfitting and Underfitting |
| 20–23 | MAE, RMSE, R² and Model Evaluation |
| 24–26 | Streamlit, Pandas, NumPy and Plotly |
| 27–29 | SQLite, Database Operations and Authentication |
| 30–40 | Nature Payback Analyzer Project Development, Integration, Testing, Debugging and Final Documentation |

## Daily Log Index

| Day | Date | Topic |
| :--- | :--- | :--- |
| [Day 1](logs/day-01.md) | June 20, 2026 | Python Environment & Repo Setup |
| [Day 2](logs/day-02.md) | June 22, 2026 | Core Python & Control Flow |
| [Day 3](logs/day-03.md) | June 23, 2026 | File Handling & Error Management |
| [Day 4](logs/day-04.md) | June 24, 2026 | NumPy & Pandas Basics |
| [Day 5](logs/day-05.md) | June 25, 2026 | Week 1 Setup & Utility Check |
| [Day 6](logs/day-06.md) | June 26, 2026 | AI vs. Machine Learning |
| [Day 7](logs/day-07.md) | June 27, 2026 | Supervised Learning Basics |
| [Day 8](logs/day-08.md) | June 29, 2026 | Dataset Exploration & Quality |
| [Day 9](logs/day-09.md) | June 30, 2026 | Features & Targets |
| [Day 10](logs/day-10.md) | July 01, 2026 | Dataset Prep Review |
| [Day 11](logs/day-11.md) | July 02, 2026 | Intro to Regression & Baselines |
| [Day 12](logs/day-12.md) | July 03, 2026 | Linear Regression |
| [Day 13](logs/day-13.md) | July 04, 2026 | Linear Regression Limits |
| [Day 14](logs/day-14.md) | July 06, 2026 | Gradient Boosting Regressor |
| [Day 15](logs/day-15.md) | July 07, 2026 | Linear vs. Gradient Boosting |
| [Day 16](logs/day-16.md) | July 08, 2026 | Train/Test Split |
| [Day 17](logs/day-17.md) | July 09, 2026 | Overfitting |
| [Day 18](logs/day-18.md) | July 10, 2026 | Underfitting |
| [Day 19](logs/day-19.md) | July 11, 2026 | Bias-Variance & Tuning |
| [Day 20](logs/day-20.md) | July 13, 2026 | Mean Absolute Error (MAE) |
| [Day 21](logs/day-21.md) | July 14, 2026 | Root Mean Squared Error (RMSE) |
| [Day 22](logs/day-22.md) | July 15, 2026 | R² Score |
| [Day 23](logs/day-23.md) | July 16, 2026 | Multi-Metric Model Selection |
| [Day 24](logs/day-24.md) | July 17, 2026 | Streamlit UI Basics |
| [Day 25](logs/day-25.md) | July 18, 2026 | Pandas & NumPy in Streamlit |
| [Day 26](logs/day-26.md) | July 20, 2026 | Plotly Visualizations |
| [Day 27](logs/day-27.md) | July 21, 2026 | SQLite Schema Design |
| [Day 28](logs/day-28.md) | July 22, 2026 | SQLite CRUD Operations |
| [Day 29](logs/day-29.md) | July 23, 2026 | Authentication & Sessions |
| [Day 30](logs/day-30.md) | July 24, 2026 | Project Scope & Architecture |
| [Day 31](logs/day-31.md) | July 25, 2026 | Core Payback & ML Module |
| [Day 32](logs/day-32.md) | July 27, 2026 | DB & Auth Integration |
| [Day 33](logs/day-33.md) | July 28, 2026 | Streamlit & Plotly Assembly |
| [Day 34](logs/day-34.md) | July 29, 2026 | End-to-End Integration |
| [Day 35](logs/day-35.md) | July 30, 2026 | Unit & Functional Testing |
| [Day 36](logs/day-36.md) | July 31, 2026 | Debugging & Error Handling |
| [Day 37](logs/day-37.md) | August 01, 2026 | Refactoring & Cleanup |
| [Day 38](logs/day-38.md) | August 03, 2026 | Final QA & Edge-Case Audit |
| [Day 39](logs/day-39.md) | August 04, 2026 | Project Documentation |
| [Day 40](logs/day-40.md) | August 05, 2026 | Final Review & Wrap-Up |

## Project Structure

```text
NATURE_PAYBACK_ANALYZER_DAILY_FORECAST/
└── Nature Payback Index/
    ├── .gitignore
    ├── app.py
    ├── auth.py
    ├── database.py
    ├── ml_model.py
    ├── npa.db
    ├── README.md
    ├── requirements.txt
    └── venv/
```

## Weekly Reflections

### Week 1 (Days 1–7): Getting Comfortable with Python, Tooling & Supervised Framing
- **Reflection:** Starting out meant getting the basics right—setting up environments, practicing clean Python logic, handling files safely, and learning how supervised learning frames predictions. Before touching any project files, getting comfortable with small scripts and data shapes took away a lot of early guesswork.
- **Key Takeaway:** Taking time to build clean Python habits and understand problem framing upfront pays off once real modules start coming together.

### Week 2 (Days 8–14): Exploring Data, Feature Thinking & Regression Models
- **Reflection:** Once the basics felt steadier, digging into dataset quality, feature-target separation, and regression models made things click much more concretely. Comparing Linear Regression against Gradient Boosting showed how a simple baseline helps you judge whether added model complexity is actually earning its keep.
- **Key Takeaway:** Always inspect data quality and compare models against a clear baseline rather than trusting model complexity by default.

### Week 3 (Days 15–21): Generalization Checks, Train/Test Discipline & Error Metrics
- **Reflection:** This week shifted my focus from just fitting data to checking whether a model holds up on unseen examples and how big its mistakes are. Working through train/test splits, overfitting, underfitting, MAE, and RMSE made model evaluation feel much more objective and grounded.
- **Key Takeaway:** Never judge a model on training performance alone—pair train/test checks with multiple error metrics in real units.

### Week 4 (Days 22–28): R², Interactive UI with Streamlit/Plotly & SQLite Foundations
- **Reflection:** Pairing R² with MAE and RMSE rounded out how I read model fit, and moving into Streamlit, Pandas, NumPy, and Plotly made outputs much more visual and interactive. Starting SQLite schema design and parameterized CRUD queries marked a clear shift from standalone experiments toward app architecture.
- **Key Takeaway:** Clean visual hierarchy and well-structured database helpers keep an interactive app much easier to grow and debug.

### Week 5 (Days 29–35): Auth, Project Architecture & Building Nature Payback Analyzer
- **Reflection:** Moving from exercises into the Nature Payback Analyzer under Nature Payback Index brought everything together across auth.py, ml_model.py, database.py, and app.py. Connecting modules end-to-end quickly showed where small data-type or state details needed care.
- **Key Takeaway:** Separating authentication, modeling, database operations, and UI files keeps a multi-part project manageable during integration.

### Week 6 (Days 36–40): Testing, Debugging, Polishing npa.db/Code & Wrapping Up
- **Reflection:** The final stretch was all about making the project dependable rather than just 'working once'—running tests, squashing edge-case bugs, cleaning up code, checking npa.db flows, and writing clear documentation. Looking back from Day 1 to Day 40, the jump from basic scripts to a structured app is clear.
- **Key Takeaway:** Thorough testing, thoughtful error handling, and clear documentation are what turn a working build into a finished project.

