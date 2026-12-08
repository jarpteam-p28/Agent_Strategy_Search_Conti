# Driven to Distraction: Extraneous Events and Underreaction to Earnings News

**Authors:** David Hirshleifer, Sonya Seongyeon Lim, Siew Hong Teoh  
**Year:** 2009  **Type:** academic  **Read:** full_pdf  
**Source:** https://papers.ssrn.com/sol3/papers.cfm?abstract_id=980958

> When many other firms report earnings on the same day, the stock's immediate reaction to its own earnings surprise is weaker and the 60-day post-earnings drift is stronger, so PEAD is concentrated on crowded announcement days.

## Findings
- Immediate reaction to an earnings surprise is weaker on high-news days (top decile of same-day announcement count) than on low-news days. — *US stocks, 1995-2004, about 117k announcements. 2-day CAR spread between best and worst surprise deciles is 7.07% on low-news days vs 5.67% on high-news days (difference -1.40%, p=0.033). Regression FE×NRANK = -0.021 (1%), about 20% less sensitive.*
- Post-announcement drift is stronger on high-news days. — *60-day CAR[2,61] spread between top and bottom surprise deciles is 7.41% (p<0.001) on high-news days vs 2.81% (p=0.055) on low-news days; difference 4.60% (p=0.034). Regression FE×NRANK = +0.049 (1%), and stays positive with controls. The pattern is not monotonic across the deciles.*
- Abnormal announcement-day volume is lower when there are more competing announcements. — *NRANK coefficient on VOL[0] and VOL[0,1] is about -0.022 to -0.029 and significant at 1% in all specifications.*
- The monthly long-short PEAD portfolio earns most on high-news days and little on low-news days. — *Monthly 5×5 sorts, equal-weighted, Mar 1995-Dec 2004. Good-minus-bad FF3 alpha is 1.64%/month (1%) for the high-news quintile vs 0.77% (insignificant) for the low-news quintile. The high-minus-low difference is 0.86% (10%). The difference comes from the long side: FE=5 high-minus-low alpha is +0.48% (10%) vs -0.38% (insignificant) for FE=1. Gross of transaction costs.*
- Distraction works mainly through positive surprises. — *Positive-surprise subsample: FE×NRANK is -0.039 on CAR[0,1] and +0.120 (5%) on CAR[2,61]. Negative subsample: no effect on the immediate reaction, and the drift effect looks driven by the total reaction rather than underreaction.*
- Unrelated-industry announcements distract more than same-industry ones. — *Fama-French 10 industries. FE×NunrelRank is -0.018 on CAR[0,1] (5%) and +0.061 on CAR[2,61] (5%). The related-news terms are insignificant when both are included.*
- The distraction effect is somewhat stronger in small, low-analyst-coverage, low-institutional-ownership firms (weak, 10% level). The results survive checks for announcement-date errors, pre-announcement leakage, and a total-response test (CAR[0,61] is not different across NRANK). — *Table 4 triple interactions; Table 5.*

## The WHY
**Pattern:** Slow information diffusion (limited attention) combined with liquidity constraints on arbitrage capital

Investors have limited attention. On days when dozens or hundreds of firms report at once, attention per firm falls. Part of the market neglects the earnings surprise, so the price underreacts on day 0-1 (smaller move, lower volume) and the rest of the adjustment arrives over the next weeks. The key evidence is the opposite sign on the immediate and post-event sensitivity, while total sensitivity is unchanged. That points to delayed processing and away from 'the news is less informative'.

- **Who is forced / predictable:** Retail and generalist investors, and analysts and internal review committees, cannot process hundreds of simultaneous releases and triage by salience. Attention-driven buying (Barber-Odean) is concentrated on positive news, which is why the effect is asymmetric. Arbitrageurs have finite risk and capital and cannot fully correct hundreds of mispriced names in the same few days.
- **Why it persists:** Cognitive limits apply to every investor, so wealth transfer cannot fully eliminate the effect. Announcement-day congestion is structural: earnings cluster by day of week and by month, with peaks mid-quarter in Tuesday to Thursday. Small, thinly covered stocks have weak arbitrage and stay slow.
- **What would kill it:** Cheap automated text and earnings-surprise scanners (algorithmic news trading, machine-readable consensus feeds) that react to every release within seconds regardless of the number of competitors. Also: capacity growth in PEAD arbitrage funds, or the congestion effect being just a size or timing artifact. The paper itself shows non-monotonic deciles and only 10% significance on the high-vs-low portfolio difference.
- **Paper's view vs ours:** The authors' investor-distraction story (psychology of cue competition) is well argued and the opposite-sign test is clever. But the alternative of limited arbitrage capital on busy days is dismissed only on the weak ground that the effect is stronger in small stocks. In our framing both are the same practical WHY: a crowded day means slow, incomplete price discovery. The paper cannot separate attention from capital constraints, and the high-vs-low spread is only marginally significant.

## Setting
- Markets: US equities (CRSP-Compustat-IBES universe)
- Instruments: Individual stocks
- Period: Jan 1995 - Dec 2004  Frequency: Daily returns, quarterly earnings events, monthly portfolio rebalancing  Holding: Up to 60 trading days post-announcement (monthly portfolios holding last 3 months of announcers)

## Reported results
Good-minus-bad earnings-surprise hedge portfolio earns FF3 alpha of 1.64%/month (significant) on high-news days vs 0.77%/month (insignificant) on low-news days, gross of costs, 1995-2004.
- 60-day drift spread (top vs bottom surprise decile): 7.41% on high-news days vs 2.81% on low-news days
- 2-day announcement spread: 5.67% high-news vs 7.07% low-news
- High-minus-low-news portfolio alpha 0.86%/month (10% significance); 0.48% for the positive-surprise leg
- Regression interaction FE×NRANK: -0.021 on CAR[0,1], +0.049 on CAR[2,61]
- Mean 120.8 announcements/day, P10 20, P90 290; Friday avg 68.8 vs Thursday 152.2
- Costs: No. Gross, equal-weighted, no transaction costs or short-selling costs.

## Tradable edge (our framing)
Treat PEAD as conditional on how crowded the announcement day was. Take only the positive earnings surprises (long side, where the effect is strongest and the short side is weak or contaminated by pre-announcement) reported on days with many other earnings releases, particularly small and mid caps with thin coverage. Hold for about 40-60 trading days. Skip or down-weight surprises reported on quiet days, where drift was statistically weak. The crowding count is a cheap, observable and objective filter that tells you how much the market under-reacted on day 0-1. Expect a materially smaller edge than the paper's gross numbers: the sample ends in 2004 and the paper was circulated from 2006.

## Angles to test
- Long-only version: positive-surprise stocks on high-news days (short side shows no significant distraction effect).
- Universe: small/mid caps and Europe or Asia, where coverage is thinner. Count same-day announcements per exchange.
- Alternative crowding measures: same-day count of S&P 500 reporters, or reporters in the same hour (pre-market vs after-close); peak earnings-season weeks (late Apr, Jul, Oct, Jan) vs quiet weeks.
- Combine with other PEAD ingredients (price reaction, 60-day horizon, analyst-consensus surprise) and with a Friday/low-attention filter (DellaVigna-Pollet). Test whether the effects stack.
- Index-futures angle: no direct translation to ES/NQ since there is no stock-level data. Possible indirect use: heavy-earnings days for index heavyweights (mega-cap clustering) and next-day continuation in ES/NQ. This is speculative and not supported by the paper.
- Test pre/post decimalization, Reg FD and algo news-reading to see decay. Split in-sample/out-of-sample by period.
- Test whether the effect survives with realistic costs and shorting constraints, and by size tercile.

## Decay risk: high
PEAD itself is well known (Bernard-Thomas 1989) and the strongest-drift universe has become more efficient in the post-2004 period. Machine-readable news and surprise-based quant strategies react quickly. The incremental crowding filter is niche and was not widely exploited early, but the paper has been public since 2006-2009 and the original significance was marginal.

## Data fit
Not testable with the current inventory. It needs single-stock prices, earnings announcement dates (for same-day counts across all firms), actual EPS and analyst consensus (IBES) for the surprise, plus size/B-M matched returns. All of that is listed as unavailable. The inventory is ES/NQ futures only, so only an indirect, speculative index-level test is possible. Missing: CRSP/Compustat/IBES-type data. Counting announcements per day could be done with a free earnings calendar, but the surprise calculation still needs consensus data.

## Caveats
- Sample is 1995-2004 only and the paper is from 2006-2007; PEAD and attention anomalies have been widely published since.
- The high-vs-low portfolio difference is only significant at 10% (alpha 0.86%, t about 1.8). The univariate low-news drift is weakly significant at 10%, and decile results are non-monotonic (e.g. NRANK 6 spread is 3.21%).
- Portfolio returns are gross, equal-weighted, with no transaction costs or short-sale constraints. The paper says 'in the absence of transaction costs'.
- The effect may partly reflect size/B-M mix, since high-news days have larger firms; regression controls handle this but only partly.
- Announcement count is noisy (Compustat dates, only 159 and 59 matched against news-wire dates). Announcement-date error rate was higher on high-news days, though not significantly.
- Distraction attribution is not separable from limited arbitrage capital or other explanations.
- Does not give entry timing detail; the monthly portfolio holds up to 3 months after announcement, so drift capture is smeared.

## Cited papers worth reading
- Investor inattention, firm reaction, and Friday earnings announcements (2009)
- Post-earnings-announcement drift: Delayed price response or risk premium? (1989)
- All that glitters: The effect of attention and news on the buying behavior of individual and institutional investors (2008)
- Bad news travels slowly: Size, analyst coverage and the profitability of momentum strategies (2000)
- Limited investor attention and stock market misreactions to accounting information (2003)
