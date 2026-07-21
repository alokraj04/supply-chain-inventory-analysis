# Supply Chain & Inventory Analysis

An operations-analytics project over 180,519 real orders: delivery performance, reorder-risk
scoring, fulfillment-market reliability, and RFM customer segmentation. Most DA portfolios only
cover customer-facing digital/retail data — this project deliberately goes deep on operations,
a genuine differentiator for retail, FMCG, logistics, and manufacturing employers.

## Problem Statement
Which shipping modes are actually reliable (not just premium-labeled)? Where do late deliveries
cluster geographically? Which products carry the highest replenishment burden? Which fulfillment
markets perform best? Which customers are most valuable by recency/frequency/spend?

## Dataset
- **Source**: [DataCo Smart Supply Chain (Kaggle)](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
- **Domain**: Operations, logistics & supply chain analytics
- **Size**: 180,519 orders, 53 columns (44 loaded)
- **Data-handling note**: the dataset ships fabricated-but-PII-shaped customer fields (email,
  name, password, street address). `db.py` drops these at load time — a good habit even on
  synthetic data.
- **Known gap**: no on-hand stock/inventory column exists, so a literal
  `(avg daily demand × lead time) > current stock` reorder alert isn't computable. This project
  approximates reorder *risk* with a replenishment-burden score instead (see SQL comments for
  full reasoning).

## Tech Stack
| Layer | Tool |
|---|---|
| Storage / analysis | DuckDB (SQL) |
| Data access | Python (pandas, duckdb) |
| Visualization (notebook) | Matplotlib, Seaborn |
| Visualization (dashboard) | Streamlit, Plotly |

## How to Run
```bash
# from the repo root — see root README for full setup
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cd 03-supply-chain-analysis
python download_data.py         # pulls dataset into ./data/ via Kaggle API
jupyter notebook analysis.ipynb # narrative walkthrough with charts
streamlit run app.py            # or launch the interactive dashboard
```

## Architecture
SQL-first design, consistent across the repo:
- [`queries.sql`](./queries.sql) — every analytical query as named blocks
- [`db.py`](./db.py) — loads `DataCoSupplyChainDataset.csv` into DuckDB (PII-shaped columns excluded), exposes `run_query()`
- [`analysis.ipynb`](./analysis.ipynb) — narrative walkthrough with charts and interpretation
- [`app.py`](./app.py) — Streamlit dashboard calling the same named queries

## Key SQL Concepts
- `CASE WHEN` for on-time vs. late classification
- `NTILE(4)` for reorder-risk quartiles and RFM quartile scoring
- Date parsing (`strptime`) and `DATE_DIFF` for recency calculations
- `CROSS JOIN` against a single-row aggregate (max order date) for per-customer recency
- `GROUP BY ... HAVING` to filter low-volume groups before ranking
- Multi-key `GROUP BY` for a region × shipping-mode heatmap

## Key Findings
1. **Shipping-mode label ≠ reliability.** "First Class" has the *highest* late-delivery rate
   (95.3%), not the lowest; "Same Day" is most reliable (45.7% late), and "Standard Class" is
   most punctual overall (38.1% late). The label describes a paid tier with a tight scheduled
   window — not actual carrier performance.
2. **Geography compounds it.** The region × shipping-mode heatmap shows First Class late rates
   at 90%+ in nearly every region, while Standard Class stays around 30–40%.
3. **Reorder risk** — approximated via a replenishment-burden score (avg order quantity × avg
   lead time), ranked into quartiles, since no real stock column exists.
4. **Fulfillment markets** perform similarly (~45% on-time, ~0.12 profit ratio) — the
   late-delivery problem is systemic (process-related), not concentrated in one market.
5. **RFM segmentation** — "Loyal" and "Champions" customers, a minority by headcount, hold the
   majority of total revenue — a clear prioritization signal for retention campaigns.

## Skills Demonstrated
- Date arithmetic and lead-time calculation from raw timestamps
- On-time/late classification and aggregate delay metrics
- `NTILE`-based risk scoring and RFM quartile segmentation
- Documenting a data-availability gap (no stock column) instead of fabricating data
- Adapting a "supplier reliability" concept to the entity the data actually has (Market, not a distinct supplier table)
- Building a filterable operations dashboard on parameterized SQL

## Dashboard Preview
![Supply chain dashboard](./screenshots/dashboard.png)

