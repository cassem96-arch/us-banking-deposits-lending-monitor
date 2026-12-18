# U.S. Commercial Banking Deposits & Lending Monitor (H.8)

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Tracks weekly Federal Reserve H.8 commercial bank balance sheets across total deposits, loans and leases, C&I business lending, real estate loans, consumer loans, and cash liquidity buffers.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `weekly` calendar, truncates to the common end date (`2026-12-04`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `4`- and `13`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-05 to 2026-12-04)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **153 weeks** analyzed (`2024-01-05` to `2026-12-04`), with **0** missing values remaining after cleaning.
- **Total Bank Deposits (`DPSACBW027SBOG`)**: latest **19,929.2** (+14.30% vs end-2023), currently in **Uptrend**.
- **Period range for Total Bank Deposits**: low of **17,403.8** (2024-01-12) to high of **19,929.2** (2026-12-04).
- **Unusual-move alerts**: **16** flagged for `DPSACBW027SBOG` (|change| > 2x prior 13-period std dev).
- **Total Loans & Leases (`TOTLL`)**: latest **14,311.7** (+16.69% since end-2023).
- **Commercial & Industrial Loans (`TOTCI`)**: latest **3,025.5** (+9.54% since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `DPSACBW027SBOG` | Total Bank Deposits | Weekly, billions of dollars | [DPSACBW027SBOG](https://fred.stlouisfed.org/series/DPSACBW027SBOG) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |
| `TOTLL` | Total Loans & Leases | Weekly, billions of dollars | [TOTLL](https://fred.stlouisfed.org/series/TOTLL) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |
| `TOTCI` | Commercial & Industrial Loans | Weekly, billions of dollars | [TOTCI](https://fred.stlouisfed.org/series/TOTCI) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |
| `RELACBW027SBOG` | Real Estate Loans | Weekly, billions of dollars | [RELACBW027SBOG](https://fred.stlouisfed.org/series/RELACBW027SBOG) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |
| `CLSACBW027SBOG` | Consumer Loans | Weekly, billions of dollars | [CLSACBW027SBOG](https://fred.stlouisfed.org/series/CLSACBW027SBOG) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |
| `CASACBW027SBOG` | Bank Cash Assets | Weekly, billions of dollars | [CASACBW027SBOG](https://fred.stlouisfed.org/series/CASACBW027SBOG) | 2026-12-18 04:46 CT | 1973-01-03 to 2026-12-02 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `Bank Cash Assets` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
