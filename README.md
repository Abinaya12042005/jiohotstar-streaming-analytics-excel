# JioHotstar-Style Streaming Analytics Dashboard (Excel)

An end-to-end Excel analytics project: data cleaning, pivot tables, KPIs, slicers and a themed dashboard built on a simulated streaming dataset.

> **Disclaimer:** Independent portfolio project, not affiliated with JioHotstar. All data is simulated and plan prices are assumed.

![Dashboard](dashboard/dashboard_screenshot.png)

## Dataset
- 100,000 viewing records, 39 columns, Jan-Oct 2026 (7,887 users)
- Groups: user (age, gender, city, plan), device and network, time (date, hour, month), content (category, genre, language), cricket match details, viewing (minutes, completion, rating)
- Generated with a Python script (`scripts/hotstar_100k_uncleaned.py`) that deliberately adds real-world data problems

## Data cleaning (103,000 raw rows to 100,000)
| Issue | Count |
|---|---|
| Duplicate rows | 3,000 |
| Missing values stored as text (N/A, NA, null, -) | 16,922 |
| Dates in 4 text formats | 2 columns |
| Impossible ages | 295 |
| Outliers (minutes 9999, completion above 100, invalid hours) | 196 / 288 / 212 |

All 46 steps with before/after examples and formulas: [`docs/JioHotstar_Cleaning_Log.xlsx`](docs/JioHotstar_Cleaning_Log.xlsx)

## Dashboard
- 4 KPIs: total watch time, average completion, total views, average minutes per view
- 6 charts: category share, plan share, monthly trend, city views, hourly views, device share
- 4 slicers (plan, gender, age group, category) connected to every pivot through one shared pivot cache

## Key insights
- Cricket = 50.1% of watch time from 29.5% of views; Mar-Jun (IPL window) = 65.3% of yearly minutes
- Primetime 7-9 PM = 49.6% of views; mobile = 61.8% of watch time
- Half of users are on the free plan; paid users do not watch more than free users
- 21.7% of paid users churned
- Core audience is aged 25-44 (67.4% of views)

All 18 insights with recommendations: [`docs/JioHotstar_Insights.xlsx`](docs/JioHotstar_Insights.xlsx)

## Tools
Excel (Pivot Tables, Slicers, formulas, Find & Replace), Python (Google Colab data generator)

## Lessons learned
A Find & Replace without "Match entire cell contents" damaged valid values (for example Telangana became Telanga). I found it by validating against the raw data and documented the fix in the cleaning log.

## Files
Full workbook (about 60 MB): see the Releases page.

## Author
Abinayaa J: [LinkedIn](https://www.linkedin.com/in/abinaya-j-69549227b) | [GitHub](https://github.com/Abinaya12042005)
