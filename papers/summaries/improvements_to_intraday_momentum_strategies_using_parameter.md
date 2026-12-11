# Improvements to Intraday Momentum Strategies Using Parameter Optimization and Different Exit Strategies

**Authors:** Ákos Maróy  
**Year:** 2025  **Type:** industry  **Read:** abstract_only  
**Source:** https://forums.bearbulltraders.com/topic/4002-improvements-to-intraday-momentum-strategies-using-parameter-optimization-and-different-exit-strategies/

> Re-optimising all parameters of the Zarattini-Aziz-Barbon noise-boundary SPY momentum strategy and switching exits to VWAP, VWAP+ladder or ladder improves results.

## Findings
- Exit strategies and full parameter optimisation improve the noise-boundary intraday momentum strategy. — *Author abstract posted on forum*
- Reported 'Sharpe ratios over 3.0 and annualized returns of over 50%'. — *Abstract; in-sample optimisation, no OOS detail seen*
- Best exits named: VWAP, VWAP & Ladder, Ladder. — *Abstract*

## The WHY
**Pattern:** Institutional constraint / forced flow (inherited from Beat the Market)

Same as the base noise-band momentum: hedging and forced flows extend moves that break the noise boundary; exits only change how much of the move is kept.

- **Who is forced / predictable:** Gamma-short dealers and LETF rebalancers (base paper's WHY).
- **Why it persists:** Unchanged from the base strategy.
- **What would kill it:** Gains coming only from optimising every parameter in-sample — classic overfit; the Sharpe >3 claim is a red flag.
- **Paper's view vs ours:** Paper is an optimisation exercise, no new WHY.

## Setting
- Markets: US
- Instruments: SPY
- Period: not found  Frequency: intraday  Holding: intraday

## Reported results
Sharpe > 3.0, annual return > 50% (author abstract, in-sample optimisation).

## Tradable edge (our framing)
Only the exit idea is worth keeping: test VWAP-trailing and ladder (scale-out) exits as pre-registered variants on noise_area_momentum_es / Dual Noise Zone on NQ, holding the entry fixed. Do not re-optimise the band parameters.

## Angles to test
- VWAP-cross exit vs base trailing stop on NQ Dual Noise Zone
- Ladder scale-out (e.g. thirds) vs single exit

## Decay risk: high
Heavily optimised; edge claims likely inflated.

## Data fit
Exit variants testable on NQ/ES 1-min.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Only the author's abstract (forum post) was read; SSRN 5095349 blocked
- Sharpe>3 is from full-parameter optimisation — treat as overfit until shown otherwise
