# ATR as State, Not Signal: Multiscale Forecasting of Extreme Intraday Risk in Equity Index Futures

**Authors:** José Enrique Delgado  
**Year:** 2026  **Type:** academic  **Read:** abstract_only  
**Source:** https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7558660

> Not read: the SSRN page could not be fetched. From the title alone, the paper treats ATR as a volatility-state variable for forecasting extreme intraday moves in index futures, not as a directional entry signal. The details are unverified.

## Findings
- UNVERIFIED, inferred from the title only. The paper appears to say that multiscale ATR (several lookback windows) describes the current volatility regime and helps forecast the chance of extreme intraday moves or risk in equity index futures. It does not appear to be a directional alpha signal. — *No text was accessed. SSRN fetch failed and the PDF link was null. No numbers, sample or period are available.*

## The WHY
**Pattern:** Not established from the paper. The nearest playbook fit is the volatility-targeting rationale, plus volatility clustering as a structural fact. It is not one of the §4 WHY patterns.

Volatility clusters: high-volatility states tend to be followed by more large moves. This is a well-documented stylized fact, and the title is consistent with it. Short-window versus long-window ATR ratios could show whether volatility is expanding or compressing. Not confirmed from the paper.

- **Who is forced / predictable:** Possibly risk-managed and volatility-targeting funds, and dealers hedging gamma. They de-risk or re-hedge when volatility rises, which amplifies the clustering. This is our inference, not the paper's claim.
- **Why it persists:** Volatility clustering is a persistent feature of markets. Using it for sizing and risk filters does not depend on a crowded directional anomaly.
- **What would kill it:** A regime in which ATR carries no information beyond the current realized range. Another is a volatility forecast that is too slow for the intraday horizon. A third is costs and stops being set from the same ATR, which leaves no exploitable difference.

## Setting
- Markets: US equity index futures (presumed)
- Instruments: Equity index futures (per title)
- Period: Unknown  Frequency: Unknown (likely intraday bars)  Holding: Unknown

## Reported results
Not available. The paper was not read.
- Costs: Unknown

## Tradable edge (our framing)
Hypothesis only, to be verified against the full text. Use multiscale ATR (for example 5, 15 and 60 bars, or intraday ATR against the 15-session average) as a regime state variable and not as an entry trigger. First, scale position size down when the forecast chance of an extreme move is high (volatility targeting). Second, widen or tighten stops and targets by regime. Third, filter existing strategies such as ORB, VWAP pullback and overnight drift by ATR state, so they trade only when the regime suits them. Fourth, use the state as a guard rail, for example no new entries or a smaller size in the top-decile ATR state. The value is in risk control and in conditioning other strategies, not in standalone alpha.

## Angles to test
- Test ATR-state buckets (short ATR / long ATR ratio) as a filter on every existing intraday strategy, using ES and NQ 1-minute data.
- Compare ES and NQ: does the same ATR state predict tail moves in both?
- Report results pre/post 2022 (0DTE regime) and by time of day (the first hour versus the rest).
- Use the forecast tail probability to set vol-target size in live sizing.
- Combine with scheduled-event drifts, conditioning on the volatility state as the method notes suggest.
- Test long-only versus short-only, since volatility spikes are asymmetric (they come mostly with down moves).

## Decay risk: medium
Unknown, since the paper was not read. Volatility clustering is robust and has been known for decades, so it is unlikely to disappear. But a 2026 SSRN paper on ATR-based forecasting may be easy to overfit, and the incremental information over standard realized-volatility models (HAR) is questionable.

## Data fit
ES 1-minute data from 2013 to 2026 and NQ 1-minute data from 2021 to 2026 are enough to compute multiscale ATR and test extreme-move forecasts. The tick data is not needed. Without the paper we don't know the exact definitions of the extreme-risk target, the horizons or the models. Nothing in the inventory is missing for a basic replication of the idea. The exact replication spec is missing.

## Caveats
- The paper was NOT read. The SSRN page fetch failed, and the PDF URL was null. Every statement here is inferred from the title and metadata.
- Do not treat any finding as established. Re-run the reader step when the full text or abstract is available.
- The sample, instruments, horizon, model type, metrics and results are unknown.
- The author is a single, little-known SSRN author. Quality is unknown, and there is no sign of peer review.

## Cited papers worth reading
- Volatility-Managed Portfolios (2017)
- The Impact of Volatility Targeting (2018)
