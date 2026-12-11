# Scheduled run 2026-12-11 (Claude, no API credits used)

Queue in `papers/index.json`: 27 queued → 0 queued. 9 out of scope, 10 read (none from a full PDF), 8 could not be read (fetch blocked) and are left as `failed` so the pipeline retries them once the PDFs are in `papers/inbox/`.

**Important about read quality:** in this unattended session the fetch tool could not open SSRN, ScienceDirect, Taylor & Francis, nd.edu or the Fed PDF host (permission prompts nobody could answer). Every summary below is from an abstract, a secondary write-up or a partial PDF, and says so in its caveats. No numbers were filled from memory.

## Papers read

| Paper | Read mode | Source actually read | Outcome |
|---|---|---|---|
| [End-of-Day Reversal](../papers/summaries/end_of_day_reversal.md) | secondary | OptionMetrics research page | note on `noise_area_last_half_hour_es` |
| [Does 0DTE Options Trading Increase Volatility?](../papers/summaries/does_0dte_options_trading_increase_volatility.md) | secondary | Quantpedia summary (title/authors there differ from our index entry — check) | notes on `expiration_pin_es`, `opex_regime_switch_es` |
| [Improvements to Intraday Momentum Strategies…](../papers/summaries/improvements_to_intraday_momentum_strategies_using_parameter.md) | abstract_only | author's abstract on a forum post | exit variant added to `noise_area_momentum_es` |
| [Momentum Crashes](../papers/summaries/momentum_crashes.md) | secondary | Chicago Booth Review | note on `trend_risk_timing_overlay_es` |
| [Boundaries of Time Series Momentum](../papers/summaries/boundaries_of_time_series_momentum.md) | secondary | Quantpedia (abstract verbatim) | note on `trend_risk_timing_overlay_es` |
| [The pre-FOMC announcement drift: short-lived or long-lasting?](../papers/summaries/the_pre_fomc_announcement_drift_short_lived_or_long_lasting.md) | abstract_only | IDEAS/RePEc | note on `pre_fomc_drift_uncertainty_es` |
| [Intraday Momentum… Crude Oil Market](../papers/summaries/intraday_momentum_and_return_predictability_evidence_from_th.md) | abstract_only | EconPapers | note on `noise_area_last_half_hour_es`; CL transfer in futures list |
| [Volume-driven time-of-day effects in intraday volatility models](../papers/summaries/volume_driven_time_of_day_effects_in_intraday_volatility_mod.md) | web_fetch (≈58% of PDF) | Örebro WP PDF | note on `session_orb_asia_london_nq` (sizing) |
| [Real-time price discovery in global stock, bond and FX markets](../papers/summaries/real_time_price_discovery_in_global_stock_bond_and_foreign_e.md) | web_fetch (≈32% of IFDP 871) | Fed IFDP page | note on `macro_announcement_day_long_es` |
| [The Effect of the Federal Reserve on the Stock Market](../papers/summaries/the_effect_of_the_federal_reserve_on_the_stock_market_magnit.md) | abstract_only | Fed FEDS landing page | note on `fomc_cycle_even_weeks_es` |

## New single-paper strategies
None. No paper read today gave a new rule testable on 1-minute ES/NQ data that is not already a spec; the useful parts went in as notes/variants on existing specs (listed above) rather than near-duplicates.

## Out of scope (single-stock, not testable on ES/NQ)
a_closer_look_at_the_short_term_return_reversal · do_brokerage_analysts_recommendations_have_investment_value · information_uncertainty_and_the_post_earnings_announcement_d · momentum_has_its_moments · retail_investors_contrarian_behavior_around_news_attention_a · returns_to_buying_winners_and_selling_losers_implications_fo · reversals_and_the_returns_to_liquidity_provision (Nagel — note: its "reversal pays more when VIX is high" lesson is still used as a key in the combos below, from earlier repo notes) · supply_and_demand_shifts_in_the_shorting_market · which_shorts_are_informed

## Please download into `papers/inbox/` (title only — not read)
1. The Invisible Segment of the Night Market: Predicting the Opening Gap Based on Post-Settlement Distortions — SSRN 6743758 (**highest priority: ES overnight/opening gap**)
2. Intraday spillovers across global sessions and machine-learning forecasts of U.S. equity index futures ranges — ScienceDirect S3050700626001027 (**high: Asia/London → US range**)
3. Pre-FOMC Uncertainty Accumulation: Evidence from 0DTE Options — SSRN 7412318
4. Infrequent rebalancing, risk deferral, and equity returns at the turn of the month — ScienceDirect S1042443126000259
5. Time-Series Momentum in the ETF Era — SSRN 7670198
6. Volatility Targeting, Variance Drain, and the Financialization Effect — SSRN 7585278
7. Duration-Driven Returns and Institutional Constraints — SSRN 7745098
8. Heterogeneity in Overnight-versus-Intraday Stock-Return Behavior… — SSRN 7443340

Also worth the full PDF (only partly read): End-of-Day Reversal (SSRN 5039009), Does 0DTE Options Trading Increase Volatility? (SSRN 4426358), Improvements to Intraday Momentum (SSRN 5095349).
