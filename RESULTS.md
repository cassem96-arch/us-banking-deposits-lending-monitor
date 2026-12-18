# RESULTS: U.S. Commercial Banking Deposits & Lending Monitor (H.8)

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-05 to 2026-12-04** (153 weeks).

## Data cleaning log

- Frequency: **weekly** (warm-up from `2023-06-01`)
- Rows loaded (incl. warm-up): **183**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **0**
- Single-series gap values forward-filled: **0**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **153**

## Period summary (2024-01-05 to 2026-12-04)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Total Bank Deposits (`DPSACBW027SBOG`) | 17,436.1 | 19,929.2 | +14.30% | 17,403.8 (2024-01-12) | 19,929.2 (2026-12-04) | 16 | Uptrend |
| Total Loans & Leases (`TOTLL`) | 12,264.4 | 14,311.7 | +16.69% | 12,268.2 (2024-01-05) | 14,311.7 (2026-12-04) | 30 | Uptrend |
| Commercial & Industrial Loans (`TOTCI`) | 2,762.0 | 3,025.5 | +9.54% | 2,646.4 (2025-04-04) | 3,025.5 (2026-12-04) | 15 | Uptrend |
| Real Estate Loans (`RELACBW027SBOG`) | 5,536.9 | 5,875.9 | +6.12% | 5,543.8 (2024-01-05) | 5,875.9 (2026-12-04) | 18 | Uptrend |
| Consumer Loans (`CLSACBW027SBOG`) | 1,896.5 | 1,934.5 | +2.00% | 1,812.5 (2025-01-17) | 1,935.8 (2026-11-06) | 16 | Uptrend |
| Bank Cash Assets (`CASACBW027SBOG`) | 3,551.1 | 3,068.7 | -13.59% | 2,926.1 (2025-12-05) | 3,642.2 (2024-02-09) | 14 | Downtrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Total Bank Deposits | 2024 | 52 | 17,436.1 | 17,879.1 | +2.54% | 5 | 4 | 1 |
| Total Bank Deposits | 2025 | 52 | 17,879.1 | 18,643.9 | +4.28% | 6 | 5 | 1 |
| Total Bank Deposits | 2026 | 49 | 18,643.9 | 19,929.2 | +6.89% | 5 | 5 | 0 |
| Total Loans & Leases | 2024 | 52 | 12,264.4 | 12,610.0 | +2.82% | 4 | 4 | 0 |
| Total Loans & Leases | 2025 | 52 | 12,610.0 | 13,333.4 | +5.74% | 15 | 15 | 0 |
| Total Loans & Leases | 2026 | 49 | 13,333.4 | 14,311.7 | +7.34% | 11 | 11 | 0 |
| Commercial & Industrial Loans | 2024 | 52 | 2,762.0 | 2,795.9 | +1.23% | 5 | 3 | 2 |
| Commercial & Industrial Loans | 2025 | 52 | 2,795.9 | 2,716.2 | -2.85% | 4 | 2 | 2 |
| Commercial & Industrial Loans | 2026 | 49 | 2,716.2 | 3,025.5 | +11.38% | 6 | 5 | 1 |
| Real Estate Loans | 2024 | 52 | 5,536.9 | 5,617.4 | +1.45% | 4 | 3 | 1 |
| Real Estate Loans | 2025 | 52 | 5,617.4 | 5,736.7 | +2.12% | 6 | 6 | 0 |
| Real Estate Loans | 2026 | 49 | 5,736.7 | 5,875.9 | +2.43% | 8 | 7 | 1 |
| Consumer Loans | 2024 | 52 | 1,896.5 | 1,931.9 | +1.86% | 4 | 3 | 1 |
| Consumer Loans | 2025 | 52 | 1,931.9 | 1,861.3 | -3.65% | 5 | 3 | 2 |
| Consumer Loans | 2026 | 49 | 1,861.3 | 1,934.5 | +3.93% | 7 | 6 | 1 |
| Bank Cash Assets | 2024 | 52 | 3,551.1 | 3,233.2 | -8.95% | 6 | 2 | 4 |
| Bank Cash Assets | 2025 | 52 | 3,233.2 | 3,012.1 | -6.84% | 4 | 1 | 3 |
| Bank Cash Assets | 2026 | 49 | 3,012.1 | 3,068.7 | +1.88% | 4 | 3 | 1 |

## Regime analysis (Bank Cash Assets terciles)

Tercile cut points computed from `CASACBW027SBOG` over the analysis window: Low <= **3118.5332**, Medium, High > **3320.4006**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Total Bank Deposits | Low | 51 | 18,993.1 | +0.10% | +0.22% | 3 | 5.9% |
| Total Bank Deposits | Medium | 51 | 18,414.5 | +0.11% | +0.20% | 8 | 15.7% |
| Total Bank Deposits | High | 51 | 17,707.3 | +0.06% | +0.19% | 5 | 9.8% |
| Total Loans & Leases | Low | 51 | 13,618.5 | +0.14% | +0.15% | 15 | 29.4% |
| Total Loans & Leases | Medium | 51 | 13,069.1 | +0.10% | +0.11% | 11 | 21.6% |
| Total Loans & Leases | High | 51 | 12,495.5 | +0.06% | +0.09% | 4 | 7.8% |
| Commercial & Industrial Loans | Low | 51 | 2,819.5 | +0.12% | +0.36% | 8 | 15.7% |
| Commercial & Industrial Loans | Medium | 51 | 2,766.3 | +0.03% | +0.25% | 3 | 5.9% |
| Commercial & Industrial Loans | High | 51 | 2,739.8 | +0.04% | +0.17% | 4 | 7.8% |
| Real Estate Loans | Low | 51 | 5,769.3 | +0.06% | +0.07% | 8 | 15.7% |
| Real Estate Loans | Medium | 51 | 5,688.3 | +0.02% | +0.05% | 6 | 11.8% |
| Real Estate Loans | High | 51 | 5,606.9 | +0.04% | +0.06% | 4 | 7.8% |
| Consumer Loans | Low | 51 | 1,882.0 | -0.03% | +0.26% | 10 | 19.6% |
| Consumer Loans | Medium | 51 | 1,873.0 | +0.03% | +0.13% | 4 | 7.8% |
| Consumer Loans | High | 51 | 1,892.7 | +0.04% | +0.11% | 2 | 3.9% |
| Bank Cash Assets | Low | 51 | 3,017.9 | -0.39% | +1.25% | 5 | 9.8% |
| Bank Cash Assets | Medium | 51 | 3,236.4 | -0.03% | +1.33% | 5 | 9.8% |
| Bank Cash Assets | High | 51 | 3,417.9 | +0.18% | +1.03% | 4 | 7.8% |
