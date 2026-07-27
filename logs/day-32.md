# Day 32: DB & Auth Integration
**Date:** July 27, 2026

## 1. Objective
- Connect `auth.py` and `database.py` with `npa.db` so users can sign in, save analyses, and load past runs.
- Verify that saved entries link cleanly to the authenticated user and reload accurately.

## 2. Learnings
- Linking saved runs to a user ID keeps each user's history organized and private.
- Centralizing SQLite operations in `database.py` keeps persistence logic clean and easy to maintain.

## 3. Skills Practiced
- Wired `auth.py` login/session state and `database.py` CRUD helpers into the application flow.
- Tested saving new payback records to `npa.db`, viewing history, and handling empty states.

## 4. Challenges
- Making sure first-time users with no saved records still get a clean, helpful experience.
- Keeping database reads and writes smooth when switching accounts or reloading records.

## 5. Conclusion
- Connected authentication and SQLite persistence (`npa.db`) into the project.
- Ready to assemble the full Streamlit UI and Plotly visuals in `app.py`.
