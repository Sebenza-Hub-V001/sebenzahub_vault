---
title: "Chapter 88 — Fix a falling fill rate"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, troubleshooting, fill-rate, scenario, requirement-check, analytics]
status: active
user-types: [recruiter]
part: "Part 13 — Account and help"
plan-chapter: 88
---

# Chapter 88 — Fix a falling fill rate

This is the most common alarm bell in agency recruitment. You look at your KPIs and your fill rate is down: not a disaster, but steadily for four to six weeks. The instinct is to panic and source harder. Don't. Find the cause first, then act.

This chapter gives you a five-step check, the eight usual causes, and the chapter that helps with each one.

## Where it lives

You'll use these pages:

- **Analytics** (side menu, Analytics & AI): [https://www.sebenzahub.co.za/dashboard/recruiter/analytics](https://www.sebenzahub.co.za/dashboard/recruiter/analytics) — the **KPIs**, **Pipeline** and **Reports** tabs.
- **AI Workbench → Requirement Check**: [https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox?tab=requirement-check](https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox?tab=requirement-check).
- **Jobs → Health**: [https://www.sebenzahub.co.za/dashboard/recruiter/jobs](https://www.sebenzahub.co.za/dashboard/recruiter/jobs).
- **Find Talent → Market** and **Offers → Pay**, for the market and pay checks.

## The 5-step diagnosis

Answer these questions in this order.

### Step 1 — Is the drop real or noise?

Open **Analytics → KPIs**. Switch between **This Week**, **This Month** and **This Quarter**, and look at the trend against the period before, not one week. For the KPIs tab in full, see [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis|Chapter 70 — Run reports and track KPIs]].

> [!screenshot] Screenshot needed: KPIs trend
> **Screen:** /dashboard/recruiter/analytics?tab=kpis
> **Show:** The KPIs tab with the period switch (This Week, This Month, This Quarter), the KPI cards with their up or down trend badges, and the inner tabs (Overview, Activity, Funnel, Revenue, Team, Insights).
> **Highlight:** The period switch and one trend badge.
> **Data:** demo data only

- **One bad week** is noise. Don't react.
- **Three weeks of decline** is a signal. Keep going.
- **Seasons matter.** December and January are quiet in South Africa. Compare with the same time last year.
- **Small numbers mislead.** If you usually make 2 placements a month, making 1 isn't a crisis.

### Step 2 — Where in the funnel is the drop?

Open **Analytics → Pipeline** (the **Recruitment Funnel** card), or the **Funnel** tab on **KPIs**. Compare now with your usual numbers:

```
Stage                Usual    Now     Change
Applied → Screened    35%     35%     OK
Screened → Interview  40%     20%     ⚠️ HALVED
Interview → Offer     60%     55%     OK
Offer → Placed        85%     75%     slight drop
```

Here the drop is between screening and interview. That's where to look, not at sourcing or offers. For the Pipeline tab in full, see [[01 How-To Documents/recruiter/69-read-your-analytics|Chapter 69 — Read your analytics]].

![[r-ch31-fill-rate-trend-diagnostic.png]]

> [!screenshot] Screenshot needed: Funnel by stage (r-ch31-fill-rate-trend-diagnostic.png)
> **Screen:** /dashboard/recruiter/analytics?tab=pipeline
> **Show:** The Analytics Pipeline tab with the **Recruitment Funnel** card and the **Stage Velocity (Avg Days)** and **Bottleneck Detection** cards below it.
> **Highlight:** The drop between two funnel stages.
> **Data:** demo data only

### Step 3 — Check the stuck jobs

For each job that's open longer than your usual time to fill:

- Open **AI Workbench → Requirement Check** and type or paste in the job's requirements. It shows which requirements shrink the pool the most. See [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]].
- Open **Jobs → Health** to see which jobs need attention. See [[01 How-To Documents/recruiter/19-manage-your-live-jobs|Chapter 19 — Manage your live jobs]].

Look for patterns across several jobs. If three jobs all lose most applicants at the same knock-out, that knock-out is the problem, not the sourcing.

![[r-ch31-requirement-restriction-flags.png]]

> [!screenshot] Screenshot needed: Requirement Check results (r-ch31-requirement-restriction-flags.png)
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=requirement-check
> **Show:** The Job Requirement Analyzer after a run, with the result tabs (Overview, Bias, Compliance, Benchmark, Funnel and the rest) and the requirements that shrink the pool most flagged.
> **Highlight:** The most restrictive requirement.
> **Data:** demo data only

### Step 4 — Check your sources

Open **Analytics → Reports** and click **Source Effectiveness**. It shows applications, qualified candidates and placements for each channel. Compare last quarter with this quarter. If your top source has gone quiet, that may be the cause.

> [!screenshot] Screenshot needed: Source Effectiveness report
> **Screen:** /dashboard/recruiter/reports/velocity?tab=sources
> **Show:** The report with the **Source Effectiveness** tab selected, the period picker, and the table of channels with their applications, qualified and placed counts and rates.
> **Highlight:** The top source row.
> **Data:** demo data only

**Find Talent → Market** shows what's happening in the market for the role, such as pay and competitor activity. See [[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]].

### Step 5 — Check by recruiter

Open **Analytics → KPIs → Team**. If everyone's fill rate is down, it's a process or market problem. If one recruiter is down, it's a coaching conversation.

## The 8 common causes

### 1. Screening is too tight

**Signs:** A big drop between screening and interview. Plenty of applicants, few move on.

**Fix:** Relax one knock-out on each stuck job. If quality holds, leave it relaxed. See [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]].

### 2. The pay is below market

**Signs:** Candidates take interviews but decline offers. Decline reasons are "competing offer" or "pay".

**Fix:** Check the role on **Offers → Pay** ([[01 How-To Documents/recruiter/53-get-the-pay-right|Chapter 53 — Get the pay right]]). If you're well below the market, talk to the client about pay. Don't keep submitting candidates to an offer that will fail.

### 3. A source has dried up

**Signs:** Fewer or weaker candidates from your usual source, across several jobs.

**Fix:** Widen your net:

- Search your own database on Find Talent ([[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]).
- Rediscover past candidates ([[01 How-To Documents/recruiter/26-rediscover-past-candidates|Chapter 26 — Rediscover past candidates]]).
- Use your talent pools ([[01 How-To Documents/recruiter/27-build-a-talent-pool|Chapter 27 — Build a talent pool]]).
- Run a marketing campaign ([[01 How-To Documents/recruiter/82-run-marketing-campaigns|Chapter 82 — Run marketing campaigns]]).

### 4. Time to fill has crept up

**Signs:** Time to fill has slowly grown, say from 28 to 40 days. Competitors snap up candidates first.

**Fix:** Check how long candidates sit in each stage on the Pipeline ([[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]), or on **Analytics → Pipeline → Stage Velocity (Avg Days)**. Anything that regularly takes four days or more at one stage is a process problem. Usual causes: slow client feedback, unclear next steps after interview and slow offer approvals.

### 5. One client's expectations have changed

**Signs:** One client's roles are harder to fill. Others are normal.

**Fix:** Have the honest conversation ([[01 How-To Documents/recruiter/90-win-back-an-unhappy-client|Chapter 90 — Win back an unhappy client]]). Don't just source harder.

### 6. The market has changed

**Signs:** All your roles in one sector, level or city are slow.

**Fix:** Confirm it with **AI Workbench → Location Intel** ([[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]), **Analytics → Predictive** ([[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]) and **Find Talent → Market**. Then widen your sectors, or give clients realistic timelines.

### 7. A recruiter is struggling

**Signs:** One recruiter's numbers have dropped. Their candidates get stuck more often.

**Fix:** Look at their pipeline together. Are they slow to reply? Are their scorecards thin? Are they holding candidates without moving them? Their data shows you what to coach.

### 8. Your job requirements are off

**Signs:** AI match scores look fine, but the candidates they surface don't get hired.

**Fix:** Check the requirements on your jobs. If they're wrong, matching looks for the wrong things. Fix them and match again. See [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]].

## What to do once you know

1. **Pick the one cause with the biggest impact.** Don't fix everything at once.
2. **Make the fix.**
3. **Wait two weeks** and check again.
4. **If it worked, keep it.** If not, move to the next cause.

Don't change five things at once. You won't know which one worked.

## When to escalate

- **A market-wide downturn** — talk to leadership about costs and focus.
- **A major client leaving** — tell the account owner straight away.
- **A legal or compliance issue** — talk to your compliance lead.
- **Predictive shows the trend continuing** for 8 weeks or more — this is a strategy conversation.

## Pro tips

- **Know your normal.** Without your usual fill rate, time to fill and conversion rates, you can't spot a drop.
- **Don't react to one bad week.**
- **Ask your team.** They often feel a drop before the data shows it.
- **Fix one thing at a time.**
- **Write down what happened.** Next time, you'll know where to look.

## Checklist

- [ ] You've confirmed the drop is real, using the trend
- [ ] You've found the stage where it happens
- [ ] You've run Requirement Check on stuck jobs
- [ ] You've checked your sources
- [ ] You've checked the numbers by recruiter
- [ ] You've made one fix and waited two weeks before judging it

## Features used in this chapter

| # | Feature | Where | Step |
|---|---------|-------|------|
| 1 | KPIs and funnel | Analytics → KPIs | Steps 1, 2 and 5 |
| 2 | Recruitment Funnel, Stage Velocity | Analytics → Pipeline | Step 2, cause 4 |
| 3 | Requirement Check | AI Workbench → Requirement Check | Step 3 |
| 4 | Job health | Jobs → Health | Step 3 |
| 5 | Source Effectiveness, market view | Analytics → Reports, Find Talent → Market | Step 4 |
| 6 | Pay benchmarking | Offers → Pay | Cause 2 |
| 7 | Location Intel, Predictive | AI Workbench → Location Intel, Analytics → Predictive | Cause 6 |

## Next chapter

[[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Chapter 89 — Stop candidates from going quiet]]

## References

- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[01 How-To Documents/recruiter/19-manage-your-live-jobs|Chapter 19 — Manage your live jobs]]
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/26-rediscover-past-candidates|Chapter 26 — Rediscover past candidates]]
- [[01 How-To Documents/recruiter/27-build-a-talent-pool|Chapter 27 — Build a talent pool]]
- [[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/53-get-the-pay-right|Chapter 53 — Get the pay right]]
- [[01 How-To Documents/recruiter/69-read-your-analytics|Chapter 69 — Read your analytics]]
- [[01 How-To Documents/recruiter/70-run-reports-and-track-kpis|Chapter 70 — Run reports and track KPIs]]
- [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]
- [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]
- [[01 How-To Documents/recruiter/82-run-marketing-campaigns|Chapter 82 — Run marketing campaigns]]
- [[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Chapter 89 — Stop candidates from going quiet]]
- [[01 How-To Documents/recruiter/90-win-back-an-unhappy-client|Chapter 90 — Win back an unhappy client]]
