---
title: "Chapter 31 — \"My fill rate is dropping\""
type: concept
created: 2026-04-09
updated: 2026-12-17
tags: [how-to, recruiter, troubleshooting, fill-rate, scenario, requirement-check, analytics]
status: draft
user-types: [recruiter]
---

# Chapter 31 — "My fill rate is dropping"

This is the most common alarm bell in agency recruitment. You look at your KPIs (Chapter 25) and your fill rate is down: not a disaster, but steadily for four to six weeks. The instinct is to panic and source harder. Don't. Find the cause first, then act.

## The 5-step diagnosis

Answer these questions in this order.

### Step 1 — Is the drop real or noise?

Open **Analytics → KPIs** and look at the trend, not one week.

- **One bad week** is noise. Don't react.
- **Three weeks of decline** is a signal. Keep going.
- **Seasons matter.** December and January are quiet in South Africa. Compare with the same time last year.
- **Small numbers mislead.** If you usually make 2 placements a month, making 1 isn't a crisis.

### Step 2 — Where in the funnel is the drop?

Open **Analytics → Pipeline**, or the **Funnel** tab on **KPIs**. Compare now with your usual numbers:

```
Stage                Usual    Now     Change
Applied → Screened    35%     35%     OK
Screened → Interview  40%     20%     ⚠️ HALVED
Interview → Offer     60%     55%     OK
Offer → Placed        85%     75%     slight drop
```

Here the drop is between screening and interview. That's where to look, not at sourcing or offers.

![[r-ch31-fill-rate-trend-diagnostic.png]]

### Step 3 — Check the stuck jobs

For each job that's open longer than your usual time to fill:

- Open **AI Workbench → Requirement Check**. It shows which requirements shrink the pool the most.
- Open **Jobs → Health** to see which jobs need attention.

Look for patterns across several jobs. If three jobs all lose most applicants at the same knock-out, that knock-out is the problem, not the sourcing.

![[r-ch31-requirement-restriction-flags.png]]

### Step 4 — Check your sources

On **Analytics**, check which sources brought placements last quarter and this quarter. If your top source has gone quiet, that may be the cause. **Find Talent → Market** (Chapter 14) shows what's happening in the market for the role, such as pay and competitor activity.

### Step 5 — Check by recruiter

Open **Analytics → KPIs → Team**. If everyone's fill rate is down, it's a process or market problem. If one recruiter is down, it's a coaching conversation.

## The 8 common causes

### 1. Screening is too tight

**Signs:** A big drop between screening and interview. Plenty of applicants, few move on.

**Fix:** Relax one knock-out on each stuck job. If quality holds, leave it relaxed.

### 2. The pay is below market

**Signs:** Candidates take interviews but decline offers. Decline reasons are "competing offer" or "pay".

**Fix:** Check the role on **Offers → Pay** (Chapter 20). If you're well below the market, talk to the client about pay. Don't keep submitting candidates to an offer that will fail.

### 3. A source has dried up

**Signs:** Fewer or weaker candidates from your usual source, across several jobs.

**Fix:** Widen your net: search your own database on Find Talent (Chapter 14), rediscover past candidates (Chapter 13), use your talent pools (Chapter 12) or run a marketing campaign (Chapter 30).

### 4. Time to fill has crept up

**Signs:** Time to fill has slowly grown, say from 28 to 40 days. Competitors snap up candidates first.

**Fix:** Check how long candidates sit in each stage on the Pipeline (Chapter 16). Anything that regularly takes four days or more at one stage is a process problem. Usual causes: slow client feedback, unclear next steps after interview and slow offer approvals.

### 5. One client's expectations have changed

**Signs:** One client's roles are harder to fill. Others are normal.

**Fix:** Have the honest conversation (Chapter 33). Don't just source harder.

### 6. The market has changed

**Signs:** All your roles in one sector, level or city are slow.

**Fix:** Confirm it with **AI Workbench → Location Intel** (Chapter 29), **Analytics → Predictive** (Chapter 25) and **Find Talent → Market**. Then widen your sectors, or give clients realistic timelines.

### 7. A recruiter is struggling

**Signs:** One recruiter's numbers have dropped. Their candidates get stuck more often.

**Fix:** Look at their pipeline together. Are they slow to reply? Are their scorecards thin? Are they holding candidates without moving them? Their data shows you what to coach.

### 8. Your job requirements are off

**Signs:** AI match scores look fine, but the candidates they surface don't get hired.

**Fix:** Check the requirements on your jobs. If they're wrong, matching looks for the wrong things. Fix them and match again.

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

## Features used in this chapter

| # | Feature | Where | Step |
|---|---------|-------|------|
| 1 | KPIs and funnel | Analytics → KPIs | Steps 1, 2 and 5 |
| 2 | Requirement Check | AI Workbench → Requirement Check | Step 3 |
| 3 | Job health | Jobs → Health | Step 3 |
| 4 | Market view | Find Talent → Market | Step 4 |
| 5 | Pay benchmarking | Offers → Pay | Cause 2 |

## Checklist

- [ ] You've confirmed the drop is real, using the trend
- [ ] You've found the stage where it happens
- [ ] You've run Requirement Check on stuck jobs
- [ ] You've checked your sources
- [ ] You've checked the numbers by recruiter
- [ ] You've made one fix and waited two weeks before judging it

## Next chapter

[[01 How-To Documents/recruiter/32-candidates-ghosting|Chapter 32 — "Candidates are ghosting between stages"]]

## References

- [[01 How-To Documents/recruiter/16-the-pipeline|Chapter 16 — The Pipeline]]
- [[01 How-To Documents/recruiter/25-reading-your-analytics|Chapter 25 — Reading your analytics]]
- [[01 How-To Documents/recruiter/26-diversity-panel-ai|Chapter 26 — The AI Workbench]]
- [[01 How-To Documents/recruiter/32-candidates-ghosting|Chapter 32 — Candidates ghosting]]
- [[01 How-To Documents/recruiter/33-client-unhappy-calibre|Chapter 33 — Client unhappy with calibre]]
