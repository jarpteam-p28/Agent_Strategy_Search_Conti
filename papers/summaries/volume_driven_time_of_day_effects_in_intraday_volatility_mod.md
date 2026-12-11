# Volume-driven time-of-day effects in intraday volatility models

**Authors:** Martins, Virbickaitė, Nguyen, Lopes  
**Year:** 2025  **Type:** academic  **Read:** web_fetch  
**Source:** https://www.oru.se/globalassets/oru-sv/institutioner/hh/workingpapers/workingpapers2025/wp-14-2025.pdf

> A large part of intraday volatility seasonality in E-mini S&P/Nasdaq, Euro FX and WTI futures is driven by volume; a volume-aware 5-minute volatility model fits better and a volatility-managed position built on it has high Sharpe in ES/NQ out of sample (2022-2024).

## Findings
- Sample Jan 3 2016 - Aug 30 2024; out-of-sample Jan 1 2022 - Aug 30 2024; 5-minute returns, 276 windows per day. — *PDF text*
- Instruments: E-mini S&P 500, E-mini Nasdaq 100, Euro FX, WTI futures. — *PDF*
- Volume-driven share of the time-of-day effect: 45.42 (Nasdaq) and 38.94 (S&P). — *Table 2*
- Mincer-Zarnowitz R²: 0.748 Nasdaq, 0.733 S&P, 0.652 Euro, 0.689 WTI. — *Table 2*
- Volatility-managed returns / Sharpe (proposed model): Nasdaq 0.79% / 3.28; S&P 0.64% / 3.52; Euro 0.00% / 0.05; WTI 0.32% / 0.81. — *Table 4 (from summary portion; the text gives unmanaged Nasdaq Sharpe 0.13 vs 0.14 in the table)*
- Sunday 18:00 ET reopen: volatility rises to about 1.5-1.75x baseline and fades within 30 minutes; other spikes at 03:00 ET London open, 08:15 ET ECB fixing, 09:30 ET. — *PDF*

## The WHY
**Pattern:** Execution mechanics / time-of-day liquidity

Volatility follows volume: scheduled liquidity events (opens, fixings, reopen) concentrate trading and price discovery; models that ignore volume misread volatility.

- **What would kill it:** Volume-vol link breaking down; no edge in direction — this is a sizing tool.

## Setting
- Markets: US, FX, Energy
- Instruments: ES, NQ, 6E, CL
- Period: 2016-01 to 2024-08 (OOS 2022-2024)  Frequency: 5-minute  Holding: 5-minute rebalanced

## Reported results
Volume-aware intraday vol model; vol-managed Sharpe 3.28 (NQ) / 3.52 (ES) in OOS 2022-2024 per Table 4.
- Volume share 45.42 NQ / 38.94 ES
- MZ R² 0.733-0.748 for ES/NQ
- Costs: not found

## Tradable edge (our framing)
Not a direction signal. Use: (1) a volume-scaled sizing rule for intraday strategies (risk per trade ∝ 1/forecast 5-min vol); (2) a reason to avoid trading the first 30 minutes after the Sunday reopen and the 03:00 ET London-open spike with tight stops. The Sharpe 3+ for 5-minute vol management is pre-cost and almost certainly not tradable at 5-minute rebalancing.

## Angles to test
- Size session_orb_asia_london_nq by forecast vol at the London open
- Skip first 30 minutes after the Sunday reopen in overnight specs

## Decay risk: low
Volume-volatility link is structural.

## Data fit
ES/NQ 1-min with volume available; OOS window overlaps our protected 2024 — use only 2016-2023 for anything we fit.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- PDF read through about 58% verbatim; rest via the fetch tool summary
- Sharpe numbers are for 5-minute rebalanced vol-managed exposure, likely pre-cost; do not treat as a strategy result
- Their OOS period includes 2024 — for us 2024+ stays protected
