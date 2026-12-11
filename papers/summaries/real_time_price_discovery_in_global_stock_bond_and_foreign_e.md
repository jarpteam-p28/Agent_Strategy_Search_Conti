# Real-time price discovery in global stock, bond and foreign exchange markets

**Authors:** Torben G. Andersen, Tim Bollerslev, Francis X. Diebold, Clara Vega  
**Year:** 2007  **Type:** academic  **Read:** web_fetch  
**Source:** https://www.federalreserve.gov/pubs/ifdp/2006/871/ifdp871.htm

> US macro news produces immediate conditional-mean jumps in stock, bond and FX futures; the stock market response to news depends on the business cycle (good news is bad for stocks in expansions and good in contractions).

## Findings
- Announcements produce conditional mean jumps; analysed from 10 minutes before to 1.5 hours after releases on 5-minute returns. — *IFDP 871 text*
- Equity response depends on the state of the economy. — *IFDP 871*
- S&P on T-bond coefficient: 0.204 (t 25.33) in expansions vs -0.192 (t -3.88) in contractions. — *summary of tables*
- S&P-T-bond correlation: -0.129 full sample, 0.071 expansion, -0.300 contraction. — *Table 3*
- Samples: FX and T-bond 1992-2002; S&P from 1994; regression sample Jul 1998 - Dec 2002 (T = 15,764). — *IFDP 871*

## The WHY
**Pattern:** Information arrival / discount-rate vs cash-flow channel

Strong macro news raises expected cash flows (good for stocks) but also expected rates (bad); which dominates depends on the cycle, so the sign of the stock response flips.

- **What would kill it:** Stable sign of ES reaction to news regardless of regime (would mean no regime dependence).

## Setting
- Markets: US, Germany, UK, Japan
- Instruments: S&P 500 futures, T-bond futures, FX, European index futures
- Period: 1992-2002 (stocks 1994/1998-2002)  Frequency: 5-minute  Holding: 10 min before to 90 min after release

## Reported results
News moves means immediately; equity sign depends on business cycle.
- S&P on T-bond 0.204 (t 25.33) expansion vs -0.192 (t -3.88) contraction

## Tradable edge (our framing)
No directional rule (the jump happens within minutes and the sign depends on the news surprise, which we do not have). Use: macro release days are high-information days; for intraday momentum/ORB that may help (wide range), and the stock-bond sign flip is a reason to split macro-day results by regime (2022 inflation regime vs 2014-2019).

## Angles to test
- Split macro_announcement_day_long_es by 2022 (rate-shock) vs other years
- Treat 08:30 ET release days as a range-expansion filter for ORB

## Decay risk: low
Price discovery on news is structural.

## Data fit
ES/NQ 1-min plus public BLS/BEA calendar (approved); surprise data not in inventory.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Fed IFDP 871 page read verbatim to about 32%; rest from the fetch summary
- Old sample (to 2002)
