# Market Briefing Memo: U.S. Commercial Banking Deposits & Lending Monitor (H.8)

**As of 2026-12-04**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-04**, **Total Bank Deposits (`DPSACBW027SBOG`)** stood at **19,929.2**, a move of **+14.30%** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **16** unusual-move alerts flagged across the 153-week window.

## Current dashboard snapshot

- **Total Bank Deposits (`DPSACBW027SBOG`)**: latest **19,929.2** (+14.30% since end-2023), range 17,403.8 to 19,929.2, currently in **Uptrend** (MA4: 19,894.5, MA13: 19,780.9).
- **Total Loans & Leases (`TOTLL`)**: latest **14,311.7** (+16.69% since end-2023), range 12,268.2 to 14,311.7, currently in **Uptrend** (MA4: 14,286.4, MA13: 14,205.4).
- **Commercial & Industrial Loans (`TOTCI`)**: latest **3,025.5** (+9.54% since end-2023), range 2,646.4 to 3,025.5, currently in **Uptrend** (MA4: 3,018.1, MA13: 2,994.0).
- **Real Estate Loans (`RELACBW027SBOG`)**: latest **5,875.9** (+6.12% since end-2023), range 5,543.8 to 5,875.9, currently in **Uptrend** (MA4: 5,870.4, MA13: 5,857.4).
- **Consumer Loans (`CLSACBW027SBOG`)**: latest **1,934.5** (+2.00% since end-2023), range 1,812.5 to 1,935.8, currently in **Uptrend** (MA4: 1,934.5, MA13: 1,932.9).
- **Bank Cash Assets (`CASACBW027SBOG`)**: latest **3,068.7** (-13.59% since end-2023), range 2,926.1 to 3,642.2, currently in **Downtrend** (MA4: 3,074.6, MA13: 3,120.8).

## Extremes and risk alerts

- **Total Bank Deposits period low**: 17,403.8 on **2024-01-12**.
- **Total Bank Deposits period high**: 19,929.2 on **2026-12-04**.
- **Regime thresholds (Bank Cash Assets)**: Low <= **3118.5332**, High > **3320.4006**.

## What to watch

- Whether commercial bank deposit growth keeps pace with total loan expansion.
- Whether cash assets remain comfortably above their 13-week moving average.

*Data: Federal Reserve Bank of St. Louis (FRED) series DPSACBW027SBOG, TOTLL, TOTCI, RELACBW027SBOG, CLSACBW027SBOG, CASACBW027SBOG. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
