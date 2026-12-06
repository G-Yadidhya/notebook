# Content Opportunity Scoring for Editorial Review
## My capstone research report

**Project lane:** Refresh / Content Opportunity Scoring  
**Research dataset:** `FlyRank/internship-warehouse`  
**Repository:** https://github.com/G-Yadidhya/notebook

## Abstract

In this project, I investigate whether monthly search-performance signals can help an editor prioritize content items for review. I use the gated FlyRank internship warehouse and aggregate daily Google Search Console performance into a monthly content-by-client panel with DuckDB. I compare a month-over-month impression-momentum baseline with a Random Forest classifier trained on earlier months. I evaluate both approaches on a forward-in-time holdout using March 2026 features and April 2026 outcomes, with Precision@100, average precision, ROC AUC, and lift over the test-set decline rate. My goal is to support editorial decision-making with a ranked review queue, not to claim that refreshing a page will cause its traffic to increase.

> **Results status:** I have not inserted numerical results in this report because they must come from a successful run against the gated warehouse. The notebook generates the measured results and updates the research paper after execution.

## 1. Problem statement and decision framing

Editors have limited time, so I frame this as a prioritization problem: which content items should be investigated first when their search visibility may weaken? My unit of analysis is one client × content item × feature month. The decision point is the end of March 2026. I use the score to prioritize human review, not to trigger automatic content changes.

A false positive may waste editorial review time. A false negative may cause an editor to miss an item worth investigating. Before acting on a recommendation, an editor should inspect freshness, search intent, page health, seasonality, tracking coverage, and competing URLs.

## 2. Data and data contract

I use the gated `FlyRank/internship-warehouse` release, specifically `fact_content_daily_performance`. I aggregate daily records into monthly observations with DuckDB before bringing the reduced panel into pandas.

I retain records where `gsc_data_available IS TRUE` and require at least 15 observed days in each required month. I require prior, feature, and outcome month observations; I do not treat a missing month as zero impressions. The analysis uses monthly partitions from February 2025 through April 2026 to construct prior-month features, feature-month signals, and the next-month outcome.

The target is 1 when next-month impressions are less than 80% of current-month impressions. I require at least 100 impressions in both the prior and current month. This is a measurable decline proxy, not a direct measure of content quality or proof that a page needs refreshing.

I use client and content identifiers only for grouping and joining. I exclude them from model features and the public paper. I also exclude URLs, domains, private query strings, `trend_direction`, `trend_pct`, and the fixed 90-day query table. The trend fields may encode information too close to the outcome, while the 90-day query window may overlap the label period.

## 3. Features and methods

My feature set contains log current-month impressions, log current-month clicks, current-month CTR, current-month average position, observed days, month-over-month impression change, previous-month CTR, and change in average position.

I compare two approaches. My baseline ranks items by the most negative month-over-month impression change. My machine-learning model is a Random Forest with 250 trees, maximum depth 10, minimum leaf size 25, balanced subsampling, and random seed 42. I calculate missing-value medians on training data only and apply those same medians to the test set.

## 4. Validation and evaluation

I use a temporal split rather than a random split. Earlier feature months form the training set. March 2026 is the held-out feature month, and April 2026 supplies the outcome labels. Both approaches are evaluated on the same March cohort.

I report Precision@100 (or the available test-set size if it is smaller), average precision, ROC AUC, the test-set decline base rate, and lift over that base rate. I interpret Precision@K in relation to the base rate rather than in isolation. A model is useful for this workflow only if it improves the quality of the editor's shortlist.

**Measured results:** generated automatically by the executed notebook and recorded in `work/outputs/capstone_metrics.json`. I will insert and discuss those values only after the warehouse run succeeds.

## 5. Error analysis and recommendations

I inspect the highest-ranked items and compare the model's scores with the momentum baseline. A high score is not an explanation. Search impressions can change because of seasonality, demand, search-result layout, measurement coverage, technical changes, or competition.

My recommendation is to use the ranking as a review queue. For each shortlisted item, an editor should verify data coverage, inspect search intent and page health, check for competing or replacement URLs, and then decide whether to refresh, review metadata, consolidate, or monitor. I do not automate destructive actions from this score.

## 6. Limitations

The target is a proxy for an impression decline, not an editorial-quality label. The warehouse panel may be unbalanced across clients, and coverage filters do not remove every source of bias. The evaluation uses one forward-looking month pair, so performance may vary across other months, seasons, and client contexts. Feature importance describes how the fitted model used the available signals; it is not a causal explanation. This project does not show that refreshing content causes traffic to increase.

## 7. Reproducibility and data acknowledgement

I run `work/notebooks/capstone.ipynb` in Google Colab with my Hugging Face Read token stored as the `HF_TOKEN` secret. DuckDB performs the partitioned aggregation; pandas receives the reduced monthly panel. The notebook writes the metrics receipt to `work/outputs/capstone_metrics.json`, figures to `docs/assets/`, and the final static paper to `docs/index.html`.

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).
