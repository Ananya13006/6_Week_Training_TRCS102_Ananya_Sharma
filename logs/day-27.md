# Day 27: SQLite Schema Design
**Date:** July 21, 2026

## 1. Objective
- Design a SQLite database schema (`npa.db`) for storing users and saved payback/forecast records.
- Define tables, primary/foreign keys, and constraints cleanly before writing queries.

## 2. Learnings
- SQLite works locally without needing a separate database server, which fits a self-contained app nicely.
- Thoughtful tables and constraints keep saved records structured and reliable to query.

## 3. Skills Practiced
- Designed tables for users and saved analyses and wrote database initialization code (`database.py`).
- Verified table creation and schema structure on a fresh SQLite database file (`npa.db`).

## 4. Challenges
- Structuring columns so input values and calculated results store and reload without losing precision.
- Closing connections or managing transactions cleanly to avoid locked database files.

## 5. Conclusion
- Set up the SQLite schema foundation for persistent storage.
- Ready to implement CRUD operations.
