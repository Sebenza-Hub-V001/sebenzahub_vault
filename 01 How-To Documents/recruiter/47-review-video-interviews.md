---
title: "Chapter 47 — Review video interviews"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, video-interviews, video-analysis, ai-analysis, rankings, bias, popia]
status: active
user-types: [recruiter]
part: "Part 7 — Submit and interview"
plan-chapter: 47
dashboard-path: /dashboard/recruiter/video-interviews
---

# Chapter 47 — Review video interviews

The recordings are in. This chapter covers evaluating each interview with your team, reading the AI video analysis, spotting patterns on the Intelligence tab, and using Rankings to decide who to look at first. The golden rule: AI helps you sort, it never decides.

## Where it lives

Open **Video Interviews** in the side menu (Interview): [https://www.sebenzahub.co.za/dashboard/recruiter/video-interviews](https://www.sebenzahub.co.za/dashboard/recruiter/video-interviews).

| Tab | What it's for |
|---|---|
| **Interviews** | Open an interview to watch and evaluate it |
| **Scorecards** | Evaluation scorecards with weighted criteria |
| **Intelligence** | Patterns across all your video interviews |
| **Rankings** | Completed interviews ranked by their evaluations |
| **Video Analysis** | AI analysis of an interview transcript |

The old Video Analysis page now opens on the **Video Analysis** tab.

## Step 1 — Evaluate an interview

Open an interview from the **Interviews** tab. Each interview has **Overview**, **AI Analysis**, **Evaluations**, **Notes** and **Collaboration** views.

1. Watch the answers. Each answer is recorded separately, so you can jump straight to one.
2. Share the interview with team members so they can evaluate it too.
3. Each evaluator clicks **Evaluate**, gives an overall score and a recommendation (**Strong Yes**, **Yes**, **Maybe**, **No** or **Strong No**), and notes strengths and concerns.
4. Use **Create Highlight Clip** to mark key moments in the recording.

To score against set criteria, create a weighted rubric on the **Scorecards** tab (**New Scorecard**).

> [!screenshot] Screenshot needed: Evaluate a video interview
> **Screen:** /dashboard/recruiter/video-interviews → Interviews → an interview → Evaluations
> **Show:** A completed demo interview open on **Evaluations**, with the **Evaluate** button, one submitted evaluation (overall score, recommendation, strengths and concerns) and the **Create Highlight Clip** action.
> **Highlight:** The **Evaluate** button.
> **Data:** demo data only

## Step 2 — Read the AI video analysis

Open **Video Interviews → Video Analysis**. It needs your AI consent.

1. Paste the **Interview Transcript**.
2. Add the candidate's name, the role and the interview type.
3. Optionally add the job description, your own observation notes, and a team description (which turns on **Team Fit**).
4. Click **Full Deep Analysis** or **Quick Analysis**.

The AI reads the transcript and reports on it. Its tabs:

| Tab | What it covers |
|---|---|
| **Overview** | The overall picture |
| **Behavioral** | Behavioural examples, such as STAR-format answers |
| **Communication** | Clarity and structure of answers |
| **Sentiment** | How the tone changes through the interview |
| **Follow-Up** | Suggested follow-up questions for the next round |
| **Recommend** | A hiring recommendation |
| **Compare** | Candidates side by side |
| **DEI Audit** | Checks the interview for fairness |
| **Interviewer** | How effective the interviewer was |
| **Outlook** | A view on likely performance |
| **Authenticity** | Conflicting statements, and claims worth verifying |
| **Team Fit** | How the candidate may fit the team |
| **Coaching** | Feedback you can share with the candidate |

AI analysis uses your AI consent and credits.

![[r-ch19-sentiment-timeline-chart.png]]

> [!screenshot] Screenshot needed: Sentiment timeline (r-ch19-sentiment-timeline-chart.png)
> **Screen:** /dashboard/recruiter/video-interviews?tab=analysis → Sentiment
> **Show:** The Video Analysis tab after a Full Deep Analysis, on its **Sentiment** sub-tab, with the tone chart across the interview.
> **Highlight:** The sentiment chart.
> **Data:** demo data only

### How to read it

The AI is **good at**:

- Spotting answers that didn't answer the question.
- Comparing clarity across a large group.
- Suggesting follow-up questions.

The AI is **bad at**:

- Judging whether a technical answer is correct.
- Judging intelligence or capability.
- Candidates whose first language isn't English.

### The bias warning

Video and speech analysis is one of the most biased areas of recruitment AI. It tends to score lower for:

- People speaking in their second or third language.
- Strong regional accents.
- Disabilities that affect speech.
- Older candidates.

**Use AI video analysis only to sort, never to decide.** If you're about to reject someone mainly because of a low AI score, **stop and watch the video yourself**. Under POPIA (section 71), a decision about a person can't rest on an automated result alone.

![[r-ch19-bias-audit-overlay.png]]

> [!screenshot] Screenshot needed: DEI Audit (r-ch19-bias-audit-overlay.png)
> **Screen:** /dashboard/recruiter/video-interviews?tab=analysis → DEI Audit
> **Show:** The Video Analysis tab on its **DEI Audit** sub-tab, with the fairness findings for the interview.
> **Highlight:** The **DEI Audit** sub-tab.
> **Data:** demo data only

## Step 3 — Spot patterns on Intelligence

Open the **Intelligence** tab (**Interview Intelligence**). It looks across all your video interviews:

| Card | What it shows |
|---|---|
| **Interview Conversion Funnel** | How many were created, invites sent, started, completed, evaluated, and scored 4 or more |
| **Evaluator Calibration** | How consistently each evaluator scores. It needs two or more evaluations per evaluator |
| **Candidate Experience** | Completion and drop-off rates, average time to complete, and how many are awaiting a response, never invited or expired |
| **Bias Detection** | Score spread by interview type. High variance is a sign to review for scoring inconsistencies |
| **Interview Activity Patterns** | When interviews are most often created and perform best |

Click **STAR Builder** to generate behavioural questions for a competency, with Situation, Task, Action and Result prompts and follow-ups you can copy.

> [!screenshot] Screenshot needed: Video Interviews Intelligence tab
> **Screen:** /dashboard/recruiter/video-interviews?tab=intelligence
> **Show:** The **Intelligence** tab with the Interview Conversion Funnel, Evaluator Calibration and Candidate Experience cards, and the **STAR Builder** button.
> **Highlight:** The conversion funnel.
> **Data:** demo data only

## Step 4 — Use Rankings to decide who to watch first

Open the **Rankings** tab (**Smart Candidate Rankings**). It ranks completed interviews by:

- **Eval score** (base weight 30%) — your evaluators' scores.
- **Speed** (base weight 15%) — how fast the candidate finished.
- **Consistency** (base weight 20%) — how closely evaluators agreed.

If speed or agreement is missing, that part is left out and the other weights are scaled to fit. Rankings are plain arithmetic, not AI. A candidate with no evaluator scores yet is not scored.

> [!screenshot] Screenshot needed: Video interview Rankings
> **Screen:** /dashboard/recruiter/video-interviews?tab=rankings
> **Show:** The **Rankings** tab with the explainer, the three weight badges (Eval score, Speed, Consistency), and a ranked list of demo candidates with their composite and eval scores, the top one marked "Top Candidate".
> **Highlight:** The weight badges.
> **Data:** demo data only

## Pro tips

- **Watch at 1.5x speed.** Fast enough to save time, slow enough to catch tone.
- **Read the analysis, then watch.** The analysis points you to moments; the video gives you tone.
- **Get two evaluators on every shortlist.** Rankings and calibration both need more than one view.
- **Share evaluations, not raw recordings,** with clients. Raw files are a privacy risk.
- **Always watch a low-scoring video before rejecting.** This is the most important habit in this chapter.

## Checklist

- [ ] You've asked a colleague to evaluate an interview
- [ ] You've run a Full Deep Analysis on a transcript
- [ ] You treat AI analysis as a sorting aid only
- [ ] You've watched at least one low-scoring video yourself
- [ ] You've checked the Intelligence tab for drop-offs
- [ ] You know what Rankings are made of

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Evaluations and highlight clips | Video Interviews → Interviews → an interview |
| 2 | Evaluation scorecards | Video Interviews → Scorecards |
| 3 | AI video analysis | Video Interviews → Video Analysis |
| 4 | Interview Intelligence and STAR Builder | Video Interviews → Intelligence |
| 5 | Smart Candidate Rankings | Video Interviews → Rankings |

## Next chapter

[[01 How-To Documents/recruiter/48-create-and-use-scorecards|Chapter 48 — Create and use scorecards]]

## References

- [[02-concepts/ai-features]] — AI capabilities and bias warnings
- [[02-concepts/compliance]] — POPIA and automated decisions
- [[01 How-To Documents/recruiter/46-run-video-interviews|Chapter 46 — Run video interviews]]
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/48-create-and-use-scorecards|Chapter 48 — Create and use scorecards]]
