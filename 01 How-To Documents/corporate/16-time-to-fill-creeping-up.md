---
title: "Chapter 16 — \"My time-to-fill is creeping up\""
type: concept
created: 2026-04-28
updated: 2026-12-21
tags: [how-to, corporate, troubleshooting, scenario, time-to-fill, analytics, reports, requirement-analyzer, predictive-hiring]
status: active
user-types: [business]
---

# Chapter 16 — "My time-to-fill is creeping up"

![[c-ch16-time-to-fill-trend-chart.png]]

> [!screenshot] Screenshot needed: Velocity & Time-in-Stage report (c-ch16-time-to-fill-trend-chart.png)
> **Screen:** /dashboard/business/reports/velocity → Velocity & Time-in-Stage tab
> **Show:** The "Velocity & Job Health" page with the Velocity & Time-in-Stage tab open: the Median time to hire card, the Slowest stage card, and the Time in stage chart for a 90-day period
> **Highlight:** The Median time to hire number
> **Data:** demo data only

This is the most common alarm bell in corporate TA. You check your reports ([[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14]]) and time-to-hire is up — not catastrophically, but consistently for the last 4–6 weeks. Hiring managers are starting to notice. The instinct is to push harder on sourcing. Don't. Diagnose first, then act.

This chapter walks through the diagnostic process and the most common root causes, in the order you should check them.

## The 5-step diagnostic

When time-to-fill (or fill rate) drifts, these are the questions to answer in this order:

### Step 1 — Is the drift real or noise?

Look at the trend, not the snapshot. Two places help:

- **Analytics → Reports → Velocity & Time-in-Stage** ([https://www.sebenzahub.co.za/dashboard/business/reports/velocity](https://www.sebenzahub.co.za/dashboard/business/reports/velocity)) shows **Median time to hire**, the **Slowest stage**, and **Time in stage** for the period you pick. Run it for this month, then for the same stretch last quarter and last year.
- **Analytics → Recruitment** ([https://www.sebenzahub.co.za/dashboard/business/analytics](https://www.sebenzahub.co.za/dashboard/business/analytics), the **Analytics Overview** page) lets you pick a period (**7D**, **14D**, **30D**, **90D**, **YTD**, **1Y**, or your own From/To dates). The KPI cards show a trend badge against the previous period, and the **Performance** tab has a **Period Comparison**.

Then judge what you see:

- **One bad week** is noise. Don't react.
- **Three weeks of consistent drift** is signal. Continue diagnosing.
- **Seasonality** matters — December and January in SA are dead months for hiring. Compare year-on-year, not just week-on-week.
- **Sample size** matters — if your function usually closes 4 hires a month, slipping to 3 isn't a 25% decline, it's normal variance. The report tells you how many hires the median is measured over.

### Step 2 — Where in the funnel is the drift happening?

On **Analytics → Recruitment**, open the **Pipeline** tab. The **Recruitment Funnel** shows how many candidates reached each stage, with the stage-to-stage conversion percentage underneath. The **Command Center** tab has a **Stage Drop-off Waterfall** that shows the share lost between each pair of stages. Compare this period to an earlier one by changing the dates:

```
Example
Stage                 Earlier       Current    Change
Applied → Screened     35%           35%       OK
Screened → Interviewed 40%           20%       ⚠️ HALVED
Interviewed → Offered  60%           55%       OK
Offered → Hired        85%           75%       slight drop
```

In this example, the drift is between Screened and Interviewed. That's where you investigate, not at sourcing or offers.

![[c-ch16-funnel-conversion-comparison.png]]

> [!screenshot] Screenshot needed: Recruitment Funnel with conversion rates (c-ch16-funnel-conversion-comparison.png)
> **Screen:** /dashboard/business/analytics → Pipeline tab
> **Show:** The Analytics Overview page with a 90D period selected, the Pipeline tab open, the Recruitment Funnel chart and the row of stage-to-stage conversion percentages under it, plus the Stage Velocity and Bottleneck Detection cards below
> **Highlight:** The one conversion percentage that has dropped
> **Data:** demo data only

The funnel **localises** the problem. Without it, you're guessing — and TA leaders who guess waste budget on the wrong fix. The **Bottleneck Detection** card on the same tab flags any stage where candidates sit too long on average.

### Step 3 — Run the AI bias check on stuck requisitions

First find the stuck ones: **Velocity & Job Health → Job Status & Aging** lists your open jobs and how old each one is. Then, on the **Jobs** page ([[01 How-To Documents/corporate/05-posting-jobs|Chapter 5]]), open the **More** menu on each requisition that's been open longer than your usual time-to-fill and click **AI bias check**. It reads the posting's saved qualifications, experience lines and must-have skills, and shows:

- A **Restrictiveness** score out of 100
- The estimated **Talent pool**, and what it would be **With the suggested list**
- **Flagged requirements**, each with the issue and a suggestion to **Try**
- A **Suggested requirements** list you can use instead

You're looking for patterns across multiple requisitions, not just one. If three requisitions all flag the same hard requirement, that requirement is the problem, not the sourcing.

**Try: AI bias check (Requirement Restriction Analyzer) _(Standard)_.** Why this helps in this scenario: it scores how restrictive the requirements on a posting are and how much they shrink the candidate pool, so you can show the hiring manager exactly which "nice-to-have" is killing the time-to-fill. Pair with the hiring-manager conversation in [[01 How-To Documents/corporate/18-hiring-managers-unhappy-with-calibre|Chapter 18]].

![[c-ch16-requirement-restriction-flags.png]]

> [!screenshot] Screenshot needed: AI bias check results (c-ch16-requirement-restriction-flags.png)
> **Screen:** /dashboard/business/jobs → a job's More menu → AI bias check
> **Show:** The "AI bias check" sheet for one posting: the Restrictiveness score out of 100, the Talent pool line, the "With the suggested list" line, two Flagged requirements with their "Try" suggestions, and the Suggested requirements list
> **Highlight:** The Restrictiveness score and the first flagged requirement
> **Data:** demo data only

### Step 4 — Check sourcing channel effectiveness

Open **Velocity & Job Health → Source Effectiveness** ([https://www.sebenzahub.co.za/dashboard/business/reports/velocity?tab=sources](https://www.sebenzahub.co.za/dashboard/business/reports/velocity?tab=sources)). It shows, per channel, how many applications came in, how many qualified and how many were hired. Compare last quarter with this one. If your top channel has gone quiet (LinkedIn algorithm change, Talent CRM gone stale), that's the cause.

> [!screenshot] Screenshot needed: Source Effectiveness report
> **Screen:** /dashboard/business/reports/velocity → Source Effectiveness tab
> **Show:** The Channels card listing three or four channels with applications, qualified and hired counts for the selected period
> **Highlight:** The top channel's row
> **Data:** demo data only

To see whether the channel went quiet or the market moved, use **Predictive Hiring** ([https://www.sebenzahub.co.za/dashboard/business/predictive-hiring](https://www.sebenzahub.co.za/dashboard/business/predictive-hiring), in the **Make Offer** sidebar group). Fill in the job (and a sample candidate with skills) on the **Predict** tab first, then:

**Try: Predictive Hiring — Heatmap tab _(Premium)_.** Why this helps in this scenario: **Generate Talent Heatmap** shows the overall market demand for the role, a skills supply/demand heatmap and location intelligence for South Africa — so you can tell whether candidates dried up across the market or only in your channel. These are AI estimates from the details you enter, not live job-board counts.

**Try: Predictive Hiring — Compete tab _(Premium)_.** Why this helps in this scenario: **Generate Competitive Intelligence** gives a market overview, a competitor analysis and a compensation benchmark for the role — so you know if your offer or sourcing footprint is now off-market.

![[c-ch16-search-market-pulse.png]]

> [!screenshot] Screenshot needed: Predictive Hiring talent heatmap (c-ch16-search-market-pulse.png)
> **Screen:** /dashboard/business/predictive-hiring → Heatmap tab
> **Show:** The Market Demand banner, the Skills Supply/Demand Heatmap and the Location Intelligence card for one demo role
> **Highlight:** The Market Demand level
> **Data:** demo data only

### Step 5 — Check team-level patterns

Open **Analytics → Reports → Cost, Database & Demand → Hiring-Demand Forecast** ([https://www.sebenzahub.co.za/dashboard/business/reports/planning?tab=demand](https://www.sebenzahub.co.za/dashboard/business/reports/planning?tab=demand)). The **Recruiter load** card lists each recruiter with their open requisitions and the median age of those requisitions, and the page flags open requisitions with no owner. If everyone's requisitions are ageing, it's a process or market problem. If only one person's are, it's a coaching or capacity problem.

> [!screenshot] Screenshot needed: Hiring-Demand Forecast recruiter load
> **Screen:** /dashboard/business/reports/planning → Hiring-Demand Forecast tab
> **Show:** The Open requisitions, Per recruiter, Hires (90 days) and Months to clear tiles, and the Recruiter load card with three demo recruiters and their median requisition age
> **Highlight:** The recruiter with the oldest median age
> **Data:** demo data only

## The 8 common root causes

By the time you've worked through the diagnostic, the cause usually fits one of these patterns:

### 1. Screening is too tight

**Symptom:** Big drop between Screened and Interviewed stages. Requisitions have plenty of applicants but very few advance.

**Fix:** Relax one knockout question per stuck requisition. Re-run and watch the volume increase. If quality stays acceptable, leave it relaxed and update the role-family Screening Roles entry ([[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7]]).

### 2. Salary band is below market

**Symptom:** Predictive Hiring's **Offer** tab (the Offer Acceptance Predictor) returns low acceptance probabilities. Candidates accept interviews but decline offers. Decline reasons skew toward "competing offer" or "compensation."

**Fix:** On Predictive Hiring, run the **Salary** tab (**Generate Salary Intelligence**) for the affected roles. It shows SA market benchmarks with P25 and P75 figures. If you're below P25, go back to the hiring manager (and finance) and have the salary conversation. Don't keep submitting candidates against a doomed offer.

### 3. Sourcing channel has gone dry

**Symptom:** Top sourcing channel from last quarter is producing fewer or weaker candidates this quarter. Application volume is down across multiple requisitions.

**Fix:** Diversify. If LinkedIn used to be your top channel and has gone quiet, lean harder on the Talent CRM (Ch.10), internal mobility (Ch.13), or a vendor agency (Ch.10).

### 4. Stage-age has crept up

**Symptom:** Time-to-fill has slowly increased (e.g. from 28 days to 40 days). Candidates are getting picked off by competitors before you can move them forward.

**Fix:** Audit your stage age. On the **Pipeline** (Ch.6), the **Stages** tab shows how many candidates sit in each stage and the average days they've sat there, and the **Needs attention** panel counts cards that are waiting on you or have feedback due. Anything that consistently takes 4+ days at one stage is a process problem. Common culprits in corporate hiring: slow hiring-manager feedback after interviews, unclear next steps after panel debrief, slow Finance approvals on offers.

### 5. Hiring-manager expectations have shifted

**Symptom:** A specific hiring manager's requisitions have become harder to fill. Other managers' reqs are normal.

**Fix:** Have the difficult conversation ([[01 How-To Documents/corporate/18-hiring-managers-unhappy-with-calibre|Chapter 18]]). The brief may have drifted upward, the manager's read of the role may have changed, or the panel may now be applying a stricter bar than the original brief warranted. Address it directly, not by sourcing harder.

### 6. The market has shifted

**Symptom:** All your engineering reqs are slow. Or all your senior reqs. Or all your reqs in one city. The pattern is sector-wide, not requisition-specific.

**Fix:** This is real. Markets cycle. Use Predictive Hiring's **Heatmap** and **Compete** tabs and Predictive Analytics (Ch.14) to confirm. Once confirmed, broaden your sourcing surface (adjacent skill profiles — Predictive Hiring's **Arbitrage** tab suggests some), or have honest conversations with hiring managers about realistic timelines.

### 7. A team member is overloaded or underperforming

**Symptom:** The **Recruiter load** card shows one recruiter's requisitions are much older than everyone else's. Their candidates are stuck more often than the team average.

**Fix:** Coaching or capacity conversation. Look at their Pipeline — are they slow at responding? Are their scorecards thin? Are they holding candidates without progressing them? Do they simply have too many open requisitions? The pattern in their data tells you what to fix.

### 8. Your AI tools have drifted

**Symptom:** AI match scores look reasonable but the candidates they're surfacing don't actually convert. AI screening is recommending people who fail at interview.

**Fix:** Audit the requirements saved on your jobs — if must-have skills, qualifications and experience are wrong at posting time, the AI optimises for the wrong thing. Fix them and rerun. Also check that the Screening Roles configuration is current — outdated criteria produce outdated shortlists.

## The action sequence

Once you've diagnosed:

1. **Pick the single highest-impact cause** from the diagnosis. Don't try to fix everything at once.
2. **Make the fix.** Loosen the knockout, have the hiring-manager conversation, fix the requirements, coach the recruiter — whichever applies.
3. **Wait two weeks** and re-check the metric. Two weeks is the minimum window to see signal vs noise on a fix.
4. **If improved, leave it.** If not improved, move to the next-highest-impact cause and repeat.

Don't change five things at once. You'll have no idea which fix worked.

## When to escalate

Some time-to-fill drifts aren't your problem to solve alone:

- **Market-wide downturn** — talk to executive leadership about cost discipline and pipeline focus
- **Major hiring-manager engagement issue** across multiple managers — this is an HRBP / TA leader conversation, not a recruiter one
- **Legal / compliance issue** affecting hiring (e.g. EE plan target slip, B-BBEE certificate impact) — talk to your compliance lead
- **Time to hire keeps rising for 8+ weeks** in your reports — this isn't a tactical fix, it's a strategic conversation with the executive team about budget, headcount, or compensation strategy

## Pro tips

- **Track baselines.** Without knowing your historical time-to-fill, you can't tell whether you're drifting. Spend 30 minutes establishing your baselines for time-to-hire, fill rate, and conversion ratios per role family.
- **Don't react to one bad week.** Noise is noise. Wait for signal.
- **Cross-check with team perception.** Sometimes the data shows a drift your team has already felt and discussed at lunch. Their qualitative read is usually right; the data just confirms it.
- **Fix one thing at a time.** Multiple simultaneous changes destroy your ability to learn from the result.
- **Document the diagnosis.** Even if you fix it quickly, write down what was wrong and what worked — a Knowledge Base page ([[01 How-To Documents/corporate/15-knowledge-base|Chapter 15]]) is a good home for it. Six months later when it happens again, you'll thank yourself.

## Features referenced in this chapter

| # | Feature | Tier | Used at step |
|---|---------|------|--------------|
| 1 | AI bias check (Requirement Restriction Analyzer) | Standard | Step 3 — quantify over-restriction |
| 2 | Velocity & Job Health reports (time in stage, job aging, source effectiveness) | — | Steps 1, 3 and 4 — trend, stuck reqs, channels |
| 3 | Predictive Hiring — Heatmap, Compete and Salary tabs | Premium | Step 4 — confirm market shift |
| 4 | Hiring-Demand Forecast — Recruiter load | — | Step 5 — team-level patterns |

## Checklist

- [ ] You've confirmed the drift is real (not noise) using trend, not snapshot
- [ ] You've localised the problem using the Recruitment Funnel and Stage Drop-off Waterfall
- [ ] You've run the AI bias check on stuck requisitions
- [ ] You've checked Source Effectiveness, and used Predictive Hiring to tell a channel problem from a market shift
- [ ] You've checked team-level patterns in Recruiter load
- [ ] You've picked one fix and waited two weeks before judging it
- [ ] You've documented the diagnosis for next time

## Next chapter

[[01 How-To Documents/corporate/17-candidates-ghosting-between-stages|Chapter 17 — "Candidates are ghosting between stages"]]

## References

- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[01 How-To Documents/corporate/15-knowledge-base|Chapter 15 — Knowledge base]]
- [[01 How-To Documents/corporate/17-candidates-ghosting-between-stages|Chapter 17 — Candidates ghosting]]
- [[01 How-To Documents/corporate/18-hiring-managers-unhappy-with-calibre|Chapter 18 — Hiring managers unhappy with calibre]]
