# Day 35: Unit & Functional Testing
**Date:** July 30, 2026

## 1. Objective
- Run structured unit and functional checks on `ml_model.py` calculations, `database.py` CRUD, and edge cases.
- Keep test runs isolated so they do not leave messy test records behind.

## 2. Learnings
- Testing calculations and database helpers directly catches regressions early when code changes.
- Checking zero, invalid, and boundary inputs uncovers hidden assumptions before real users hit them.

## 3. Skills Practiced
- Tested core payback/forecast logic, SQLite CRUD actions, and edge-case inputs.
- Verified expected behavior on valid scenarios as well as boundary conditions.

## 4. Challenges
- Isolating test database behavior so tests stay repeatable without polluting `npa.db`.
- Covering realistic edge cases without making checks overly brittle.

## 5. Conclusion
- Verified core project behavior and edge cases through structured testing.
- Ready to debug remaining issues and tighten error handling.
