---
title: "Chapter 69 — Read your analytics"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, analytics, dashboard, pipeline, smart-alerts]
status: active
user-types: [recruiter]
part: "Part 10 — Analytics and AI"
plan-chapter: 69
dashboard-path: /dashboard/recruiter/analytics
---

# Chapter 69 — Read your analytics

Your numbers tell you what's working before your bank balance does. This chapter shows you the Analytics page, what each of its main tabs shows, and a simple rhythm for reading them: a two-minute check every morning and a longer look once a month.

## Where it lives

Open **Analytics** in the side menu, under **Analytics & AI**: [https://www.sebenzahub.co.za/dashboard/recruiter/analytics](https://www.sebenzahub.co.za/dashboard/recruiter/analytics).

The page is headed **Analytics Overview**. Its tabs are:

| Tab | What it shows | Covered in |
|---|---|---|
| **Command Center** | Today's alerts, your efficiency score, a pipeline forecast and which jobs are healthy | This chapter |
| **Overview** | Job status, talent pools, offers, and applications over time | This chapter |
| **Pipeline** | How candidates move through your stages, and how fast | This chapter |
| **Quality** | The quality of your candidates, offers and interviews | This chapter |
| **Performance** | Your top jobs, and this period against the last one | This chapter |
| **AI Insights** | Forecasts, recommendations and risks the AI spots in your numbers | This chapter |
| **Reports** | Every report in one place | [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis\|Chapter 70]] |
| **KPIs** | Your headline numbers and targets | [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis\|Chapter 70]] |
| **Predictive** | Forecasts for the weeks ahead | [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback\|Chapter 71]] |
| **Candidate NPS** | How candidates rate your process | [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback\|Chapter 71]] |

Old links to the KPI Dashboard, Predictive Analytics, Reports and Feedback pages open the right tab here.

## 1. Pick your date range

At the top of the first six tabs you set the period you want to look at:

1. Click a quick range: **7D**, **14D**, **30D**, **90D**, **YTD** (year to date) or **1Y**.
2. Or type your own dates in **From** and **To**.

Below the dates are eight headline cards for that period: **Total Applications**, **Unique Candidates**, **Hires** (with your conversion rate), **Active Jobs**, **Interviews** (with the share completed), **Offers Made** (with the share accepted), **Avg Match Score** and **Alerts**. Where there's an earlier period to compare with, a small badge shows whether the number went up or down.

The date range and cards hide on Reports, KPIs, Predictive and Candidate NPS. Those tabs have their own controls.

> [!screenshot] Screenshot needed: Analytics date range and headline cards
> **Screen:** /dashboard/recruiter/analytics
> **Show:** The Analytics Overview header, the quick range buttons (7D to 1Y), the From and To dates, and the two rows of headline cards with up and down badges.
> **Highlight:** The quick range buttons.
> **Data:** demo data only

## 2. Command Center: every morning

Open **Command Center** first thing. It answers one question: what needs me today?

> [!screenshot] Screenshot needed: Analytics Command Center
> **Screen:** /dashboard/recruiter/analytics → **Command Center**
> **Show:** The tab strip, the KPI cards (including **Alerts**), the **Efficiency Score**, the **Pipeline Forecast** card and the **Smart Alerts** list with an expiring offer and a stale job.
> **Highlight:** The Smart Alerts list.
> **Data:** demo data only

What you'll see, from top to bottom:

- **Efficiency Score.** A score of up to 100, rated **Excellent**, **Good** or **Needs Work**, built from your conversion, offer accept and interview rates.
- **Pipeline Forecast.** Projected interviews, offers and hires, based on how many people sit at each stage and how often they move on. It says **Not enough pipeline data** until you have enough history.
- **Pipeline Momentum.** How many people entered and left each stage. It tells you whether your pipeline is growing, draining or stable.
- **Smart Alerts.** The list to act on. It flags:
  - **Offer expiring**: which candidate, which job, and how many days are left.
  - **Low conversion — review JD**: a job with plenty of views but few applications.
  - **Stale job — no recent applications**: how many days since the last one.
  - **Candidate going cold**: someone stuck at a stage with no recent activity.
  When there's nothing to do, it says **All clear — no anomalies detected.**
- **Activity Heatmap** and **Peak Application Hours.** When candidates apply. Post and send messages at the busy times.
- **Stage Drop-off Waterfall.** How many people you keep, and lose, between each stage.
- **Job Health Matrix.** Every active job with a health dot, its applications, applications in the last 7 days, views, engagement, quality, how many progressed and how many days it's been up.

### Two minutes every morning

1. Clear the **Smart Alerts**. Call about the expiring offer first.
2. Check the **Job Health Matrix** for a red dot. That job needs attention today.
3. Glance at **Pipeline Momentum**. If it says the pipeline is draining, plan some sourcing.

## 3. Overview: the big picture

**Overview** shows where things stand right now:

- **Job Status**: how many jobs are in each status.
- **Talent Pool & Risk**: your pools, members and new members, plus **Ghost Risk**, the number of candidates at low, medium and high risk of going quiet.
- **Offer Snapshot**: your offers and how fast candidates respond.
- **Applications Over Time**, **Pipeline Distribution**, **Weekly Trend** and **Recent Activity**.

If Ghost Risk shows people at high risk, see [[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Chapter 89 — Stop candidates from going quiet]].

## 4. Pipeline, Quality and Performance: monthly

Once a month, give these three tabs half an hour.

**Pipeline** has the **Recruitment Funnel**, **Stage Velocity (Avg Days)** and **Bottleneck Detection**. A stage that takes more than 3 days on average shows amber. More than 7 days shows red. That's your bottleneck.

![[r-ch25-recruiter-analytics-funnel.png]]

> [!screenshot] Screenshot needed: Analytics Pipeline tab (r-ch25-recruiter-analytics-funnel.png)
> **Screen:** /dashboard/recruiter/analytics → **Pipeline**
> **Show:** The Recruitment Funnel, Stage Velocity and Bottleneck Detection cards for a demo date range.
> **Highlight:** The stage marked red in Bottleneck Detection.
> **Data:** demo data only

**Quality** has **Candidate Quality** (how your candidates spread across quality bands), **Offer Performance** and **Interview Analytics** (total, completed, scheduled, cancelled and no-show interviews).

**Performance** has **Top 15 Jobs** (status, applications, views, conversion, match score and a mini pipeline for each job) and **Period Comparison**, which puts applications, candidates, interviews, offers and hires next to the previous period.

> [!screenshot] Screenshot needed: Analytics Performance tab
> **Screen:** /dashboard/recruiter/analytics → **Performance**
> **Show:** The Top 15 Jobs table and the Period Comparison card for a demo date range.
> **Highlight:** One job with a low conversion rate.
> **Data:** demo data only

Ask yourself:

- Which stage loses the most candidates?
- Which stage is slowest, and why?
- Which jobs get views but no applications?
- Are we doing better or worse than last period?

To see each recruiter's own numbers, open **KPIs → Team** ([[01 How-To Documents/recruiter/70-run-reports-and-track-kpis|Chapter 70 — Run reports and track KPIs]]).

## 5. AI Insights: a second opinion

Open **AI Insights** and click **Generate Insights**. The AI reads your numbers for the period and writes **Forecasting**, **Recommendations** and **Risks**. Below that, three cards show what it looked at: **Data Context**, **Pipeline Health** and **Velocity**.

Read it as a second opinion, not an order. If it suggests something, check the numbers yourself first.

> [!screenshot] Screenshot needed: Analytics AI Insights
> **Screen:** /dashboard/recruiter/analytics → **AI Insights**
> **Show:** The AI Pipeline Intelligence card after **Generate Insights** has run, with the Forecasting, Recommendations and Risks blocks, and the three cards below.
> **Highlight:** The **Generate Insights** button.
> **Data:** demo data only

## The rhythm

You don't need every chart every day. Give each one a moment in your week:

| What | When | Time | Where |
|---|---|---|---|
| **Command Center** | Every morning | 2 min | This chapter |
| **KPIs** | Weekly (Monday) | 10 min | [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis\|Chapter 70]] |
| **Pipeline, Quality and Performance** | Monthly | 30 min | This chapter |
| **Predictive** | Mid-month | 20 min | [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback\|Chapter 71]] |
| **Requirement Check** | When one role is stuck | 10 min | [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools\|Chapter 73]] |

## Pro tips

- **Every review ends with a decision.** Ask, "What am I changing because of this?"
- **Watch the trend, not the number.** A time to fill of 28 days means nothing alone. Up from 22 last quarter is a problem.
- **Read numbers together.** Lots of views with few applications points to the job ad. Lots of applications with few interviews points to quality.
- **Share the numbers with your team every week.**

## Checklist

- [ ] You've set a date range and read the headline cards
- [ ] You clear the Smart Alerts every morning
- [ ] You check the Job Health Matrix for red dots
- [ ] You review Pipeline, Quality and Performance monthly
- [ ] You know your slowest stage
- [ ] You've generated AI Insights at least once

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Date range and headline cards | Analytics |
| 2 | Smart Alerts, Efficiency Score, Pipeline Forecast | Analytics → Command Center |
| 3 | Job Health Matrix | Analytics → Command Center |
| 4 | Job status, talent pools, Ghost Risk | Analytics → Overview |
| 5 | Funnel, stage velocity, bottlenecks | Analytics → Pipeline |
| 6 | Candidate quality, offers, interviews | Analytics → Quality |
| 7 | Top jobs and period comparison | Analytics → Performance |
| 8 | AI forecasts, recommendations and risks | Analytics → AI Insights |

## Next chapter

[[01 How-To Documents/recruiter/70-run-reports-and-track-kpis|Chapter 70 — Run reports and track KPIs]]

## References

- [[02-concepts/ai-features]] — The AI behind forecasts and insights
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis|Chapter 70 — Run reports and track KPIs]]
- [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]
- [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
