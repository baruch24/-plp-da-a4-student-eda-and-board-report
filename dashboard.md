# Duka Electronics Sales Dashboard (Looker Studio)

**Public dashboard link:** TODO: paste the public Looker Studio link here after publishing (Share > Manage access > anyone with the link can view).

**Screenshots:** TODO: add at least two screenshots after building the dashboard, save them in a `screenshots/` folder and keep the lines below.

![Scorecards and monthly trend](screenshots/dashboard-overview.png)

![Breakdowns and filter controls](screenshots/dashboard-breakdowns.png)

## Data source

Upload `duka_sales_clean.csv` (written by `board_report.ipynb`; columns `order_id, order_date, month, branch, product, channel, quantity, unit_price, revenue`) to Google Sheets or directly as a Looker Studio file data source. Check that `order_date` is a Date field and `revenue`, `quantity` and `unit_price` are Numbers.

## Build guide

1. **Scorecards (top row):** Total revenue (SUM of `revenue`, shown in KES millions), Orders (Record Count or COUNT of `order_id`), Average order value (SUM of `revenue` / COUNT of `order_id`).
2. **Trend:** time series chart with Date dimension `order_date`, granularity Month, metric SUM of `revenue`. Title it with the insight (for example "Revenue peaked in April, then fell by June").
3. **Breakdowns:** three bar charts of SUM of `revenue`, sorted descending, by `product`, by `branch` and by `channel`. Use one accent colour and grey for the rest, as in the board report.
4. **Filter controls:** a date range control (default Jan 1 to Jun 29, 2026) and drop-down controls for `branch`, `product` and `channel`.
5. **Polish:** insight titles on each chart, labelled units (KES), the source line "Duka Electronics order data, Jan-Jun 2026" in a text box, and a mobile-friendly single-column layout.
6. **Publish:** Share > Manage access > set to anyone with the link can view, then paste the link at the top of this file.
