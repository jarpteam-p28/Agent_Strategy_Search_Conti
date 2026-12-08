# From Pinning to Amplification: Evidence of a Regime Shift in S&P 500 Options Expiration Dynamics, 2016-2025

**Authors:**   
**Year:** 2026  **Type:** academic  **Read:** abstract_only  
**Source:** https://doi.org/10.2139/ssrn.6564078

> Based on the title alone (the paper could not be fetched), the paper claims that S&P 500 options-expiration days moved from price pinning toward strikes to amplified moves between 2016 and 2025; the numbers are unverified.

## Findings
- The only information available is the title. It points to a regime shift in S&P 500 options-expiration behaviour over 2016-2025, from pinning (price drawn toward large open-interest strikes) to amplification (moves extended on expiry days). — *Title only. The DOI and SSRN pages could not be fetched, so there are no sample details, statistics or magnitudes. Nothing here should be treated as a verified result.*

## The WHY
**Pattern:** Execution mechanics of big players (dealer hedging flows). This is a hypothesis from the title and our own priors, not something read in the paper.

Dealers hedge option books by trading the underlying. When they are net long gamma, they sell rallies and buy dips, which dampens moves and produces pinning. When they are net short gamma, or when 0DTE and short-dated volume changes positioning, hedging goes with the move and amplifies it. Expiry concentrates this gamma in one session, so the sign of dealer gamma sets the regime.

- **Who is forced / predictable:** Market makers and dealers must delta-hedge mechanically. Customers who roll, close or exercise around expiry add to the flow.
- **Why it persists:** Hedging is a risk-management requirement, so it persists. The regime itself is unstable and depends on who holds which side of the options, which has shifted with the growth of 0DTE and retail option flow.
- **What would kill it:** A reversal in dealer positioning, for example dealers returning to structurally long gamma on expiry days. Other threats are widespread adoption of the same trade, and changes in the expiry calendar or product structure such as more daily expiries diluting monthly-expiry concentration.
- **Paper's view vs ours:** Not known, because the paper was not read. Our playbook notes say dealers have been net long gamma on expiry days since 0DTE (Adams et al. 2025). That sits uneasily with an 'amplification' story, so the direction of the shift needs checking against the paper's actual claims.

## Setting
- Markets: US equity index options / S&P 500
- Instruments: S&P 500 index and options (per title)
- Period: 2016-2025 (per title)  Frequency: unknown  Holding: unknown

## Reported results
Not available: the paper could not be read.
- Costs: unknown

## Tradable edge (our framing)
Unverified until the paper is read. The candidate edge is to classify each options-expiry session (monthly and weekly, and later 0DTE) as a pinning or an amplification regime using an observable proxy. Proxies include the overnight gap, the morning move relative to ATR, and the distance to the nearest large round-number strike. Then fade moves in pinning regimes and follow them in amplification regimes. Test fixed-hold, 1-contract versions on ES against an always-long baseline, with results split by year and by pre/post 2022.

## Angles to test
- Test ES return and range on monthly and quarterly expiry days versus normal days, by year, to see whether the pinning-to-amplification shift shows in our data.
- Test the opex-week pattern: Monday-to-Thursday drift into expiry, then the Friday move.
- Split Friday expiry sessions into the first hour and the last 90 minutes to find where amplification shows up.
- Look at the expiry-day close-to-open effect: whether Friday moves reverse or extend on Monday.
- Run NQ only on 2021 onward, comparing pre- and post-2022 regimes.
- Combine with the gamma-level crossing continuation findings from transcript 04 as a regime filter.
- Test long-only versus short-only, since breakdowns on expiry days may behave differently.

## Decay risk: high
The regime has already changed once by the paper's own account, and it was published in 2026. Gamma and expiry effects are widely followed. Any edge from the pinning-to-amplification shift depends on dealer positioning that keeps moving.

## Data fit
Partly testable on ES 1-minute data (2013-2026, ETH and RTH), which covers the 2016-2025 window. We can flag the monthly third Friday, quarterly expiries and weekly expiry days from the calendar. NQ is only available from 2021. Missing: option open interest, strike-level gamma, and dealer positioning data. Without them, any pinning-to-strike test would have to use round-number strikes as a proxy. 0DTE volume data would also be needed for a proper regime classification.

## Caveats
- The full text and abstract could not be accessed (DOI and SSRN fetches failed). All content here is inferred from the title.
- No numbers, sample details or authors were verified. Re-read the paper before building anything from it.
- The direction and timing of the regime shift are unconfirmed.
