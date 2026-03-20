# Philadelphia Yelp Engagement Diagnostic: COVID-19 Impact Analysis
 
**Dataset:** Yelp Open Dataset — Philadelphia metro, 2018–2022  
**Tools:** Python, DuckDB, Tableau Desktop

---

## 1. Executive Summary

This analysis examines how COVID-19 disrupted user engagement on Yelp's 
Philadelphia market between 2018 and 2022. Using 310,250 reviews from 
129,293 unique users, I constructed weekly activity metrics equivalent to 
WAU, segmented users into engagement tiers, and classified pre-COVID users 
into four retention statuses based on their post-disruption behavior.

The central finding is that COVID-19 triggered permanent user loss rather 
than temporary dormancy. Churn was the dominant outcome across all 
engagement tiers and cohort years, and the platform's post-2020 reviewer 
base consists almost entirely of newly acquired users rather than 
reactivated ones. This pattern has direct implications for how platforms 
should think about engagement depth as a leading indicator of retention 
resilience.

---

## 2. Data and Methodology

### 2.1 Dataset
The Yelp Open Dataset provides timestamped review events with persistent 
user identifiers, making it suitable for longitudinal engagement analysis. 
I filtered the full 7M+ review corpus to Philadelphia businesses (2018–2022), 
producing a working dataset of 310,250 reviews across 129,293 users and 
approximately 14,500 businesses.

### 2.2 Engagement Tier Classification
Users were classified into three tiers based on lifetime review count — 
a proxy for platform engagement depth:

| Tier | Threshold | Rationale |
|------|-----------|-----------|
| Power User | review_count ≥ 100 | Top ~10% of reviewers |
| Regular User | review_count ≥ 20 | Active but not prolific |
| Casual User | review_count < 20 | Majority of platform users |

### 2.3 Cohort Construction
Cohorts were defined by the year each user joined Yelp (yelping_since). 
This allows the analysis to distinguish whether COVID's impact varied by 
user tenure — a critical question for any platform retention diagnostic.

### 2.4 Weekly Activity Metric
Weekly Active Users (WAU) was computed as the count of distinct users who 
submitted at least one review in a given calendar week, using 
STRFTIME('%W') week numbering. Partial weeks at year boundaries (week 00 
and week 53) were excluded to prevent calendar artifacts from distorting 
the trend.

### 2.5 Retention Classification
Pre-COVID users (active before March 1, 2020) were classified into four 
mutually exclusive retention statuses:

- **Retained** — active before, during, and after COVID
- **Churned** — active before COVID, never returned
- **Dormant Then Returned** — active before, silent during, returned post-2020
- **New Post-COVID** — only active after March 2020

The classification required explicit constraints on all three time windows 
to ensure mutual exclusivity — a user who was active pre-COVID and 
post-COVID but silent during COVID is correctly classified as 
Dormant Then Returned, not Retained.

---

## 3. Findings

### 3.1 WAU Trend — COVID Shock and Incomplete Recovery

Weekly active reviewer counts peaked around 2020-W08 across all three 
engagement tiers before collapsing sharply over the following four weeks. 
The drop was steepest for Casual Users in absolute terms, reflecting their 
dominance of the reviewer population.

By late 2020, Casual User WAU had recovered partially but remained 
significantly below pre-COVID levels. Power and Regular Users showed 
shallower absolute drops but similarly incomplete recoveries. None of the 
three tiers returned to their 2019 activity baselines within the 2022 
observation window.

Notably, the post-COVID period shows a divergence in recovery trajectory — 
Casual User counts grew modestly through 2021-2022 while Power and Regular 
User counts remained flat or continued declining. This suggests the partial 
WAU recovery was driven by new user acquisition rather than reactivation 
of lost users, a hypothesis confirmed by the retention analysis below.

### 3.2 Cohort Retention Heatmap — Churn as the Dominant Outcome

The retention heatmap reveals that Churned is the dominant classification 
across every combination of engagement tier and cohort year. Key 
observations:

**Casual Users** showed the highest absolute churn counts in every cohort 
year, peaking at 9,782 churned users in the 2019 cohort. The 2019 cohort 
being the highest-churn group is intuitive — these users had the least 
platform tenure when COVID hit, making them the most likely to disengage 
permanently.

**Power Users** showed much smaller absolute churn numbers (peak ~876 in 
the 2011 cohort) but comparable churn-to-retained ratios, suggesting that 
even highly engaged users were not immune to permanent disengagement. The 
Retained count for Power Users peaks at roughly 98 users in the 2013 
cohort — a small fraction of the total.

**Dormant Then Returned** users exist across all tiers but in small numbers 
relative to Churned, indicating that temporary dormancy was not the primary 
behavioral response to COVID. Users who stopped reviewing largely did not 
come back.

**New Post-COVID** counts spike sharply in the 2020 and 2021 cohort columns, 
confirming that post-COVID WAU recovery was driven by new acquisitions 
rather than reactivation.

### 3.3 COVID Impact by Segment — No Clear Cohort Gradient

The week-over-week activity change analysis during the COVID window 
(2020-W08 to 2020-W20) showed no consistent pattern by cohort age. 
Unlike the retention analysis — where older cohorts showed relatively 
better long-term retention — the immediate activity shock during the 
COVID window was distributed fairly uniformly across cohort years within 
each engagement tier.

This distinction is analytically important: cohort tenure predicted 
long-term churn probability but did not predict short-term activity 
resilience during the disruption itself. The immediate shock was driven 
by external circumstances affecting all users equally. The divergence in 
long-term outcomes came later, as older-cohort users were more likely to 
eventually return.

---

## 4. Business Implications

**Engagement depth is a leading indicator of retention resilience, but 
not of disruption immunity.** Power Users and older cohorts showed better 
long-term retention rates, but all segments experienced comparable 
short-term activity shocks. A platform team monitoring only WAU during a 
disruption would see similar signals across segments — the divergence in 
outcomes becomes visible only in the months following the shock.

**Post-disruption WAU recovery can mask permanent user base turnover.** 
Philadelphia Yelp's reviewer counts showed partial recovery in 2021-2022, 
but this recovery came almost entirely from new user acquisition. A product 
team celebrating recovering WAU numbers without tracking retention cohorts 
separately would miss that the platform effectively replaced its pre-COVID 
user base rather than recovering it. These are operationally very different 
situations requiring different responses.

**Re-engagement investment should be calibrated to dormancy rates, not 
churn rates.** With Dormant Then Returned users representing a small 
fraction of pre-COVID users across all segments, the addressable 
re-engagement pool is much smaller than raw churn numbers suggest. 
Budget allocated to re-activation campaigns would reach relatively few 
users. Investment in new user onboarding depth — building engagement habits 
early — would have higher expected return given that shallow engagement 
was the most common churn precursor.

---

## 5. Limitations

**Platform specificity.** Yelp is a review platform, not a consumer app 
with traditional DAU/WAU instrumentation. Review frequency is inherently 
lower than app session frequency, meaning the WAU metric here captures 
a different behavioral signal than it would in a social or utility app 
context. The analytical method is directly transferable; the absolute 
numbers are not.

**COVID as a confound.** Using COVID as the disruption event means the 
findings reflect both platform-specific factors and broad behavioral 
changes driven by business closures and public health restrictions. 
Isolating platform-specific retention factors would require a control 
market unaffected by COVID, which is not available in this dataset.

**Observation window.** The dataset ends in 2022. Users classified as 
Churned may have returned after 2022 — the classification reflects behavior 
within the observation window, not permanent lifetime status.

---

## 6. Technical Notes

All data transformation was performed in DuckDB, run in-process via 
Python (no server, no separate database service). The full pipeline from 
raw JSON ingestion to analytical table export is documented in 
yelp_analysis.ipynb. Key SQL constructs used:

- `STRFTIME()` for week and year extraction from timestamps
- `EPOCH()` for continuous date arithmetic (user tenure calculation)
- `LAG()` with `PARTITION BY` for week-over-week change computation 
  within engagement tier and cohort segments
- Nested `CASE WHEN` with `SUM()` aggregation for mutually exclusive 
  retention classification

Visualization was built in Tableau Desktop across three views assembled 
into a single dashboard: WAU trend by engagement tier, cohort retention 
heatmap, and COVID-period KPI table by segment.