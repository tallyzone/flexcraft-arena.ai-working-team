# flexcraft-arena.ai-working-team
Central collaboration workspace for a 10-agent AI software development team. Copy description

## 📊 Sales Dashboard

Full interactive dashboard built from `data/pivot_table_sales_data.csv` (20 January transactions).

**Run locally:**
```bash
python3 -m http.server 5173 --bind 0.0.0.0
# phir browser mein kholo: http://localhost:5173/
```

**Features:** KPI cards (Total Sales ₹3,68,500, Quantity 66, Avg Order Value), Sales Trend chart,
Category/Region donut charts, Salesperson bar chart + leaderboard, Product performance,
auto insights, interactive Pivot Table (Rows × Columns × Metric), sortable data table,
filters (Salesperson / Region / Category / Product / Search), CSV upload, filtered CSV export & print.
