# Day 28: SQLite CRUD Operations
**Date:** July 22, 2026

## 1. Objective
- Implement create, read, update, and delete helpers in `database.py` using parameterized queries.
- Convert query rows cleanly into dictionaries or DataFrames for display in the app.

## 2. Learnings
- Parameterized placeholders (`?`) protect against SQL injection and handle values safely.
- Committing writes properly and catching constraint/database errors keeps stored data consistent.

## 3. Skills Practiced
- Wrote parameterized `INSERT`, `SELECT`, `UPDATE`, and `DELETE` functions in `database.py`.
- Tested saving records, fetching history, and removing entries cleanly.

## 4. Challenges
- Handling unique constraints, empty results, and connection cleanup reliably.
- Keeping SQL queries inside `database.py` rather than scattering raw SQL across UI code.

## 5. Conclusion
- Built dependable SQLite CRUD persistence for the project.
- Ready to implement authentication and session handling.
