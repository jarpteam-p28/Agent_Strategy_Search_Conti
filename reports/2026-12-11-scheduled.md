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

---
## Goal B — master list, futures list, combined strategies

### Master list: `handoff/ALL_STRATEGIES_BUNDLE_ADDENDUM_3_2026-12-11.md`
Continues the numbering from 38 → **53 numbered strategies in the master list** (bundle 1-24, addendum 1 25-31, addendum 2 32-37, addendum 3 38-53).
- **Tier 9 (single specs added since 2026-11-17):** 38 `orb_noise_confirm_nq`, 39 `orb_regime_filter_nq`, 40 `session_orb_asia_london_nq`, 41 `opex_regime_switch_es`, 42 `atr_state_tail_overlay_es`, 43 `value_area_breakout_es`.
- `vault_break` and `noise_area_momentum_es` (Dual Noise Zone) are already tested and are listed as reference only (parents of several combos).
- Parked/not testable on our data (not numbered): letf_flow_to_depth_last_hour_es, letf_rebalance_day_reversal_nq, megacap_earnings_overnight_split_nq, attention_spike_fade_es, letf_decay_harvest_pair, gamma_flip_cross, single-stock specs.

### Futures list: `handoff/FUTURES_STRATEGY_LIST_2026-12-11.md`
60 futures strategies grouped ES only (4), NQ only (5), ES+NQ (51), with links, timeframe, source, data status, bundle and test status; plus an "other futures" table (GC, CL, ZN/ZB, YM, RTY, DAX/FTSE) listing which strategies/papers would transfer and what data each needs. No results are claimed for any market without data. 11 single-stock/ETF-pair specs listed as excluded.

### Combined strategies (Tier "COMBINED STRATEGIES", 44-53)
All `source.kind: agent_idea`, status `idea`, ≤3 dials, ablation against each parent on the same days, random-direction baseline, Deflated Sharpe counting all 10 combos' grid cells.

| # | id | keys |
|---|---|---|
| 44 | `noise_band_nq_highvol_no_fomc_combo` | noise-band momentum (Chuk 2026) × AvgRange top tercile (Gao; Marx) × skip FOMC days (FOMC reversal) |
| 45 | `orb15_noise_confirm_wide_range_combo` | ORB-15 × noise-band confirm (Zarattini/Chuk) × wide-range regime (Marx) |
| 46 | `last_half_hour_momentum_high_vol_combo` | rest-of-day sign (Gao; Baltussen) × noise band at 15:30 × high-vol days |
| 47 | `close_reversal_high_vol_europe_exit_combo` | fade down last-30 (Jones-Pyun-Wang) × high vol × exit at 03:29 ET Europe open (Bondarenko-Muravyev; Night Moves) |
| 48 | `fomc_drift_then_reversal_combo` | pre-FOMC drift leg × 13:50 reversal leg × uncertainty regime |
| 49 | `month_end_overnight_window_combo` | month-end flow window (Etula) × European-open hours only × MTD skip |
| 50 | `london_orb_after_close_selloff_combo` | London ORB × after US close sell-off (Night Moves) × OR-width filter |
| 51 | `noise_band_macro_release_day_combo` | noise-band momentum × 08:30 macro days (Andersen et al.) × gap-exhaustion skip |
| 52 | `overnight_drop_open_reversal_high_vol_combo` | big overnight drop reversal (Yu-Rentzler-Wolf) × high vol (Jones et al.) × news-day skip |
| 53 | `first_bar_overnight_bias_high_vol_combo` | first 5-min bar (Tsai et al.) × overnight-range bias (Conti) × wide-range days |

Gold/other-futures combos are text-only in the futures list, marked "needs data".
