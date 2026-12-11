# Boundaries of Time Series Momentum

**Authors:** Matti Suominen, Erik Hjalmarsson  
**Year:** None  **Type:** academic  **Read:** abstract_only  
**Source:** https://quantpedia.com/boundaries-of-time-series-momentum/

> Equity time-series momentum works in mid-valuation regimes but breaks down near historical valuation extremes (CAPE, dividend yield, yield-curve slope at 10-20-year extremes).

## Findings
- Equity TSMOM performs well in mid-valuation regimes and breaks down near historical valuation extremes. — *abstract via Quantpedia*
- Conditioning on valuation 'boundaries' raises R² by up to 110% for equity-return regressions and up to 550% for TSMOM regressions. — *abstract via Quantpedia*
- Horizon 12 months; extremes measured over 10- or 20-year windows using CAPE, dividend yield and bond yield-curve slope. — *Quantpedia*

## The WHY
**Pattern:** Regime / limits to arbitrage at valuation extremes

Near valuation extremes, trends are more likely to reverse (bubbles burst, cheap markets mean-revert), so past 12-month returns stop predicting the next.

- **What would kill it:** TSMOM working equally across valuation regimes out of sample.

## Setting
- Markets: equity indices
- Instruments: equity index returns
- Period: not found  Frequency: monthly  Holding: 12 months

## Reported results
R² gains up to 110% (equity) and 550% (TSMOM) when conditioning on valuation extremes.

## Tradable edge (our framing)
Daily/monthly horizon only; needs CAPE or dividend-yield history (not in inventory). For ES the only use is as a slow regime label on trend_risk_timing_overlay_es, and with only 2014-2023 development data there are very few regime changes — low power.

## Angles to test
- Label 2014-2023 months by CAPE percentile and see if the trend overlay differs (low power)

## Decay risk: medium
Few independent valuation regimes; parameters easy to overfit.

## Data fit
Needs CAPE/dividend yield (not in inventory); ES daily available.

## Caveats
- Read by Claude in a scheduled session (2026-12-11)
- Read from Quantpedia summary with the abstract; full SSRN paper not read
- No thresholds for the boundaries were found
