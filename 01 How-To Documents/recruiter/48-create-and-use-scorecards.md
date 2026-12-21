---
title: "Chapter 48 — Create and use scorecards"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, scorecards, evaluation, criteria, analytics]
status: active
user-types: [recruiter]
part: "Part 7 — Submit and interview"
plan-chapter: 48
dashboard-path: /dashboard/recruiter/scorecards
---

# Chapter 48 — Create and use scorecards

Scorecards make every interviewer score on the same criteria. Without them, everyone hires "people like me", and you can't defend a shortlist. This chapter covers building a scorecard with weighted criteria, collecting evaluations from your team, and reading the results.

## Where it lives

In the side menu, open **Interview → Scorecards**: [https://www.sebenzahub.co.za/dashboard/recruiter/scorecards](https://www.sebenzahub.co.za/dashboard/recruiter/scorecards).

At the top are four figures: **Total Scorecards**, **Total Evaluations**, **Avg. Overall Score** and **Completion Rate**.

| Tab | What it's for |
|---|---|
| **Overview** | Every scorecard, with its actions |
| **Responses** | Every evaluation submitted |
| **Analytics** | Charts of scores and recommendations |
| **Calibration** | How consistently your team scores (Chapter 49) |
| **Insights** | What drives your recommendations, and unusual scores |
| **Bias** | Bias patterns in your team's scoring (Chapter 49) |
| **Predictive** | Which scorecards work best, and panel make-up |
| **Live Cal.** | Benchmark yourself against the team (Chapter 49) |
| **360° Intel** | Scores against what happened next (Chapter 49) |
| **Templates** | Ready-made scorecards by role |

> [!screenshot] Screenshot needed: Scorecards Overview
> **Screen:** /dashboard/recruiter/scorecards
> **Show:** The Scorecards page on **Overview**: the four stat cards, the tab strip from Overview to Templates, the **Templates** and **Create Scorecard** buttons, and a few demo scorecard cards.
> **Highlight:** The **Create Scorecard** button.
> **Data:** demo data only

## Step 1 — Start from a template

The fastest way to build a scorecard is to copy one.

1. Click **Templates** (top right) or open the **Templates** tab.
2. Search, or click a category such as Engineering, Sales, Support, Leadership, Finance or Healthcare.
3. Each template card lists its criteria and their weights. Click **Use Template**.

The scorecard form opens filled in. Change anything you like, then save.

**AI Template Builder** drafts criteria for a role name you've typed in the form.

![[r-ch18-scorecard-template-editor.png]]

> [!screenshot] Screenshot needed: Scorecard templates (r-ch18-scorecard-template-editor.png)
> **Screen:** /dashboard/recruiter/scorecards?tab=templates
> **Show:** The Scorecards page on the **Templates** tab with the search, the category badges, and template cards listing each criterion with its weight and a **Use Template** button.
> **Highlight:** One template's criteria list.
> **Data:** demo data only

## Step 2 — Build or edit a scorecard

Click **Create Scorecard**. Fill in:

- **Name** — for example, "Senior Developer Interview".
- **Status**
- **Description** — what this scorecard evaluates.
- **Assign to Job (optional)**
- **Criteria** — each with a name, a weight and a description. Click **Add Criterion** for more. The weights should add up to 100%. If they don't, the form shows **Not 100%**.

Stuck for criteria? Type the name, then click **AI Suggest Criteria**.

Click **Create Scorecard** (or **Save Changes** when editing).

Use 5 to 8 criteria per scorecard. Fewer misses things. More and interviewers stop reading them.

> [!screenshot] Screenshot needed: Create Scorecard dialog
> **Screen:** /dashboard/recruiter/scorecards → Create Scorecard
> **Show:** The **Create Scorecard** dialog with Name, Status, Description and Assign to Job filled, five criteria with weights adding to 100%, and the **AI Suggest Criteria** and **Add Criterion** buttons.
> **Highlight:** The weights column.
> **Data:** demo data only

### Manage your scorecards

On **Overview**, each scorecard card has **Edit**, **Duplicate**, **Evaluate**, **View Responses** and **Details & Stats**. From its menu you can **Archive** it (and **Restore** it later). Filter by status or job, and sort by newest, oldest, name or most criteria.

## Step 3 — Collect evaluations

Each interviewer scores the candidate on the scorecard.

1. On the scorecard's card, click **Evaluate**.
2. Enter the **Application** ID of the candidate you're scoring.
3. For each criterion, pick a score from 1 to 5. Hover a number to see what it means: **Poor**, **Below Average**, **Average**, **Good** or **Excellent**. Add evidence or observations for the criterion.
4. Pick the **Overall Recommendation**: **Strong Yes**, **Yes**, **No** or **Strong No**.
5. Add **Additional Notes** if you want.
6. Check the **Weighted Score** out of 5.0, then click **Submit Evaluation**.

Ask every interviewer on the panel to submit their own. Calibration and bias checks only work with more than one evaluator per candidate.

> [!screenshot] Screenshot needed: Submit an evaluation
> **Screen:** /dashboard/recruiter/scorecards → a scorecard → Evaluate
> **Show:** The evaluation dialog with each criterion scored 1 to 5 (one showing its "Good" label), a comment on one criterion, the Overall Recommendation set to Yes, and the Weighted Score out of 5.0.
> **Highlight:** The Weighted Score.
> **Data:** demo data only

## Step 4 — Read the responses

Open the **Responses** tab. Each evaluation shows its scorecard, the scores per criterion, the recommendation and the notes. Where several people scored the same candidate, it shows **Consensus Reached** or **Split Decision**.

Filter by scorecard, recommendation, evaluator or score range (**High (4-5)**, **Mid (2.5-4)**, **Low (0-2.5)**), and sort by date or score. Click **Export CSV** to download the list.

> [!screenshot] Screenshot needed: Scorecard Responses tab
> **Screen:** /dashboard/recruiter/scorecards?tab=responses
> **Show:** The **Responses** tab with the filter row, the **Export CSV** button, and a few demo evaluations, one marked "Split Decision".
> **Highlight:** The "Split Decision" badge.
> **Data:** demo data only

## Step 5 — Read the results

### Analytics

Charts of **Score Distribution**, **Recommendation Breakdown**, **Criteria Performance** (average and spread per criterion), **Average Scores Over Time**, **Recommendation Trends** and **Scorecard Comparison**. **Most Differentiating** names the criterion that best separates candidates.

### Insights

- **Decision Drivers** — which criteria most influence your recommendations, comparing accepted and rejected averages.
- **Scoring Anomalies** — unusual scoring patterns that may mean bias or errors.
- Completeness, comment rate, notes provided, and the overall tone of evaluators' notes.

### Predictive

How well each scorecard separates candidates (**Effectiveness**), evaluator scoring profiles for building a balanced panel (**Panel Optimization**), a quality-of-hire score, and a **Forecast**. It needs at least 5 evaluations.

> [!screenshot] Screenshot needed: Scorecard Analytics tab
> **Screen:** /dashboard/recruiter/scorecards?tab=analytics
> **Show:** The **Analytics** tab with Total Responses, Evaluators, Top Criterion and Most Differentiating at the top, and the Score Distribution and Criteria Performance charts.
> **Highlight:** The Most Differentiating figure.
> **Data:** demo data only

## Scorecards and interview feedback

The scorecard each interviewer writes in **Scheduling** after an interview (**Write my scorecard**: Technical, Communication and Culture fit) is the record of that interview ([[01 How-To Documents/recruiter/43-schedule-interviews|Chapter 43 — Schedule interviews]]). The **Scorecards** page is where you build role-specific scorecards with your own criteria and weights, and read your team's evaluations across roles.

## Pro tips

- **One scorecard per role family.** Every interviewer for that role scores on the same criteria.
- **Weight the must-haves.** Flat weights treat a nice-to-have like a deal-breaker.
- **Write evidence, not adjectives.** "Explained the database design clearly" beats "good".
- **Get two evaluators per candidate.** One view can't be checked for bias.
- **Archive, don't delete.** Old evaluations keep their meaning.

## Checklist

- [ ] You've created a scorecard from a template
- [ ] Its weights add up to 100%
- [ ] It has 5 to 8 criteria
- [ ] Your panel submits an evaluation for each candidate
- [ ] You've read the **Responses** tab for split decisions
- [ ] You check **Insights** for scoring anomalies

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Scorecard templates and AI Template Builder | Scorecards → Templates |
| 2 | Create and edit a scorecard, AI Suggest Criteria | Scorecards → Create Scorecard |
| 3 | Submit an evaluation | Scorecards → Overview → Evaluate |
| 4 | Responses and Export CSV | Scorecards → Responses |
| 5 | Analytics, Insights and Predictive | Scorecards → Analytics, Insights, Predictive |

## Next chapter

[[01 How-To Documents/recruiter/49-calibrate-scorecards-and-check-for-bias|Chapter 49 — Calibrate scorecards and check for bias]]

## References

- [[02-concepts/application-lifecycle]] — Where evaluation sits in the full flow
- [[01 How-To Documents/recruiter/43-schedule-interviews|Chapter 43 — Schedule interviews]]
- [[01 How-To Documents/recruiter/45-run-an-interview-and-debrief|Chapter 45 — Run an interview and debrief]]
- [[01 How-To Documents/recruiter/49-calibrate-scorecards-and-check-for-bias|Chapter 49 — Calibrate scorecards and check for bias]]
