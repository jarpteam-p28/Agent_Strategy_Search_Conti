# End-of-Day Reversal

**Authors:** A. Soebhag, G. Baltussen, Z. Da  
**Year:** 2025  **Type:** academic  **Read:** abstract_only  
**Source:** https://optionmetrics.com/research/a-soebhag-g-baltussen-and-z-da-end-of-day-reversal/

> In the cross-section of US stocks, intraday losers rebound and winners give back in the last 30 minutes of the trading day; the effect is distinct from market-level intraday momentum.

## Findings
- Sharp cross-sectional intraday return reversal in the last 30 minutes of the trading day. — *OptionMetrics research summary (secondary); no numbers given*
- The reversal is distinct from market intraday momentum and comes mainly from positive price pressure on intraday losers. — *OptionMetrics summary*
- Not explained by liquidity or gamma hedging; attributed to attention-induced retail buying and short-seller risk management at the close. — *OptionMetrics summary*

## The WHY
**Pattern:** Predictable participant behaviour near the close (retail attention + short sellers covering before the overnight)

Short sellers cut risk into the close and attention-driven retail buyers step into the day's losers, lifting losers in the final half hour.

- **Who is forced / predictable:** Short sellers managing overnight risk; attention-driven retail.
- **Why it persists:** Overnight risk management is a hard constraint for short books.
- **What would kill it:** If the index-level last-30-minute move stays momentum-signed (as in Gao et al.), the stock-level reversal does not transfer to ES.
- **Paper's view vs ours:** Same channel; we only care whether it dampens the index-level last-half-hour momentum on big down days.

## Setting
- Markets: US equities
- Instruments: US single stocks
- Period: not found  Frequency: intraday  Holding: last 30 minutes

## Reported results
No numbers available from the secondary summary.

## Tradable edge (our framing)
Not a direct ES/NQ rule (cross-sectional). Useful as a conditioning hypothesis: on days where the first-to-15:30 index move is strongly negative, short-covering and loser buying could weaken the last-half-hour momentum short side. Test as a split inside noise_area_last_half_hour_es (short side on down days vs long side on up days) rather than a new spec.

## Angles to test
- Split last-half-hour momentum results by sign of the day move (losers' pressure should hurt the short side)
- Compare ES vs NQ last-half-hour on big down days

## Decay risk: medium
Retail attention flows and 0DTE activity have changed the close since 2020.

## Data fit
Index-level implication testable on ES/NQ 1-min; the paper's own test needs stock-level intraday data we do not have.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Read from a secondary summary only (OptionMetrics research page); full PDF (nd.edu / SSRN 5039009) blocked in this session
- No numbers recorded — none were in the source read
