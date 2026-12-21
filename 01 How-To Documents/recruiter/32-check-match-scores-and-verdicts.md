---
title: "Chapter 32 — Check match scores and verdicts"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, screening, verdicts, match-score, ai]
status: active
user-types: [recruiter]
part: "Part 6 — Screen and evaluate"
plan-chapter: 32
dashboard-path: /dashboard/recruiter/applications
---

# Chapter 32 — Check match scores and verdicts

Sebenza Hub gives every application two signals. The **AI match** is a quick similarity score. The **verdict check** reads the application against the job's requirement checklist, line by line. This chapter explains what each one means and how to run a verdict check, so you know which number to trust and when.

The short version: the match score is a guide, **the verdict is what counts**, and the final decision is always yours.

## Where it lives

- **Applications → Verdicts** shows the verdict check for each job: [https://www.sebenzahub.co.za/dashboard/recruiter/applications?tab=verdicts](https://www.sebenzahub.co.za/dashboard/recruiter/applications?tab=verdicts)
- Open any application and go to its **Match** tab to see that person's AI match and verdict.

## 1. What the match score means

Open an application and click the **Match** tab. The **AI match** card shows:

- **The score** as a percentage, with a label beside it.
- **Why this score** — a short explanation, when one is available.
- **Skills chips** — the skills that matched, and the ones that are missing.

The score is a match of the candidate's CV against the job description: skills, seniority, location and salary band. It's a **similarity**, not a verdict.

| Score | Label |
|---|---|
| 90% and up | **Excellent Match** |
| 80 to 89% | **Strong Match** |
| 60 to 79% | **Good Match** |
| 40 to 59% | **Fair Match** |
| Under 40% | **Weak Match** |
| No score | **Not scored** (the CV hasn't been matched yet) |

> [!screenshot] Screenshot needed: AI match card
> **Screen:** /dashboard/recruiter/applications → an open application → Match
> **Show:** The **AI match** card with a percentage, its label (for example **Strong Match**), the **Why this score** text and the matched and missing skills chips, with the **Verdict check** card below it
> **Highlight:** The score and its label
> **Data:** demo data only

## 2. What the verdict says

Below the AI match sits the **Verdict check** card. It judges the application against each item on the job's requirement checklist.

- **The pill on top** shows the verdict score and how many requirements were met, for example "72% · 5/7 met".
- **"must-have not met"** appears in red when a must-have requirement isn't met. Read these first.
- **"must-haves not shown on CV"** means the CV simply doesn't mention a must-have. That's a question to ask, not a no.

Each requirement line has a word beside it, often with a quote from the CV as evidence:

| Word | What it means |
|---|---|
| **Met** | The CV shows it |
| **Partly** | The CV shows some of it |
| **Not met** | The CV contradicts it |
| **Not shown on CV** | The CV doesn't mention it |
| **Could not judge** | There wasn't enough to decide |
| **Disputed — check it** | Two readings disagreed, so the line is left out of the score. Check it yourself |

Under the verdict, **Rate it** lets you mark the verdict **Agree**, **Too high** or **Too low**. Your ratings help make future verdicts more accurate.

### When there's no verdict

| You see | What it means |
|---|---|
| **Not judged yet** | The check hasn't run on this job yet. Click **Run the verdict check for** the job |
| **Not enough data to judge this pair** | The CV has too little in it to judge |
| **Nothing the check can judge** | There's no CV on file, or nothing to read |
| **No requirement checklist** | The job doesn't list clear requirements to judge against. Tighten the job description (Chapter 18) |

### Out-of-date verdicts

A verdict reads **out of date** when something has changed since it was judged:

- the candidate's CV has changed,
- the job's requirement checklist has changed, or
- the verdict was judged by an earlier version of the check.

Run the verdict check again to bring it up to date. Do this every time you change a job's requirements.

## 3. Run a verdict check for a job

The verdict check runs **one job at a time**.

1. Open **Applications** and click **Verdict check…** in the band at the top. (You can also start it from the **Verdicts** tab.)
2. The sheet asks **Run the verdict check for** the job? Pick the job in the **Job** list. Each option says how many applications need a run.
3. Read the coverage line: how many verdicts are current, out of date and not yet judged.
4. Under **Who to judge**, choose:
   - **Only the not yet judged** — judges only applicants with no verdict yet, or
   - **Everyone who needs a run** — judges new applicants and re-judges the out-of-date ones.
5. Click **Run the check**.

The check runs in the background. You can close the sheet and keep working. Each row's pill fills in as it's judged, the button shows progress (for example "Verdict check 12/40"), and a message tells you when it's done. Current verdicts are reused at no cost.

The first time you use it, you're asked for AI consent. A run may use AI credits (Chapter 4).

![[r-ch17-ai-candidate-screening-shortlist.png]]

> [!screenshot] Screenshot needed: Applications verdicts (r-ch17-ai-candidate-screening-shortlist.png)
> **Screen:** /dashboard/recruiter/applications?tab=verdicts
> **Show:** The Applications page on the **Verdicts** tab: each job's counts (Judged, current · Out of date · Not judged · Not enough data · Last run), the **Run the verdict check** sheet open with **Who to judge**, and rows showing the verdict pill with the AI match beside it
> **Highlight:** The **Verdict check…** button and an "Out of date" count
> **Data:** demo data only

### Run it for one application

Open the application and click **Verdict check** in its actions, then choose **Just this application**. It judges only this candidate. A current verdict is reused, and that run is not charged.

## 4. Other AI signals

These tools give you extra context. Treat them as supporting evidence, never as the decision.

- **Screening roles** rank candidates against your own criteria, one at a time, in bulk, or with four AI agents (Chapter 20).
- **AI Workbench → AI Intelligence** gives an AI summary of a candidate, with key risks and recommended next steps (Chapter 72).
- **AI Workbench → Predictive Hiring** estimates how likely a candidate is to succeed and stay (Chapter 71).
- **AI Workbench → Location Intel** looks at commute and location in the South African market (Chapter 73).

![[r-ch17-predictive-hiring-risk-score.png]]

> [!screenshot] Screenshot needed: Predictive Hiring results (r-ch17-predictive-hiring-risk-score.png)
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=predictive-hiring
> **Show:** AI Workbench on the **Predictive Hiring** tab, its **Results** sub-tab open after a prediction: the verdict heading and the Multi-Dimensional Analysis card.
> **Highlight:** The verdict and the **Retention** sub-tab in the strip.
> **Data:** demo data only

## Pro tips

- **Read the must-haves first.** One red "must-have not met" matters more than a high match score.
- **"Not shown on CV" is a question.** Ask the candidate before you rule them out.
- **Re-run after every requirement change.** Old verdicts judge against the old checklist.
- **Read AI outputs, don't obey them.** AI can be unfair to unusual careers, gaps and under-represented groups. POPIA (section 71) says a decision about a person can't rest on an automated score alone.
- **Rate the verdicts.** **Agree**, **Too high** or **Too low** takes a second and makes the check better for your firm.

## Checklist

- [ ] You know the difference between the AI match and the verdict
- [ ] You've read a verdict line by line on an application's **Match** tab
- [ ] You've run the verdict check on a live job
- [ ] You re-run the check after you change a job's requirements
- [ ] You've rated at least one verdict

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | AI match score and skills | Application → Match |
| 2 | Verdict check, line by line | Application → Match |
| 3 | Verdicts per job | Applications → Verdicts |
| 4 | Run the verdict check | Applications → Verdict check… |
| 5 | Rate a verdict | Application → Match → Rate it |
| 6 | AI Intelligence, Predictive Hiring, Location Intel | AI Workbench |

## Next chapter

[[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]

## References

- [[02-concepts/ai-features]] — AI screening capabilities
- [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Chapter 31 — Work your applications inbox]]
- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]
- [[01 How-To Documents/recruiter/72-use-the-ai-workbench-every-day|Chapter 72 — Use the AI Workbench every day]]
- [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
