# Bad News Travels Slowly: Size, Analyst Coverage, and the Profitability of Momentum Strategies

**Authors:** Harrison Hong, Terence Lim, Jeremy C. Stein  
**Year:** 2000  **Type:** academic  **Read:** full_pdf  
**Source:** https://www.nber.org/papers/w6553

> Stock momentum is much stronger in small/mid-cap stocks with few analysts, and almost all of that extra profit comes from past losers that keep falling because bad news spreads slowly.

## Findings
- Momentum (buy top-30% six-month winners, short bottom-30% losers, hold six months) is hump-shaped in firm size. It is negative in the tiniest decile, peaks in size decile 3 (about $45M market cap), then falls to roughly zero in the largest stocks. — *US NYSE/AMEX/NASDAQ stocks, 1980-1996, equal-weighted. Full-sample P3-P1 is 0.53%/month (t=2.61). Decile 3 is 1.43%/month (t=6.66). Decile 10 is 0.02%/month (t=0.08). Decile 1 is -0.37%/month.*
- Holding size fixed, momentum is stronger in stocks with low residual analyst coverage (coverage left over after regressing log(1+analysts) on log size and a NASDAQ dummy). — *Stocks above the 20th NYSE/AMEX size percentile. P3-P1 is 1.13%/month in low-coverage stocks vs 0.72% in high-coverage, a gap of 0.42%/month (t=3.50), about 60% higher. Beta-adjusted gap is 0.49% (t=4.04).*
- The coverage effect sits almost entirely in the loser leg. Low-coverage losers underperform high-coverage losers by 0.70%/month (t=5.16). The 'LAST' trade is long high-coverage losers and short low-coverage losers. It is size-neutral and momentum-neutral. — *Raw 0.70%/month (t=5.16). Beta-adjusted 0.50% (t=3.64). Beta- and industry-adjusted 0.60% (t=5.03). With turnover-adjusted coverage (1984-96) 0.56% (t=3.58). Positive and significant in all three sub-periods. The winner leg shows no robust effect: P3 differences vanish after beta adjustment.*
- About three-quarters of momentum profit comes from the losers (P2-P1) rather than the winners, in every size class that has positive momentum. — *Size decile 3: P3-P1 is 1.43%, of which P2-P1 is 1.05%. P2-P1/P3-P1 is 0.73-1.09 across deciles 2-9.*
- The coverage effect shrinks as size rises, and disappears in the largest quintile. — *SUB1-SUB3 momentum gap by size quintile: 0.36% (t=2.13), 0.33% (t=1.95), 0.18% (t=1.18), 0.02% (t=0.14).*
- The drift is slow. In event time, high-coverage momentum flattens after about 10 months, while low-coverage momentum runs out to about 24 months. LAST cumulates about 9.3% by month 24. — *Figure 2: 24-month cumulative P3-P1 is 19.6% for low coverage vs 8.9% for high coverage (difference 10.7%). LAST cumulative about 9.3%.*
- Regression check: higher analyst coverage lowers a stock's six-month return serial correlation, and the effect weakens with size. — *Fama-MacBeth coefficient -0.0125 (t=-3.8). 13 of 14 yearly coefficients negative, 1979-1992. The interaction with size is positive.*
- Overall momentum faded in the last sub-period (1991-96: 0.33%/month, not significant), but the low-vs-high-coverage gap persisted. — *P3-P1 was 1.14% (1980-84), 1.38% (1985-90) and 0.33% (1991-96). SUB1-SUB3 gap was 0.65%, 0.31% and 0.33%.*

## The WHY
**Pattern:** Slow information diffusion (with a short-sale / liquidity constraint flavour)

Firm-specific information spreads gradually among investors, and investors do not fully back it out of prices (Hong-Stein model). With few analysts, news reaches investors more slowly, so prices underreact and drift in the direction of the past move. The effect is strongest for bad news. Managers push good news out themselves but have no incentive to publicise bad news, so outside analysts matter most when news is negative. Short-sale frictions in small, uncovered names also slow the downward adjustment.

- **Who is forced / predictable:** Managers who sit on bad news and delay disclosure. Investors in uncovered small/mid caps who have no analyst feed. Institutions that cannot short or build positions quickly in illiquid names. Arbitrageurs who are risk-averse and diversify, so they do not fully close the gap.
- **Why it persists:** Analyst coverage is a slow-moving, quasi-permanent firm attribute (the paper uses coverage lagged 6 months). Costs of information acquisition are fixed, so low-attention stocks stay low-attention. Shorting small illiquid losers is costly and capacity-limited, so arbitrage stays incomplete. Management's reluctance to disclose bad news is a structural incentive.
- **What would kill it:** Cheap, fast, universal information (alternative data, NLP/news feeds, retail platforms) that removes coverage gaps. Easier and cheaper shorting of small caps. Heavy quant/arbitrage capital in small-cap momentum. Mandatory faster disclosure, or companies pre-announcing bad news. Note the paper's alternative explanation: coverage may proxy for transaction costs or shorting constraints, which they could not fully rule out. In that case the loser-leg edge partly reflects limits to arbitrage and costs, and may not be harvestable net of costs.
- **Paper's view vs ours:** The authors attribute the effect to the Hong-Stein gradual-diffusion model and call it a test of that model. They admit coverage may proxy for transaction costs or short-sale constraints that size and turnover do not capture. The winner-leg result is fragile (it disappears with beta adjustment). Our defensible WHY is a combination of slow diffusion and limits to arbitrage. The size hump (negative in the tiniest stocks) shows that supply-shock reversals and market-making capacity also matter. The paper ignores trading costs, which are very large exactly where the edge is biggest (microcap/small-cap losers).

## Setting
- Markets: US equities
- Instruments: US common stocks (NYSE, AMEX, NASDAQ), excluding ADRs, REITs and closed-end funds
- Period: 1980-1996 (coverage data from 1979; Table II is a 12/1988 cross-section; Table IX regressions use 1979-1992)  Frequency: Monthly (CRSP monthly stock returns; I/B/E/S monthly analyst counts)  Holding: 6-month ranking, 6-month holding (event-time tracking out to 36 months)

## Reported results
Low-residual-coverage stocks earn about 60% more momentum profit than high-coverage ones; the loser-leg LAST trade earns about 0.5-0.7%/month with t-stats of 3.6-5.2.
- P3-P1 all stocks 0.53%/mo (t=2.61); size decile 3 peak 1.43%/mo (t=6.66)
- Stocks above the 20th size percentile: low coverage 1.13%/mo vs high coverage 0.72%/mo; gap 0.42%/mo (t=3.50)
- LAST (long high-coverage losers, short low-coverage losers): 0.70%/mo raw (t=5.16); 0.50% beta-adjusted (t=3.64); 0.60% beta- and industry-adjusted (t=5.03); 0.56% turnover-controlled (t=3.58)
- Event time: 24-month cumulative momentum 19.6% (low coverage) vs 8.9% (high coverage)
- 1991-96 momentum fell to 0.33%/mo and was not significant
- Costs: No. Gross, equal-weighted paper returns; no transaction costs, shorting costs or capacity limits.

## Tradable edge (our framing)
Past-six-month losers in small and mid-cap stocks with unusually few analysts for their size keep underperforming for 6-24 months, because bad firm-specific news diffuses slowly and is hard to arbitrage. A simple framing is a loser-side relative-value or short-tilt trade. Short, or underweight, small/mid-cap past losers with thin analyst coverage (about the $50M-$700M 1990s range, scaled to today). Hedge against, or pair with, past losers that have high coverage. This isolates the diffusion effect from momentum and beta. Keep it low-turnover, with monthly or six-month rebalancing. Use equal-dollar or volatility-scaled sizing per name. Do not trade the smallest, most illiquid bucket, because momentum there is negative and costs are high. Treat the paper's 0.5-0.7%/month as a ceiling and plan on about half of it after decay (about -58% post-publication per McLean-Pontiff) and costs.

## Angles to test
- Different universe: ex-US small/mid caps (Europe, Asia, emerging markets) where analyst coverage and shorting are thinner. Reproduce the coverage-residual sort there.
- Loser side only: the paper shows the extra profit is in past losers (LAST). Test a long-short with the long leg as the market or a high-coverage loser basket, or an underweight-only overlay.
- Combine with PEAD (same slow-diffusion WHY): low-coverage, negative-earnings-surprise, past-loser stocks should drift most. Add analyst-revision or consensus-surprise filters.
- Different horizon: test whether the 10-24 month drift in low-coverage losers can be captured with a 12-month hold, and compare 3/6/12-month ranking windows.
- Modern proxies for 'slow information': institutional ownership, news/search volume, number of 8-K/news articles, short interest or borrow cost. Check whether they replace analyst count.
- Index-futures angle (our ES/NQ data): the stock-level result does not map directly. A weak analogue is that low-attention instruments or sessions show more drift. Mostly this is a stock-universe strategy, not a futures one.
- Sub-period/regime tests: pre vs post 2000 and post 2010. The paper's 1991-96 weakness suggests momentum crashes and regime dependence, so report momentum-crash months separately.

## Decay risk: high
Published in 1999/2000 and widely known. Momentum itself weakened by 1991-96 in the paper's own sub-sample, and analyst coverage data are now standard quant factors. Information frictions are lower in the modern era and small-cap shorting is crowded. The edge is also concentrated in costly, hard-to-short small caps. The coverage-driven structure likely survives only in weaker form, mostly in less-covered markets.

## Data fit
Not testable with our data. We have only ES/NQ futures (1-min/tick). We lack single-stock prices, market caps, analyst-count data (I/B/E/S), and any other futures. A test needs a CRSP-like US equity panel plus analyst coverage (I/B/E/S or a modern equivalent). This paper is useful for the WHY (slow diffusion of bad news in low-attention names), not for direct futures tests.

## Caveats
- Sample is 1980-1996 only, and coverage data before 1980 were judged unreliable. The strategy is equal-weighted and uses monthly returns.
- No transaction costs, short-borrow fees, or capacity analysis, although the edge sits in small, illiquid, hard-to-short stocks.
- Overlapping six-month holding periods; the paper gives no Sharpe ratio, drawdowns, or crash analysis.
- Coverage may proxy for transaction costs or short-sale constraints, which the paper cannot fully rule out. Turnover and options-listing controls only partly address this.
- The linear size-based residual gives imperfect size matching in the full-sample sort (Table IV: mean size $962M vs $455M). Only the Table V by-size-bucket sort matches size well.
- Winner-leg coverage effect is fragile and vanishes after beta adjustment.
- Momentum was insignificant in 1991-96; the cross-sectional coverage gap was positive but only t about 1.6 in the last two sub-periods.
- Coverage = zero for unmatched CUSIPs, so measurement error is possible.

## Cited papers worth reading
- A unified theory of underreaction, momentum trading and overreaction in asset markets (1999)
- Returns to buying winners and selling losers: Implications for stock market efficiency (1993)
- Momentum strategies (1996)
- Investment analysis and the adjustment of stock prices to common information (1993)
- International momentum strategies (1998)
