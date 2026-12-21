---
title: "Chapter 49 — Calibrate scorecards and check for bias"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, scorecards, calibration, bias, fairness, interview-intelligence]
status: active
user-types: [recruiter]
part: "Part 7 — Submit and interview"
plan-chapter: 49
dashboard-path: /dashboard/recruiter/scorecards
---

# Chapter 49 — Calibrate scorecards and check for bias

A scorecard is only fair if your interviewers use it the same way. One person's 4 can be another's 3. This chapter covers four tabs on the Scorecards page that check this for you: **Calibration** (how consistently your team scores), **Bias** (patterns that suggest bias), **Live Cal.** (benchmark yourself against the team) and **360° Intel** (scores against what happened next).

All four read the evaluations your team has submitted ([[01 How-To Documents/recruiter/48-create-and-use-scorecards|Chapter 48 — Create and use scorecards]]). They need data from more than one evaluator, ideally scoring the same candidates.

## Where it lives

In the side menu, open **Interview → Scorecards**, then pick the tab: [https://www.sebenzahub.co.za/dashboard/recruiter/scorecards](https://www.sebenzahub.co.za/dashboard/recruiter/scorecards).

| Tab | Address |
|---|---|
| **Calibration** | https://www.sebenzahub.co.za/dashboard/recruiter/scorecards?tab=calibration |
| **Bias** | https://www.sebenzahub.co.za/dashboard/recruiter/scorecards?tab=bias_detector |
| **Live Cal.** | https://www.sebenzahub.co.za/dashboard/recruiter/scorecards?tab=live_calibration |
| **360° Intel** | https://www.sebenzahub.co.za/dashboard/recruiter/scorecards?tab=interview_intel |

## Calibration: is the team scoring the same way?

Open **Calibration**. With no evaluations from several evaluators yet, it says calibration requires evaluation data.

What you see:

- **Inter-Rater Reliability** — how often evaluators agree when they score the same candidates, as a percentage, rated **Excellent**, **Good**, **Fair**, **Poor** or **Very Poor**.
- **Active Evaluators**
- **Halo Effect Alerts** — evaluators who score every criterion nearly the same. That suggests a general impression rather than judging each criterion.
- **The evaluator table** — each evaluator's evaluations, average score, consistency, **Leniency** (**Lenient**, **Balanced** or **Strict**), **Halo Risk**, comment rate and recommendations.
- **Leniency / Severity Index** — a chart of how each evaluator's average compares to the organisation's average.
- **Evaluator Pair Agreement** — for pairs who scored the same candidates: how many they shared, how often they agreed, and the average difference.
- **Calibration Recommendations** — what to do, for example run a calibration session or add clearer descriptions for each score level.

> [!screenshot] Screenshot needed: Scorecards Calibration tab
> **Screen:** /dashboard/recruiter/scorecards?tab=calibration
> **Show:** The **Calibration** tab with the Inter-Rater Reliability card (a percentage and its rating), Active Evaluators, Halo Effect Alerts, the evaluator table with the Leniency column, and the Leniency / Severity Index chart.
> **Highlight:** The Inter-Rater Reliability percentage.
> **Data:** demo data only

### What to do with it

- **Low agreement?** Run a calibration session. Everyone scores the same candidate on their own, then you compare and talk through the differences.
- **A lenient or strict evaluator?** Talk it through. A gap is a conversation, not a mark against them.
- **Halo risk?** Make sure each score level on each criterion has a clear description, so people judge each criterion on its own.

## Bias: patterns in how your team scores

Open **Bias**. It needs at least 3 evaluations. It looks for patterns in your team's scores, such as anchoring (the first score pulls the rest), drift over time, central tendency (everything scored 3), the contrast effect, and halo and horn effects.

At the top:

- **Fairness Score** — from "Excellent - minimal bias detected" to "Needs attention - significant bias patterns".
- **Bias Alerts**, **Score-Rec Mismatches** and **Blind Spots Found**.

Four inner tabs:

| Tab | What it shows |
|---|---|
| **Alerts** | Each bias pattern found, with its **Evidence** and a **Fix**. Filter by evaluator |
| **Patterns** | Score consistency by evaluator, score-recommendation misalignments (where the scores contradict the recommendation), and whether scores drop later in a session (fatigue) |
| **Temporal** | Whether evaluators are harsher or more lenient at certain times of day, or on certain days of the week |
| **Blind Spots** | Criteria where evaluators disagree a lot |

Below the tabs are recommendations, such as **Randomize Criteria Order**, **Add Behavioral Anchors**, **Use Absolute Standards** or **Schedule Calibration Session**.

> [!screenshot] Screenshot needed: Scorecards Bias tab
> **Screen:** /dashboard/recruiter/scorecards?tab=bias_detector
> **Show:** The **Bias** tab with the Fairness Score, the Bias Alerts, Score-Rec Mismatches and Blind Spots Found figures, and the **Alerts** inner tab with one demo alert showing its Evidence and Fix.
> **Highlight:** The alert's **Fix** line.
> **Data:** demo data only

## Live Cal.: benchmark yourself against the team

Open **Live Cal.** (it needs evaluations from several evaluators). You see:

- **Team Calibration**, **Inter-Rater Reliability**, **Rec. Alignment** and **Needs Calibration**.
- **Evaluator Calibration Leaderboard** — each evaluator's calibration score, drift, halo spread, comments and status (**Calibrated** or **Needs Cal.**).
- **Biggest Scoring Disagreements** — the candidates where evaluators disagree most. These are ideal for a calibration discussion.
- **Calibration Action Plan** — what to do next.

### Run a benchmark

1. Under **Calibration Tools**, click **Benchmark Scoring** (or **Start Benchmark Session** in the action plan).
2. Pick a scorecard under **Select Scorecard**.
3. Enter the ID of an application that others have already scored.
4. Score each criterion from 1 to 5 and pick your recommendation, without looking at the team's scores.
5. Click **Reveal & Compare**. You see your scores against the team average for each criterion, your **Alignment with team**, and your recommendation next to theirs.

Click **Try Again** to score again, or **Done** to close.

> [!screenshot] Screenshot needed: Benchmark Calibration dialog
> **Screen:** /dashboard/recruiter/scorecards?tab=live_calibration → Benchmark Scoring → Reveal & Compare
> **Show:** The **Benchmark Calibration** dialog after Reveal & Compare: "Alignment with team", your average against the team average, the per-criterion chart of Your Score against Team Average, and the Recommendation Comparison.
> **Highlight:** The Alignment with team figure.
> **Data:** demo data only

## 360° Intel: scores against what happened next

Open **360° Intel** (**Interview Intelligence**). It joins your scorecard evaluations to your candidates' progress and interviews. At the top: **Candidates**, **Evaluations**, **Panel Reviewed**, **Interviewed**, **With Feedback** and **Pass Rate**.

Four inner tabs:

| Tab | What it shows |
|---|---|
| **Pipeline Intel** | Average score by pipeline stage, and where candidates end up for each recommendation |
| **Candidate Journey** | Each candidate's scorecard, interview and feedback together, with flags such as "Single evaluator only — recommend panel review" or a misalignment between scorecard and interview |
| **Correlations** | Whether scorecard scores line up with interview feedback |
| **Velocity** | Average days from application to a finished evaluation: 3 days or less is fast, more than 7 is slow |

It also warns about low panel coverage, and when almost everyone (or almost no one) gets a positive recommendation.

> [!screenshot] Screenshot needed: Scorecards 360° Intel tab
> **Screen:** /dashboard/recruiter/scorecards?tab=interview_intel
> **Show:** The **360° Intel** tab with the six summary figures (Candidates, Evaluations, Panel Reviewed, Interviewed, With Feedback, Pass Rate) and the **Pipeline Intel** inner tab's "Average Score by Pipeline Stage" chart.
> **Highlight:** The Pass Rate figure.
> **Data:** demo data only

## A simple calibration routine

1. **Monthly:** open **Calibration** and check Inter-Rater Reliability and the Leniency column.
2. **Pick one candidate** from **Live Cal. → Biggest Scoring Disagreements**.
3. **Everyone runs a benchmark** on that candidate, then you meet for 20 minutes to talk through the gaps.
4. **Fix the scorecard** where people read a criterion differently: sharper descriptions, clearer anchors.
5. **Check Bias** for alerts, and act on its fixes.

## Pro tips

- **Two evaluators per candidate.** None of these tabs can help with one view.
- **Calibrate before a big hiring push,** not after.
- **A gap is a conversation, not a correction.** Never adjust someone's scores for them.
- **These are patterns, not proof.** A bias alert is a reason to look closer, not a finding against a person.
- **A person decides.** These tabs help you check your process. They never decide on a candidate.

## Checklist

- [ ] At least two evaluators score each shortlisted candidate
- [ ] You've checked Inter-Rater Reliability on **Calibration**
- [ ] You've looked at the **Bias** alerts and their fixes
- [ ] Each interviewer has run a benchmark on **Live Cal.**
- [ ] You've checked **360° Intel** for single-evaluator candidates
- [ ] You run a calibration session at least monthly

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Inter-rater reliability, leniency, halo, pair agreement | Scorecards → Calibration |
| 2 | Fairness score, bias alerts, patterns, blind spots | Scorecards → Bias |
| 3 | Calibration leaderboard and Benchmark Scoring | Scorecards → Live Cal. |
| 4 | Pipeline intel, candidate journey, correlations, velocity | Scorecards → 360° Intel |

## Next chapter

[[01 How-To Documents/recruiter/50-create-and-send-an-offer|Chapter 50 — Create and send an offer]]

## References

- [[02-concepts/compliance]] — Fair, consistent hiring decisions
- [[01 How-To Documents/recruiter/45-run-an-interview-and-debrief|Chapter 45 — Run an interview and debrief]]
- [[01 How-To Documents/recruiter/48-create-and-use-scorecards|Chapter 48 — Create and use scorecards]]
- [[01 How-To Documents/recruiter/50-create-and-send-an-offer|Chapter 50 — Create and send an offer]]
