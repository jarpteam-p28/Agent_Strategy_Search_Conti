# Momentum Crashes

**Authors:** Kent D. Daniel, Tobias J. Moskowitz  
**Year:** 2013  **Type:** academic  **Read:** abstract_only  
**Source:** https://www.chicagobooth.edu/review/understanding-momentum-crashes

> Momentum crashes cluster when bear markets end and volatility is high, because the loser leg carries high beta and rebounds hardest; scaling momentum exposure down when volatility is high avoids much of the damage.

## Findings
- Crashes cluster in rebound phases after bear markets (panic states). — *Chicago Booth Review summary*
- Loser portfolios carry high market beta after declines, so momentum becomes short an option on the market rebound. — *Chicago Booth Review summary*
- Dynamic momentum (more exposure when volatility is low, less when high) improves the strategy. — *summary; formula not given on the page*
- Worst months for a top/bottom-decile momentum strategy were July and August 1932. — *summary*

## The WHY
**Pattern:** Risk regime / option-like payoff

After a crash, losers are high-beta; a sharp market rebound hits short-loser books, so momentum payoffs are negatively skewed in high-volatility, post-drawdown states.

- **Why it persists:** Behavioural under-reaction plus beta time-variation are structural.
- **What would kill it:** Momentum returns no longer depending on volatility state.
- **Paper's view vs ours:** Our use is only the regime lesson for time-series/intraday momentum on indices.

## Setting
- Markets: US equities
- Instruments: stock momentum portfolios
- Period: not found (includes 1932)  Frequency: monthly/daily  Holding: months

## Reported results
No statistics recorded beyond the 1932 worst months (secondary source).

## Tradable edge (our framing)
Cross-sectional itself (out of our data), but the regime lesson transfers: momentum-type index strategies are most fragile right after a drawdown when volatility is high and the market starts to rebound. For ES daily trend overlays this argues for cutting exposure in post-drawdown high-vol states; note that intraday momentum (Gao et al.) does the opposite — it pays MORE on high-vol days. Combos should keep these separate.

## Angles to test
- Check trend_risk_timing_overlay_es around 2009-03, 2020-04, 2022-11 rebounds
- Contrast daily-horizon momentum (crash-prone in high vol) with intraday momentum (better in high vol)

## Decay risk: low
Mechanism is about beta dynamics, not a crowded anomaly.

## Data fit
Index-level regime lesson testable on ES daily; stock momentum not testable.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Read only from a secondary summary (Chicago Booth Review); SSRN/NBER PDF not read
- Paper itself is cross-sectional; kept in scope only for the time-series/regime lesson
