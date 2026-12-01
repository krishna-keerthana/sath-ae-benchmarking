# SaTH A&E performance benchmarking (Nov 2025 to Oct 2026)

An analysis of A&E 4-hour performance at The Shrewsbury and Telford Hospital NHS Trust (SaTH), compared with England and four West Midlands acute trusts: University Hospitals of North Midlands, Wye Valley, Worcestershire Acute and The Royal Wolverhampton. I built it to practise the kind of KPI and benchmarking reporting an NHS performance team produces, using NHS England's published monthly data.

## Key findings

- SaTH saw 44.5% of Type 1 patients within 4 hours over the 12 months, against 60.7% for England. This was the lowest of the five West Midlands trusts compared; Wolverhampton was highest at 64.2%.
- England improved by about 7 points between January and March 2026 and stayed higher. SaTH rose only in April (49.1%) before returning to 43% to 45%, so the gap with England widened from about 15 points to 16 to 17 points.
- Around 81% of SaTH's attendances are Type 1, against around 60% for England, so SaTH's all-types figure gets less lift from quicker urgent care attendances. Type 1 is the fairer comparison.
- [Your 12-hour waits finding here]
- These figures show the scale of pressure on SaTH's emergency pathway, and why timely, accurate performance reporting matters.

## Charts

![Monthly Type 1 performance](chart1_type1_trend.png)

![12-month summary](chart2_summary.png)

## Data quality checks

- 11 files had a national TOTAL row labelled "TOTAL", but February's total row used the month name instead. That made TOTAL look like a provider in one check, which I found and corrected.
- 7 providers (walk-in centres, urgent care centres and one community trust) stopped reporting from April 2026. They don't have Type 1 A&Es, so the Type 1 comparison isn't affected.
- The February 2026 file name didn't say "revised", so I checked the NHS England page, confirmed it was revised and corrected the flag.
- My England totals for attendances and 4-hour breaches matched NHS England's TOTAL rows exactly in all 12 months.

## Method

- Python (pandas, matplotlib) in Google Colab.
- 12 monthly provider-level CSV files, combined and cleaned.
- The 4-hour percentage is calculated from raw counts of attendances and breaches, not by averaging monthly percentages.
- Comparator trusts chosen by region and type of trust.

## Limitations

- September and October 2026 are provisional and may be revised.
- The comparator trusts were chosen by region and type, not by a formal peer method.
- It uses published monthly totals only, so it can't show causes such as bed occupancy, ambulance handovers or staffing.
- There's no adjustment for differences in case mix or demand between trusts.

## How to run

Download the 12 monthly CSV files from the source below, put them in a folder called `ae_data/`, open the notebook in Google Colab and select Runtime > Run all.

## Source

NHS England, Monthly A&E Attendances and Emergency Admissions:
https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/
