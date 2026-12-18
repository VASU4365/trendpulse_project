# Part 1 — Python Foundations & Data Structures

## Setup & Run
```bash
pip install -r requirements.txt
```
Open `part1_foundations.ipynb` in Jupyter or Google Colab and select **Run All**.

## Data Source
Synthetic CSVs (`USvideos.csv`, `GBvideos.csv`, `INvideos.csv`, `categories.csv`) in `data/`, generated with seed `42`.

## Design Notes
- **Data structures:** `list` of `dict` (mutable records), `tuple` (immutable snapshots), `set` (unique video IDs and intersection/difference), `dict` (O(1) counters), nested `dict` (country -> category counts).
- **Cleaning:** Bad/blank numeric values default to `0` using `safe_int()` so records aren't dropped; `try/except` tracks parse failures per field.
- **Thresholds:** Viral Hit (`views >= 500,000`, `like_ratio >= 0.85`), Steady Performer (`views >= 100,000`, `like_ratio >= 0.75`).
- **Refactor:** Extracted `safe_int()` to avoid repeating `try/except int(float(...))` across four numeric columns.
