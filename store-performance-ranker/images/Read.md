https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/1
https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/2
https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/3
https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/4

These screenshots walk through the main views of the Store Performance Ranker. All data is anonymized: store names, IDs, employee names and dollar figures are placeholders.

---

### 1. District Overview Dashboard
![District Overview Dashboard]([01_district_overview_dashboard.png](https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/1
))

This is the landing view of the interactive HTML dashboard and gives a one-page picture of the whole 12-store district.

- **Territory Summary:** ranks every store side by side on two separate lists, its national rank (out of 5,572 stores) and its Flagged Activations compliance rank, so performance and risk can be compared at a glance.
- **Quartile badges:** color-coded tags (Top 25%, 26–50%, 51–75%, Bottom 25%) show right away where each store stands.
- **District GP / Accessory / Gross Acts Ranking:** shows each store's % to goal on the three core sales metrics and sorts the stores by average rank from best to worst.
- **Takeaway:** 9 of the 12 stores fall in the national bottom 25%, and the three stores at the bottom of the district list miss goal by a wide margin on all three metrics.

A dropdown menu at the top switches between this overview, a "Focus Areas" view of the 4 lowest-ranked stores, and a detailed scorecard for each store.

---

### 2. National Scorecard — Excel Model
![National Scorecard Excel]([02_national_scorecard_excel.png](https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/2
))

This is the core data sheet of the Excel ranking model. Each store is scored on 9 weighted KPIs, and each KPI has five columns: **Weight, Rank, Result, Actual and MTD Target**.

- **Conditional formatting** colors each rank and result cell by national quartile, so problem metrics stand out without reading every number.
- **Weighted scoring** shows each KPI's share of the overall score (e.g. Prepaid Phone Activations at 20%, BTS Activations at 5%).
- **Filterable headers** let you sort and slice by any metric.

---

### 3. RSM Performance Scorecard
![RSM Performance Scorecard]([03_rsm_performance_scorecard.png](https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/3
))

This sheet rates each store manager (RSM) on four metrics, each weighted 25%: **GP % to Goal, Gross Acts % to Goal, CSAT and 95-Day Retention**.

- **Rule-based ratings:** formulas convert each raw result into a score from 0 (Below) to 3 (Exceeds Expectations), using defined thresholds such as "Meets: 100%–114.99%" for gross acts.
- **Weighted score:** a combined score summarizes each manager's overall performance.
- **Automatic action plans:** any manager below 100% of GP goal is flagged for an action plan.
- **Manual inputs:** CSAT and retention are highlighted as manual entry fields, while everything else calculates on its own.

---

### 4. Clean Dataset Export
![Dataset Export]([04_dataset_export.png](https://github.com/vladimirdavid004/Store-Performance-Ranker/issues/4
))

This is the unformatted version of the national scorecard data: the same numbers as the formatted Excel model, with no styling. It's the format used for the CSV in the `data/` folder, which is ready to load into Python, SQL or Power BI for further analysis.
