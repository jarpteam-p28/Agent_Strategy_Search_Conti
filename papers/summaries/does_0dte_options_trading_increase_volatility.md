# Does 0DTE Options Trading Increase Volatility?

**Authors:** (Quantpedia lists Greg Adams et al.; index lists Dim, Eraker, Vilkov — unresolved)  
**Year:** None  **Type:** academic  **Read:** abstract_only  
**Source:** https://quantpedia.com/do-sp500-0dtes-options-increase-market-volatility/

> 0DTE presence dampens S&P 500 volatility because market makers' hedging needs shift toward positive gamma, mainly from positions accumulated before expiration day.

## Findings
- S&P 500 return volatility is lower by about 60 annualized bps on days with 0DTE trading. — *Quantpedia summary; identified from Tuesdays/Thursdays before May 2022*
- Pre-existing positions raise hedging needs by about 24 bps on expiration day; new 0DTE positions add about 3 bps. — *Quantpedia summary*
- Net gamma affects volatility over the next ~10 minutes and the effect dissipates after about one hour. — *Quantpedia summary*

## The WHY
**Pattern:** Execution mechanics of big players (dealer gamma hedging)

When dealers are net long gamma they sell rallies and buy dips, damping short-horizon moves; the gamma comes mostly from options that roll into 0DTE status.

- **Who is forced / predictable:** Options market makers delta-hedging.
- **Why it persists:** Hedging is mechanical and continuous.
- **What would kill it:** Dealer positioning flips to net short gamma (then the same mechanism amplifies moves).
- **Paper's view vs ours:** Consistent; we lack gamma data so we can only use expiry-day calendar as a proxy.

## Setting
- Markets: US
- Instruments: S&P 500 index, E-mini S&P futures order flow
- Period: not found  Frequency: intraday  Holding: minutes

## Reported results
Volatility ~60 annualized bps lower on 0DTE days (secondary source).
- Hedging multiplier about -4
- Gamma effect horizon ~10 minutes, gone after ~1 hour

## Tradable edge (our framing)
No direct rule. Supports using the expiry-day calendar (pre-May-2022 Tue/Thu introduction, then daily) as a regime label: breakout/momentum systems on ES should do worse and mean-reversion better on high-positive-gamma days. Add as a split to expiration_pin_es and opex_regime_switch_es; do not build a new spec without gamma data.

## Angles to test
- Split ORB/noise-band results by 0DTE-expiry vs non-expiry days before May 2022
- Compare ES intraday range on Mon/Wed/Fri vs Tue/Thu before 2022

## Decay risk: medium
Daily 0DTE expiries since 2022 remove the calendar contrast.

## Data fit
Calendar proxy testable on ES 2016-2022; true gamma needs options data (not in inventory).

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Read from Quantpedia's secondary summary only; SSRN 4426358 blocked
- Title/authors on Quantpedia (Adams et al., SSRN 5641974) differ from the index entry — may be a different paper; check before relying on it
