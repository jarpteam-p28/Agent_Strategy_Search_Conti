# Market Predictability Before the Closing Bell Rings

**Authors:**   
**Year:** 2024  **Type:** academic  **Read:** abstract_only  
**Source:** https://doi.org/10.3390/risks12110180

> Not verified: the paper could not be fetched. From the title alone, it appears to study whether returns just before the close (the last part of the session) can be predicted from earlier intraday information. Treat everything below as a hypothesis to check against the paper.

## Findings
- I could not read the paper or its abstract. The fetch tool blocked the DOI link, and it refused the MDPI URLs because they had not appeared in earlier results. I have no verified findings, sample, market, period or numbers. — *No evidence read. The title suggests the topic is end-of-day (pre-close) return predictability, which resembles the intraday momentum literature (Gao, Han, Li and Zhou 2018, among others). That link is my inference, not something I confirmed.*

## The WHY
**Pattern:** Unverified. Candidate patterns, if the paper does document last-period predictability: (a) execution mechanics of big players (MOC/benchmark-close orders, leveraged-ETF and options-hedging rebalancing, and dealer gamma hedging all concentrate flow into the last 30 minutes); (b) liquidity constraints on large orders (funds slice parent orders so earlier-session imbalance spills into the close).

Cannot be confirmed from the paper. The generic mechanism is that rebalancing and hedging demand arrives late in the day and is correlated with the day's earlier move, so the early or midday return predicts the final-period return.

- **Who is forced / predictable:** Likely candidates, unverified: leveraged and inverse ETF issuers (daily rebalancing at the close), index and benchmark-tracking funds (closing-price execution), and options dealers hedging gamma.
- **Why it persists:** Unverified. It would persist only if the flows are structural, such as mandates and daily rebalancing rules. It would not persist if it were a pure statistical pattern.
- **What would kill it:** Unverified. Plausible killers: closing auctions that absorb the imbalance, dealer gamma positioning flipping sign (e.g. 0DTE-era long gamma on expiry days), a drop in leveraged-ETF AUM, or wide adoption of the signal.
- **Paper's view vs ours:** Not available, because I could not read the paper.

## Setting
- Markets: 
- Instruments: 
- Period: unknown  Frequency: unknown (probably intraday)  Holding: unknown (probably the final part of the session)

## Reported results
Not read
- Costs: Unknown

## Tradable edge (our framing)
Provisional, to be confirmed once the paper is read. Test whether the return from the open, or from the midday session to about 15:00 ET, predicts the direction of the final 30 minutes in ES and NQ 1-minute data. Hold a fixed time exit at the close, with no stop while developing, and compare against an always-long baseline over the same slices. The WHY would be closing-time rebalancing and hedging flows. Validate in-sample/out-of-sample and report results pre and post 2022.

## Angles to test
- ES and NQ: signal from the first 30 minutes or from the return up to 15:30 ET, predicting the last 30 minutes.
- Condition on volatility and on signal strength, and split by regime, pre and post 2022 (0DTE era).
- Test one side only (long) against an always-long last-30-minute baseline.
- Split by expiry days and by the 15:50 imbalance window.
- Combine with an overnight drift or an opening range signal to build an uncorrelated strategy.

## Decay risk: medium
Unknown, since I haven't read the paper. Related intraday momentum effects are well published (2018 onward) and are regime-dependent, so decay is plausible. The paper itself came out in 2024.

## Data fit
Probably good for ES, which has 1-minute bars from 2013 to 2026. NQ has 1-minute bars from 2021. Both cover the last 30 minutes of RTH. The paper's actual universe is unknown; if it uses single stocks or other markets, those would be missing from the inventory. Costs to model: NQ round trip of about $19, and about 2 points of friction per the MNQ falsification study. A re-run with the paper in hand is needed to set the rules.

## Caveats
- I could not access the paper. Every statement here beyond the title is inference, not reading.
- Please rerun the Reader with a working PDF or a different URL (the MDPI PDF or an SSRN mirror) before anything is built on this.
- Authors and the specific markets and sample are unknown.

## Cited papers worth reading
- Market Intraday Momentum (2018)
