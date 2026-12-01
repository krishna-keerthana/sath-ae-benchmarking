# SaTH A&E performance benchmarking (Nov 2025 to Oct 2026)

I compared A&E 4-hour performance at The Shrewsbury and Telford Hospital NHS Trust (SaTH) with England and four West Midlands trusts: North Midlands, Wye Valley, Worcestershire and Wolverhampton. I used NHS England's published monthly data.

I did this to understand SaTH's performance before applying for a Performance Analyst role, and to practise the kind of KPI and benchmarking reports a performance team produces.

## Key findings

- SaTH saw 44.5% of Type 1 patients within 4 hours over 12 months. England was 60.7%. SaTH was the lowest of the five trusts I compared.
- England improved by about 7 points from January to March 2026. SaTH improved only in April (49.1%), then went back to 43% to 45%.
- About 81% of SaTH's attendances are Type 1, compared with about 60% for England. This means SaTH's all-types figure gets less lift from quicker urgent care visits, so Type 1 is the fairer comparison.
- SaTH's all-types figure was 52.5% (England 74.9%). The national target is 82% for every trust by March 2027.
- SaTH had 15,523 patients wait 12 hours or more from decision to admit. That is 115 per 1,000 Type 1 attendances. The other four trusts ranged from 29 to 71.

## Charts

![Monthly Type 1 performance](chart1_type1_trend.png)

![12-month summary](chart2_summary.png)

The 82% line is the 2026/27 target. It applies to all A&E types, so I show it on the Type 1 chart as a reference only.

## Data checks

- February's national total row was labelled with the month name instead of "TOTAL". I found this and fixed it.
- The February file name didn't say "revised". I checked the NHS England website, confirmed it was revised and updated my flag.
- 7 providers (walk-in and urgent care centres, and one community trust) stopped reporting from April 2026. None have Type 1 A&Es, so the Type 1 results are not affected.
- My England totals matched NHS England's published totals exactly in all 12 months.

## Method

- Python (pandas, matplotlib) in Google Colab
- 12 monthly CSV files, combined and cleaned
- 4-hour percentages calculated from raw counts, not by averaging monthly percentages
- 12-hour waits shown per 1,000 Type 1 attendances so trusts of different sizes can be compared fairly
- Comparison trusts chosen by region and type of trust

## Limitations

- September and October 2026 are provisional and may change.
- Comparison trusts were chosen by region and type, not by a formal peer method.
- The 12-hour rate uses Type 1 attendances. Emergency admissions via A&E would be a better measure, and is a possible next step.
- Monthly totals can't show causes such as bed occupancy, ambulance handovers or staffing.
- There is no adjustment for differences in patient mix between trusts.

## How to run

Download the 12 monthly CSV files from the link below, put them in a folder called `ae_data/`, open the notebook in Google Colab and click Runtime > Run all.

## Source

NHS England, Monthly A&E Attendances and Emergency Admissions (downloaded 30 November 2026):
https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/

Target: NHS England Medium Term Planning Framework 2026/27 to 2028/29.

I used AI tools to help with some code and proofreading. The analysis, data checks and findings are my own.
