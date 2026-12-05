# JioHotstar-Style Streaming Analytics Dashboard (Excel)

One Excel workbook that contains the full project: raw data, cleaned data, a 46-step cleaning log, pivot tables, an interactive dashboard (KPIs, charts, slicers) and written business insights.

> **Disclaimer:** Independent portfolio project, not affiliated with JioHotstar. All data is simulated and plan prices are assumed.

![Dashboard](dashboarddashboard_screenshot.png)
## Download and open
1. Go to the [Releases page](https://github.com/Abinaya12042005/jiohotstar-streaming-analytics-excel/releases/latest) and download `JioHotstar_Streaming_Analytics_Dashboard.xlsx` (about 51 MB)
2. Open it in **Excel desktop** (Microsoft 365 or Excel 2013+) and click **Enable Editing**
3. Go to the **DASHBOARD** sheet and click the slicers (plan, gender, age group, category). All KPIs and charts update together
## What is inside the workbook

| Sheet | Contents |
|---|---|
| HOME | Landing page |
| RAW DATA | Original messy data: 103,000 rows x 39 columns |
| CLEANED DATA | Cleaned data: 100,000 rows x 39 columns |
| CLEANING LOG | 46 documented steps: issue, records affected, action, before/after, formula, validation |
| PIVOT CHART | Pivot tables and pivot charts behind the dashboard |
| DASHBOARD | 4 KPIs, 6 charts and 4 slicers |
| INSIGHTS | 18 business insights with evidence and recommendations |
| KPI PIVOT, User_id, Chart | Supporting pivots and helper sheets |

## Dataset
- 100,000 viewing records, 39 columns, Jan-Oct 2026, 7,887 users
- Groups: user (age, gender, city, plan), device and network, time (date, hour, month), content (category, genre, language), cricket match details, viewing (minutes, completion, rating)
- The raw data was generated with a Python script that deliberately adds real-world data problems

## Data cleaning (103,000 raw rows to 100,000)

| Issue | Count |
|---|---|
| Duplicate rows | 3,000 |
| Missing values stored as text (N/A, NA, null, -) | 16,922 |
| Dates in 4 text formats | 2 columns |
| Impossible ages | 295 |
| Outliers: minutes 9999 / completion above 100 / invalid hours | 196 / 288 / 212 |

Every step has a before/after example and the formula used (see the **CLEANING LOG** sheet).

## Dashboard
- **KPIs:** total watch time, average completion, total views, average minutes per view
- **Charts:** category share, plan share, monthly trend, city views, hourly views, device share
- **Slicers:** plan, gender, age group, category, connected to every pivot through one shared pivot cache

## Key insights
- Cricket = 50.1% of watch time from 29.5% of views; the IPL window (Mar-Jun) = 65.3% of yearly minutes
- Primetime 7-9 PM = 49.6% of views; mobile = 61.8% of watch time
- Half of the users are on the free plan, and paid users do not watch more than free users
- 21.7% of paid users churned
- Core audience is aged 25-44 (67.4% of views)

All 18 insights with recommendations are in the **INSIGHTS** sheet.

## Tools
Excel (Pivot Tables, Pivot Charts, Slicers, formulas, Find & Replace), Python (data generator)

## Lessons learned
A Find & Replace without "Match entire cell contents" damaged valid values (for example Telangana became Telanga). I found it by validating against the raw data, fixed it and documented it in the cleaning log. Now I always keep a raw copy and log every change.

## Limitations
- Simulated data, so patterns reflect how the data was generated and not real JioHotstar behaviour
- Plan prices (Super Rs 299, Premium Rs 499) are assumed
- Unique users use a distinct count of user_id (7,887); the KPI card shows average completion because a distinct count needs the Data Model

## Author
Abinayaa J: [LinkedIn](https://www.linkedin.com/in/abinaya-j-69549227b) | [GitHub](https://github.com/Abinaya12042005)
