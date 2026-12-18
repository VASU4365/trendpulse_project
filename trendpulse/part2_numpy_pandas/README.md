# Part 2 — NumPy & Pandas Data Wrangling

## Setup & Run
```bash
pip install -r requirements.txt
```
Open `part2_wrangling.ipynb` in Jupyter or Google Colab and select **Run All**.

## Engagement Score Weights
- **Views:** `0.50` (primary reach metric)
- **Likes:** `0.35` (positive audience approval)
- **Comments:** `0.15` (active discussion)

## Cleaning Decisions
- Numeric columns coerced with `pd.to_numeric(..., errors="coerce").fillna(0)`.
- Missing titles filled with `"Untitled"`.
- Duplicate definition: same `(video_id, trending_date, country)`.
- Left merge used with `categories.csv` so no trending records are lost.
