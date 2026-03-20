# Philadelphia Yelp Engagement Analysis — COVID Impact Study

## Overview
End-to-end user engagement diagnostic analyzing how COVID-19 disrupted 
reviewer activity on Yelp's Philadelphia market. Built using SQL window 
functions, cohort segmentation, and Tableau dashboards on the Yelp Open 
Dataset (310,250 reviews, 129,293 users, 2018–2022).

## Key Finding
Churn — defined as complete absence of activity after March 2020 — was 
the dominant outcome across all user segments. Post-COVID platform growth 
came entirely from new user acquisition, not reactivation of lost users. 
Casual Users (review_count < 20) showed the highest absolute churn across 
every cohort year.

## Dashboard Preview
![Dashboard Overview](outputs/dashboard_overview.png)

## Tech Stack
- **Python** — data loading, JSON streaming (pandas)
- **SQL / DuckDB** — cohort construction, LAG window functions, 
  retention classification
- **Tableau Desktop** — WAU trend analysis, cohort retention heatmap, 
  COVID impact KPI table

## Project Structure
- `yelp_analysis.ipynb` — full data pipeline from raw JSON to analytical tables
- `outputs/` — CSV exports and dashboard screenshots
- `Philadelphia_Yelp_Engagement.twb` — Tableau workbook
- `report.md` — full written analysis with methodology and findings

## Data Source
[Yelp Open Dataset](https://www.yelp.com/dataset) — academic use only, 
raw data files not included per Yelp's terms of service.

## Analytical Approach
1. Filtered 7M+ reviews to Philadelphia metro (310,250 rows)
2. Classified users into engagement tiers by lifetime review count
3. Constructed join cohorts by yelping_since year
4. Used LAG() window functions to compute week-over-week activity changes
5. Built retention classification separating churned, dormant, 
   retained, and new post-COVID users