# Day 3: File Handling & Error Management
**Date:** June 23, 2026

## 1. Objective
- Practice reading and writing CSV and JSON files safely without crashing on missing or messy inputs.
- Learn how exception handling (`try/except`) and file paths keep scripts resilient.

## 2. Learnings
- Context managers (`with open(...)`) ensure files close properly even when an error happens partway through.
- Catching specific parsing or file errors lets a program fail gracefully with a clear message instead of a raw crash.

## 3. Skills Practiced
- Read and wrote sample CSV and JSON files using `pathlib` and `try/except` blocks.
- Practiced handling missing keys, blank fields, and numeric conversion errors.

## 4. Challenges
- Deciding what a script should do when a row has missing values or unexpected data types.
- Writing helpful error handling without hiding genuine bugs during development.

## 5. Conclusion
- Learned safe file I/O patterns that later helped when managing datasets, configs, and project files.
- Reduced brittle file-loading assumptions in early scripts.
