# Part 3 — Visualization, EDA & Business Thinking

## Setup & Run
```bash
pip install -r requirements.txt
```
Open `part3_eda.ipynb` in Jupyter or Google Colab and select **Run All**.

## Content Strategy Briefing
Across the 42,000+ synthetic trending records from the US, GB, and IN, all 13 categories appear consistently because the data generator sampled them evenly, while view counts are heavily right-skewed (`mean > median > mode`). Videos typically reach the trending list within 1–14 days of publishing. On the engagement side, `views`, `likes`, and `comment_count` show the strongest positive correlations, though correlation alone does not prove likes cause views. Because of the synthetic multiplier, IN shows the highest average views per trending record, followed by US and then GB. The four-stage funnel drops off most sharply between the median and 90th-percentile peak view stages, showing that only a small fraction of trending videos achieve breakout reach. **Limitation:** This dataset is synthetic (seed `42`) over a fixed time window and only includes videos that trended, not non-trending videos.
