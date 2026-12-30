# Smart Sales Intelligence Dashboard

**Furniture generated about 32% of sales but only 6% of profit.** Which products, regions and discount levels explain that gap?

This retail case study uses **Python** to check order lines, **SQLite** to compare margins, and **Power BI** to explore the results. A local tool matches plain-English questions to predefined SQL reports.

[Run the demo](#quick-start) · [Explore 15 SQL queries](sql/analysis_queries.sql) · [See the demo chart](docs/demo_overview.png) · [Build the Power BI report](powerbi/DASHBOARD_BUILD_GUIDE.md)

![Reported Superstore figures for 2014–2017. Revenue was $2.30 million, profit was $0.29 million and the overall margin was 12.5%. Furniture contributed 32% of revenue and about 6% of profit.](docs/margin_snapshot.svg)

*The figures above come from the original Sample Superstore project summary and cover 9,994 order lines from 2014 to 2017. The small synthetic demo below has different results. Run the full CSV to verify the reported figures.*

## Business findings

| What the original analysis found | What to investigate next |
| --- | --- |
| Furniture earned about **$18,000** on **$742,000** in sales. Its share of profit was roughly one-fifth of its share of revenue. | Rank furniture products by total loss. Check whether the same products remain unprofitable at low discounts. |
| Margin was **14.9% in the West** and **7.9% in Central**, a gap of **7 percentage points**. | Compare identical products at similar discount levels across the two regions. |
| **October through December** accounted for about **38% of sales**. | Check the pattern year by year before increasing inventory ahead of Q4. |
| Heavily discounted items showed weaker margins. | Compare loss rates across discount bands within each category. Test a smaller discount before changing policy across the store. |

The discount comparison is observational. Changes in product mix and region can also affect margin.

## Quick start

Use Python 3.10 or later. Run these commands from the repository root in a fresh virtual environment. The demo uses the included [synthetic orders](data/demo_orders.csv) and requires no data download or API key.

```bash
python -m pip install -r requirements.txt
python run_all.py --demo
python ai_agent/agent.py --demo "Which region has the highest profit margin?"
python -m unittest discover -s tests -v
```

**Expected demo totals** are 207 order lines, 138 distinct orders, $58,615.75 in revenue, $912.19 in profit and a 1.56% margin. All demo results go under `demo/`.

<details>
<summary>Preview the Python chart generated from the synthetic demo</summary>

![Demo only. A Python sales overview showing monthly revenue, category profit and regional margin for 138 synthetic orders.](docs/demo_overview.png)

</details>

### Run the full Superstore analysis

1. Download the US [Sample Superstore dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final). Use the 21-column Orders CSV with `Sales`, `Profit`, `Quantity` and `Discount`.
2. Save the extracted CSV as `data/Superstore_full.csv`. Expected dates use US month/day/year or ISO year-month-day. Discounts are fractions, so `0.20` means 20%.
3. Run the following commands. Use `help` in the question tool or `exit` to close it.

```bash
python run_all.py
python ai_agent/agent.py
```

Try **“Top 5 customers by sales”**, **“Bottom 5 products by profit”** or **“Show margin by discount band”**. The [question tool](ai_agent/agent.py) matches keywords to read-only SQLite views. It reports across all dates and accepts a limited set of questions.

## How the analysis works

| Stage | Implementation | Result |
| --- | --- | --- |
| Prepare | [CSV adapter](data/adapt_superstore.py) and [Pandas validation](python/01_data_cleaning.py) | Standardized headers, validated order lines, discount bands, customer tiers and a quality report |
| Explore | [Matplotlib and Seaborn](python/02_eda.py) | 12 charts covering sales trends, profitability, shipping, customers and seasonality |
| Query | [SQLite loader](python/03_sql_analysis.py) and [SQL queries](sql/analysis_queries.sql) | 15 views and CSV reports using CTEs, window functions, conditional aggregation and `INTERSECT` |
| Model | [Power BI export](powerbi/prepare_powerbi_data.py) | One fact table and four dimensions for dates, customers, products and locations |
| Ask | [Local question tool](ai_agent/agent.py) | Ranked results and summaries without a hosted model or API key |

### How metrics are calculated

- **Orders** count distinct order IDs. Each row represents one product line, so a single order can appear several times.
- **Profit margin** equals total profit divided by total sales. **Average order value** equals total sales divided by distinct orders.
- **Discount bands** separate zero from (0%, 10%], (10%, 20%], (20%, 30%] and above 30%. Each line belongs to one band.
- **Customer tiers** use sales across the observed period. Base covers percentile ranks up to 50%, Core up to 90%, and Top above 90%. Rankings use average ranks for ties.

### SQL example

Which categories generate substantial revenue but retain little profit? This query ranks categories by their sales-weighted margin and avoids dividing by zero.

```sql
SELECT category,
       ROUND(SUM(sales), 2) AS revenue_usd,
       ROUND(SUM(profit), 2) AS profit_usd,
       ROUND(100.0 * SUM(profit) / NULLIF(SUM(sales), 0), 2) AS margin_pct
FROM sales
GROUP BY category
ORDER BY margin_pct ASC;
```

## Power BI report

Use the [build guide](powerbi/DASHBOARD_BUILD_GUIDE.md), [35 DAX measures](powerbi/DAX_measures.txt) and [theme](powerbi/theme.json) to create four pages in Power BI Desktop. The repository provides the model and report instructions. A finished `.pbix` file and Power BI screenshots are not included.

| Page | Main visuals |
| --- | --- |
| Executive overview | Revenue, profit, margin, orders, average order value and monthly trend |
| Regions | Regional scorecard with state and city drill-down |
| Products | Category mix, product rankings and loss-making items |
| Customers and discounts | Customer tiers, top accounts and margin by discount band |

## Repository structure

```text
smart-sales-intelligence-dashboard/
├── README.md
├── run_all.py
├── requirements.txt
├── .gitignore
├── data/             # Source adapter and synthetic orders
├── python/           # Cleaning, charts and SQLite loader
├── sql/              # 15 business queries
├── ai_agent/         # Rule-based question tool
├── powerbi/          # Export script, DAX measures, theme and guide
├── docs/             # Superstore summary and demo chart
└── tests/            # Demo checks
```

The full run creates `data/cleaned_sales_data.csv`, `data/sales.db`, `outputs/plots/`, `outputs/reports/` and `powerbi/data_model/`. The demo creates the same layout under `demo/`. Local input files and generated outputs are excluded from Git.

## Credits

The original project README credits **RISHABH SHUKLA**. This edition adds a runnable example, analysis scripts and validation checks. The data source for the full analysis is [Sample Superstore](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).
