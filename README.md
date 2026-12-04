# Excel-Sheet-National-Vs-District-Store-Ranker-Excel-Sheet

# 📊 Store Performance Ranker

**A KPI scorecard and ranking system for a 12-store retail district in the telecom industry.**

I built this tool as a District Manager overseeing 12 wireless retail stores across four Northeast states (MA, NH, CT, RI). It replaced a manual, spreadsheet-by-spreadsheet review process. It brings national and dealer-level performance data into one view, ranks every store, flags compliance risks down to the individual rep, and calculates incentive payouts automatically.

> 🔒 **All data has been anonymized.** Employee names, store names, addresses, store IDs, dealer codes and dollar figures have been replaced with placeholder values. The structure, metrics and logic reflect the real tool.

🔗 **[Live Dashboard](https://vladimirdavid004.github.io/store-performance-ranker/)** *(GitHub Pages)*

![Dashboard Screenshot](images/dashboard_screenshot.png)

---

## 🎯 The Problem

Store performance data came from several disconnected reports: a national scorecard ranking about 5,500 stores, a dealer-level scorecard ranking 270 stores, flagged-activation compliance reports, and separate payout calculations. To answer basic questions, I had to cross-reference all of them by hand:

- Which stores need attention first, and on which metrics?
- How does a store rank nationally compared with how it ranks within the dealer network?
- Which reps are driving compliance risk?
- What is each store earning in commission and bonuses?

## 🛠️ What I Built

| Component | Description |
|---|---|
| **Excel Ranking Model** | A six-tab workbook that combines national, dealer and compliance data, with formula-driven payout calculations |
| **Performance Scorecard** | Rates every store, store manager (RSM) and sales rep (RSR/ME) on a 3-point scale, flagging anyone below 100% of GP goal for an action plan |
| **Interactive HTML Dashboard** | A store-by-store scorecard viewer with district rankings, a "focus areas" view of the bottom 4 stores, and a rep-level risk breakdown. Built in HTML and CSS only, with no JavaScript |
| **Clean CSV Export** | A flattened dataset (12 stores × 82 columns) ready for Python or SQL analysis |

## ⚙️ How It Works

**1. Weighted National Scorecard.** Each store is scored on 9 KPIs, each with a set weight:

| KPI | Weight |
|---|---|
| Prepaid Phone Activations % to Target | 20% |
| Premium Plan Attach % to Target | 20% |
| Prepaid Home Internet Activations | 10% |
| Feature Revenue | 10% |
| 95-Day Activation Retention | 10% |
| 95-Day Feature MRC Retention | 10% |
| Flagged Activations Rank | 10% |
| Prepaid BTS Activations | 5% |
| CSAT Survey Score | 5% |

**2. Quartile Banding.** Ranks are color-coded by quartile so problem areas stand out right away:
- 🟩 Top 25% · 🟢 26–50% · 🟨 51–75% · 🟥 Bottom 25%

**3. Flagged Activations Risk Model.** This tracks three fraud and compliance indicators, each weighted equally at 33%: rate plan downgrades, device movement, and high-risk activations. It breaks each one down to the rep level so coaching can be targeted to the right person.

**4. Automated Payout Calculations** (they update whenever the inputs change):
- **GP Commission:** 3.5% of Net GP if GP is above 110% of goal
- **Accessory Commission:** 1.8% of accessory revenue if accessories are above 110% of goal
- **Performance Bonus:** $250 if gross activations are above 100% of goal
- **Top-Performer Bonus:** $100 if the store ranks in the national top 20% **and** has a CSAT of 8.7 or higher

## 💡 Key Insights

- **National and dealer rankings told different stories.** 9 of the 12 stores sat in the national bottom 25%, yet two of them ranked in the top quarter of the 270-store dealer network (#24 and #40). Without this tool, that gap was easy to miss.
- **Compliance risk was concentrated.** Just 2 of 38 reps accounted for 27 of the 45 flagged high-risk activations (60%), so a few targeted coaching conversations could have a big effect.
- **Strong CSAT didn't guarantee strong results.** Two stores scored a perfect 10.0 in customer satisfaction while missing some activation targets by more than half.

## 📁 Repository Structure

```
store-performance-ranker/
├── README.md
├── data/
│   └── Store_Performance_Ranker.csv      # Flattened dataset for analysis
├── excel/
│   ├── Store_Performance_Ranker.xlsx     # Ranking model with payout formulas
│   └── performance_scorecard_final.xlsx  # RSM / RSR performance ratings
├── dashboard/
│   └── index.html                        # Interactive scorecard dashboard
└── images/
    └── dashboard_screenshot.png
```

## 🧰 Tools & Skills

**Tools:** Excel (nested IF/AND logic, weighted scoring, conditional formatting) · HTML/CSS · CSV data modeling

**Skills:** KPI design · Performance analytics · Data consolidation · Compensation modeling · Risk and compliance monitoring · Data anonymization

## 👤 About Me

I'm moving from 7+ years in telecom retail leadership into data analytics. This project came directly from a real problem I solved on the job, turning messy multi-source reporting into a clear, actionable view.

📫 Connect with me on [LinkedIn](#) · [GitHub](https://github.com/vladimirdavid004)

*This is not real company names or data 

Excel Version

<img width="873" height="286" alt="Screenshot 2026-12-04 at 2 38 03 PM" src="https://github.com/user-attachments/assets/3f1b9320-9a68-40a7-ad9a-465a1f9f9451" />

HTML Version 

<img width="569" height="833" alt="Screenshot 2026-12-04 at 2 37 37 PM" src="https://github.com/user-attachments/assets/6eee5a3b-0950-4e0d-bfb0-39f303591c76" />

