# Regime-dependent opening range breakout returns in Nasdaq-100 futures: a pre-registered study with a complete negative-result registry

**Authors:** Justin Chuk  
**Year:** 2026  **Type:** academic  **Read:** abstract_only  
**Source:** None

> Not read: no URL was supplied and the fetch tool refused every guessed URL. From the title alone, opening range breakout returns in Nasdaq-100 futures appear to depend on the market regime, and the study pre-registered its tests and published every failed one.

## Findings
- UNVERIFIED, inferred from the title only: ORB returns on Nasdaq-100 futures (NQ/MNQ) differ by regime, so the unconditional ORB is probably weak or inconsistent and the edge sits in particular regimes. — *Title only. I saw no numbers, sample period, regime definition or cost assumptions.*
- UNVERIFIED, inferred from the title only: the study was pre-registered and reports a complete registry of negative results. That suggests the tested variants and filters are disclosed, which limits data-mining bias. — *Title only.*

## The WHY
**Pattern:** Information arrives while the market is closed, and is digested slowly once it opens (the ORB WHY from transcript 01). The regime dependence is probably the volatility/gamma/overnight-gap state that decides whether the opening imbalance carries through or gets absorbed. This is my hypothesis, not the paper's stated explanation.

Overnight news and positioning collide in the first 30 minutes. In some regimes the imbalance is too big to absorb and it carries through the day. In others it is absorbed or mean-reverts. Which regime applies is likely set by overnight gap size, prior-day range or volatility, and dealer gamma positioning, especially since 0DTE options grew. The paper's actual regime variable is unknown.

- **Who is forced / predictable:** Funds that can only trade from 9:30 ET, and VWAP/execution algos that trade in the direction of the move. Dealers hedging gamma either amplify or dampen the move depending on whether they are net short or long gamma.
- **Why it persists:** The institutional trading-hours constraint and the overnight information buildup are structural. The regime dependence means the effect shows up only part of the time.
- **What would kill it:** Pension and other funds being allowed to trade pre-market, deeper pre-open price discovery, dealers staying net long gamma (which dampens breakouts), or regime filters that turn out to be unstable out of sample.

## Setting
- Markets: US equity index futures
- Instruments: Nasdaq-100 futures (NQ/MNQ), presumably
- Period: unknown  Frequency: unknown, presumably intraday  Holding: intraday, presumably

## Reported results
Not read. No results were verified.
- Costs: Unknown

## Tradable edge (our framing)
Treat ORB on NQ as a conditional strategy, not an always-on one. Take the breakout of the first 30 minutes only in regimes that favor continuation (for example a large overnight gap, high prior-day range, or elevated volatility). Test long-only first. Use a time exit and size by range width. Judge it against the zero-intelligence baseline of always being long. Since I have not read the paper, the regime definition and numbers must come from our own in-sample work, not from this paper.

## Angles to test
- Test the same regime filter on ES, which has data back to 2013 and gives a longer out-of-sample window.
- Long-only versus both sides.
- Report results before and after 2022 and by signal strength, as the playbook requires for intraday momentum.
- Condition on overnight gap size, prior-day ATR and volatility regime.
- ORB on the overnight session.
- Combine the regime filter with a VWAP or slope trend filter.
- Use the paper's negative-result registry as a to-do list of ideas not to retest, once the paper is read.

## Decay risk: medium
ORB is widely known and published, and the 0DTE-era literature says intraday momentum has weakened or become regime-dependent. The paper is from 2026, so it has not had time to decay, but the evidence behind that is unverified.

## Data fit
Probably testable. Our NQ 1-min bars (2021-07 to 2026-09, built from ticks) cover the ORB, and ES 1-min goes back to 2013 as a cross-check. We cannot test NQ before mid-2021. The regime variables the paper uses are unknown. Volatility, gap and prior-range regimes can be built from our bars. VIX or options-based gamma regimes are not in the inventory. The paper's own pre-registered protocol and negative-result list would still need to be read.

## Caveats
- I did not read this paper. No URL was supplied and web_fetch could not reach any guessed URL.
- Every finding is inferred from the title and must be checked against the full text before anyone uses it.
- The WHY is my hypothesis, not the authors' explanation.
- The paper's regime definitions, parameters and results are unknown.
