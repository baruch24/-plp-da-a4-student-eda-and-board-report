# Analyst Week: Finding the Story and Telling It

This repository holds two pieces of work that show both halves of an analyst's job.

1. **Engagement 1: County education office (finding the story).** An exploratory data analysis of 1,200 learners to show a County Director of Education which learners are most at risk of poor performance and which factors go with better results.
2. **Engagement 2: Duka Electronics board (telling it).** A one-page visual report for non-technical board members reading on their phones, plus a live dashboard, built from first-half 2026 sales data.

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | The two dataset generators, unchanged (student performance, seed 55; Duka Electronics, seed 2026) |
| `student_eda.ipynb` | Engagement 1 notebook: Structure, Univariate, Bivariate, Multivariate, Hypotheses, then Findings, Recommendations, Limitations |
| `board_report.ipynb` | Engagement 2 notebook: storyboard, chart code, before/after makeover, final page |
| `figures/` | EDA charts and `before.png` / `after.png` from the chart makeover |
| `reports/duka_board_report.png` | The final one-page board report |
| `dashboard.md` | Looker Studio dashboard link, build guide and screenshots |
| `requirements.txt` | Python libraries |

## How to run

```bash
pip install -r requirements.txt
pip install notebook          # if you do not already have Jupyter
python generate_data.py       # writes student_performance.csv and duka_sales.csv
jupyter notebook              # open student_eda.ipynb and board_report.ipynb, then Restart & Run All
```

Run `generate_data.py` first and run the notebooks from the repository folder, so the CSVs are found and charts are written to `figures/` and `reports/`. `board_report.ipynb` also writes `duka_sales_clean.csv` for the dashboard.

## Five key EDA insights (student performance)

1. **About one in twelve learners is At Risk.** 99 of 1,200 learners (8.2%) average below 60; 56.0% are Meeting and 35.8% Exceeding.
2. **Study time is the strongest factor linked to results.** Study hours correlate at r = 0.70 with average score, worth roughly 2.1 points per extra hour (R-squared 0.50). Attendance is weaker (r = 0.36).
3. **Risk concentrates where study time and attendance are low.** 21.2% of learners in the lowest study-hour quartile are At Risk against 0.3% in the highest; 24.2% of learners attending below 70% of the time are At Risk against 2.4% at 85% and above.
4. **A school-type gap remains after controlling for attendance and study hours.** Public learners average 70.5 against 76.0 for Private, and 10.9% of Public learners are At Risk against 1.5%; the gap is positive in every attendance band and study quartile.
5. **Gender and county matter little.** Gender differs by 0.2 points. Nairobi has the highest At Risk share (9.2%), but county shares span only 6.4% to 9.2% and At Risk counts are similar (13 to 19 per county).

Recommendations and limitations are in `student_eda.ipynb`. The main caution: these are associations in a single snapshot, not proof that any intervention will work.

## Final board report

![Duka Electronics H1 2026 one-page board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026, an average of KES 71,792 per order. Revenue peaked in April at KES 13.5 million, then fell 19% to KES 10.9 million in June, so the half ended on a weak note. The business is concentrated: laptops bring in 58% of revenue, and laptops with tablets bring in 85%. Nairobi and Mombasa together deliver 56% of sales. In-store purchases lead with 57%, while online adds 32%. Phone orders are smallest at 11%, and Eldoret is the smallest branch at 12%. For the second half we recommend three actions. First, protect laptop and tablet stock and promotion. Second, focus campaigns on Nairobi and Mombasa, where most revenue is earned. Third, investigate the May and June slowdown now and launch a recovery push in July. Chargers and headphones add under 3% combined, so they should not distract.

## Dashboard

See [dashboard.md](dashboard.md) for the Looker Studio link, the build guide and screenshots.
