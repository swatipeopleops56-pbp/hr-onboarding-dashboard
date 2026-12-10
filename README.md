# HR Onboarding Dashboard (Excel and Data Studio)

I built the same HR onboarding dashboard twice, once in **Excel** and once in **Google Data Studio (formerly Looker Studio)**, using one sample dataset of 40 new hires. It answers the questions a People Operations team asks every week: how many people are joining, where they work, which teams are growing, and how far along their onboarding is.

**Live dashboards (view only):**
- [Data Studio dashboard (interactive filters)](https://datastudio.google.com/reporting/f8c2bd07-c60a-4c09-9605-2cbd8f87a4b0/page/sNMFG)
- [Excel dashboard (Excel for the web)](https://1drv.ms/x/c/7285c01e6f038d79/IQBI5q0PI2woT6pwGUHcLcTsAVVy4Pd1nilNUuDSSlHn9_Q?e=tvp6uJ)

All names and numbers are made up for this portfolio project. No real employee data is used.

---

## Data Studio version

![Data Studio dashboard](data-studio-dashboard.png)

## Excel version

![Excel dashboard](excel-dashboard.png)

---

## What the dashboard shows

| View | Question it answers |
|---|---|
| Total New Hires | How many people are we onboarding? |
| New Hires by Department | Which teams are growing fastest? |
| Work Location Mix | How many hires are office, hybrid or remote, so IT knows what to prepare? |
| Onboarding Status | How many hires have completed onboarding, are in progress or have not started? |
| New Hires by Start Month | When are the busy months for onboarding? |
| Training Completed (Excel) | What share of hires have finished mandatory training? |

## Key insights from the sample data

- **40 new hires** between July 2026 and February 2027.
- **Engineering** is the largest hiring team with 10 hires, followed by IT and Sales with 7 each.
- **November 2026** was the busiest start month with 8 hires, so onboarding capacity should be planned ahead of it.
- **40% of hires are in progress** and 35% have not started yet, so most onboarding work is still ahead.
- Only **53% have completed mandatory training**. One hire finished the 90-day onboarding period with training still pending, which is a compliance follow-up for HR.

## How I built it

**Excel (Excel for the web)**
- Built 4 **pivot tables** from the hire data: by department, work location, onboarding status and start month.
- Turned each into a chart: a sorted bar chart, a doughnut chart with percentages, and two column charts.
- Created number tiles with **COUNTA** and **COUNTIF** formulas, for example `=COUNTIF(HireData[Mandatory Training],"Completed")/COUNTA(HireData[Employee ID])`.
- Laid everything out on a single Dashboard sheet for managers.

**Data Studio**
- Connected the same data from **Google Sheets**.
- Built a scorecard, a bar chart, two donut charts and a monthly column chart.
- Added **drop-down filter controls** for Department and Work Location. One selection updates every chart on the page.

## Excel vs Data Studio: what I learned

| | Excel | Data Studio |
|---|---|---|
| Best for | Pivot tables, formulas and quick analysis | Interactive, shareable dashboards |
| Filters | Excel for the web could not connect one slicer to several pivot tables | One filter control updates every chart on the page |
| Number tiles | Flexible formulas (COUNTIF, percentages) | Scorecards with built-in counts |
| Sharing | OneDrive view-only link | Public view link that anyone can open and filter |
| Cost | Free in the browser with a Microsoft account | Free with a Google account |

Using both showed me that Excel is strongest for analysis and ad-hoc reporting, while Data Studio is better when managers need to explore the data themselves.

## Data

`hr-onboarding-dashboard.xlsx` holds the sample data (40 made-up hires) with these columns: Employee ID, Full Name, Job Title, Department, Manager, Work Location, Employment Type, Hire Source, Start Date, Start Month, 30-Day Check-in, 60-Day Check-in, 90-Day Review, Onboarding Status and Mandatory Training. The check-in dates and onboarding status are formulas based on the start date and an "as of" date (December 10, 2026).

## Related project

This dashboard pairs with my [New Hire Onboarding Automation](https://github.com/swatipeopleops56-pbp/hr-onboarding-automation-n8n), an n8n workflow that collects onboarding data through a form, calculates the 30/60/90-day dates, logs each hire in Google Sheets and emails the new hire and their manager. The automation collects the data, and this dashboard shows it.

## About this project

I designed the dashboard and built both versions myself, using Claude as a guide while learning the tools. The sample data was generated for this project.

**Swati Sabharwal**, HR / People Operations professional, Toronto
[LinkedIn: Swati Sabharwal](https://www.linkedin.com/in/swati-m-28aa1a97/)
