---
title: "Chapter 32 — Check match scores and verdicts"
type: concept
created: 2026-12-21
updated: 2026-12-27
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

Applying doesn't fill in the score. It's worked out when you open the applicant in a comparison that's linked to the job (Chapter 34).

![[recruiter-32-01-match-tab.webp]]
*The Match tab on an application. 1: the AI match score, with its label on the right. 2: How the verdict is worked out.*

## 2. What the verdict says

Below the AI match sits the **Verdict check** card. It judges the application against each item on the job's requirement checklist.

- **The pill on top** shows the verdict score and how many requirements were met, for example "72% · 5/7 met".
- **"must-have not met"** appears in red when the CV shows the person doesn't have a must-have. Read these first. It holds the verdict at 40% or lower.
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

Under the verdict, **Rate it** lets you mark the verdict **Agree**, **Too high** or **Too low**. A rating doesn't change this score or any later score. Sebenza Hub counts the ratings to see how good the check is, and the applicant doesn't see yours.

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

The verdict check runs **one job at a time**. You must start it yourself. It doesn't run when a person applies. The job needs at least three requirements, with at least one must-have.

1. Open **Applications** and click **Verdict check…** in the band at the top. (You can also start it from the **Verdicts** tab.)
2. The sheet asks **Run the verdict check for** the job? Pick the job in the **Job** list. Each option says how many applications need a run.
3. Read the coverage line: how many verdicts are current, out of date and not yet judged.
4. Under **Who to judge**, choose:
   - **Only the not yet judged** — judges only applicants with no verdict yet, or
   - **Everyone who needs a run** — judges new applicants and re-judges the out-of-date ones.
5. Click **Run the check**.

The check runs in the background. You can close the sheet and keep working. Each row's pill fills in as it's judged, the button shows progress (for example "Verdict check 12/40"), and a message tells you when it's done. Current verdicts are reused at no cost.

The first time you use it, you're asked for AI consent. The check needs a paid plan, and one run on a job counts as one use of AI candidate matching, no matter how many applicants it judges (Chapter 4). If verdicts aren't switched on for your firm yet, the run says so and nobody is judged.

The firm owner can run the check on every job. On a colleague's job, **Run the check** stays grey for everyone else.

![[recruiter-32-02-verdicts-tab.webp]]
*The Verdicts tab. 1: Verdict check. 2: a job's counts, with Out of date on the right.*

![[recruiter-32-03-run-verdict-check.webp]]
*The Run the verdict check sheet. 1: Who to judge.*

### Run it for one application

Open the application and click **Verdict check** in its actions, then choose **Just this application**. It judges only this candidate. A current verdict is reused, and that run is not charged. This works on a colleague's job too.

## 4. Other AI signals

These tools give you extra context. Treat them as supporting evidence, never as the decision.

- **Screening roles** rank candidates against your own criteria, one at a time, in bulk, or with four AI agents (Chapter 20).
- **AI Workbench → AI Intelligence** gives an AI summary of a candidate, with key risks and recommended next steps (Chapter 72).
- **AI Workbench → Predictive Hiring** estimates how likely a candidate is to succeed and stay (Chapter 71).
- **AI Workbench → Location Intel** looks at commute and location in the South African market (Chapter 73).

![[recruiter-32-04-predictive-hiring.webp]]
*The Results tab after a prediction. 1: the verdict. Scroll the row of tabs sideways to reach Retention.*

## Pro tips

- **Read the must-haves first.** One red "must-have not met" matters more than a high match score.
- **"Not shown on CV" is a question.** Ask the candidate before you rule them out.
- **Re-run after every requirement change.** Old verdicts judge against the old checklist.
- **Read AI outputs, don't obey them.** AI can be unfair to unusual careers, gaps and under-represented groups. POPIA (section 71) says a decision about a person can't rest on an automated score alone.
- **Rate the verdicts.** **Agree**, **Too high** or **Too low** takes a second and shows Sebenza Hub how good the check is.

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
