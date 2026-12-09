# Capstone Report — Refresh / Content Opportunity Scoring

- **Author:** G.Yadidhya
- **Lane:** Refresh / Content Opportunity Scoring
- **Repo:** https://github.com/G-Yadidhya/notebook
- **Decision date:** End of March 2026

## 0. Abstract

In this project, I investigate whether search-performance signals available at the end of March 2026 can help an editor rank content items for review when April impressions decline. I use the gated FlyRank internship warehouse and aggregate daily search performance into a monthly content-by-client panel using DuckDB. I compare a momentum-rule baseline with a Random Forest model using a time-aware split. On my held-out March-to-April 2026 cohort, my model Precision@100 is 0.610, compared with 0.700 for my baseline and a base rate of 0.547. I use the resulting ranking to support human review; it is not evidence that refreshing a page causes traffic to rise.

## 1. Problem framing

The unit is one client × content item × feature month. At the end of March, an editor uses the ranking to decide what to review first. False positives consume editorial time; false negatives can leave review opportunities undiscovered. The output is not an automatic refresh instruction.

## 2. Data safety

Release: FlyRank/internship-warehouse build v20260703. Table: `fact_content_daily_performance`, February 2025–April 2026 partitions. Only `gsc_data_available IS TRUE` rows and months with at least 15 observed days are retained. Client/content IDs are join/group keys only. `trend_direction`, `trend_pct`, URLs, domains, raw queries, and the fixed 90-day query table are excluded from features because of leakage or public-safety concerns.

## 3. Baseline

Rank by the most negative current-versus-prior month impression change. On the same held-out cohort, Precision@100=0.700, average precision=0.546, ROC AUC=0.497.

## 4. Model / analysis

Random forest: 250 trees, max depth 10, min leaf 25, balanced subsampling, seed 42. Features: log_current_impressions, log_current_clicks, current_ctr_pct, current_avg_position, current_observed_days, mom_impression_change_pct, prev_ctr_pct, position_change. Target: next-month impressions <80% of current-month impressions, conditional on at least 100 current and prior impressions and >=15 observed GSC days in all required months.

## 5. Evaluation

Temporal split: training feature months 2025-03–2026-02; test feature month 2026-03 and label month 2026-04. Train rows=241,873; test rows=63,561. Test base rate=0.547. Model Precision@100=0.610, average precision=0.572, ROC AUC=0.542. Lift over base rate at K=100: 1.116×.

## 6. Interpretation

See `docs/assets/feature_importance.png`. Importance is model reliance, not causal effect. Review errors and counterexamples in the notebook before making stronger claims.

## 7. Recommendation

Use the ranked queue to prioritize human review. Verify tracking coverage, seasonality, search intent, page health, and competing URLs before deciding whether to refresh, review metadata, consolidate, or monitor. Never automate destructive actions from this score alone.

## 8. Reproducibility

Run `work/notebooks/capstone.ipynb` in Colab with `HF_TOKEN` configured as a secret. DuckDB scans monthly partitions and aggregates in SQL; pandas receives the reduced panel. Seed=42. Metrics: `work/outputs/capstone_metrics.json`.

## 9. Acknowledgments & data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).
