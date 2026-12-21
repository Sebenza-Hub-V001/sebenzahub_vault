---
title: "Chapter 20 — Set up screening for a job"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, screening, knockouts, screening-roles, screening-criteria, auto-screening-rules]
status: active
user-types: [recruiter]
part: "Part 4 — Jobs"
plan-chapter: 20
dashboard-path: /dashboard/recruiter/jobs?tab=screening
---

# Chapter 20 — Set up screening for a job

You created a job in [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18]]. Now you set up how its candidates get screened: the criteria that matter, how much each one counts, and how to read the results. Fifteen minutes here saves hours of reading CVs later.

This chapter covers three things:

- **Screening Roles** — your hiring criteria and weights for a role, which the AI uses to rank candidates.
- **Auto-screening rules** — simple rules on a job that act when someone applies.
- **Screening questions** — the yes/no questions on the job itself.

## Where it lives

| What | Where |
|---|---|
| **Screening Roles** | **Jobs → Screening**: [https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=screening](https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=screening) |
| **Auto-screening rules** | **Jobs → Postings**, a job's **More** menu → **Screening rules** |
| **Screening questions** | A job → **Edit** → **Apply** tab |

## Screening Roles

Open **Jobs → Screening**. The old Screening Roles page now opens here.

A screening role holds the criteria the AI ranks candidates against. Set one up per role, or per family of roles you fill often (for example "Senior backend developer" or "Graduate programme"). Then the whole team screens the same way, every time.

### Creating a screening role

1. Click **Create Screening Role**. The **Create a screening role** sheet opens.
2. Fill in the **Job title**, **Urgency**, **Description**, **Department** and **Location**.
3. Click **AI generate criteria** to have the AI suggest the criteria from the title and description. (It asks for AI consent the first time.)
4. Review and edit:
   - **Must-have skills** — at least one is required.
   - **Nice-to-have skills**.
   - **Knockouts** — hard requirements, separated by commas.
   - **Scoring weights** — how much each part counts: **Must-have skills**, **Nice-to-have skills**, **Experience relevance** and **Overall quality**. They must total 100%.
5. Click **Create role**.

Saving a role scores nobody and tells nobody. Nothing happens until you add candidates.

![[r-ch15-screening-roles-config.png]]

> [!screenshot] Screenshot needed: Create a screening role sheet (r-ch15-screening-roles-config.png)
> **Screen:** /dashboard/recruiter/jobs?tab=screening → Create Screening Role
> **Show:** The Create a screening role sheet with Job title, Urgency, Description, Department, Location, Must-have skills, Nice-to-have skills, Knockouts and the Scoring weights sliders totalling 100%
> **Highlight:** The AI generate criteria and Create role buttons
> **Data:** demo data only

### Screening candidates against the role

1. Open the role and add candidates: **Add Candidate** (by hand), **From Candidate Pool**, or drop up to 50 PDF or DOCX CVs on the drop zone.
2. Click **AI Screen** for one candidate, **Bulk AI Screen** for many, or **Multi-Agent Screen**, where four AI agents each look at a different side of the candidate.
3. Each candidate gets an **Overall Score**, with **AI Reasoning**, any **Flags**, and whether they were **Knocked Out**.

Scores fall into bands: **Excellent** (80 and up), **Good** (60 to 79), **Average** (40 to 59) and **Below** (under 40).

The role's tabs are **Candidates**, **Rankings**, **AI Insights** (recurring concerns across candidates) and **Activity** (a log of every screening action). From a candidate you can **Shortlist**, **Reject**, **Add to talent pool** or add a note.

![[r-ch15-criteria-generator-output.png]]

> [!screenshot] Screenshot needed: AI-generated criteria (r-ch15-criteria-generator-output.png)
> **Screen:** /dashboard/recruiter/jobs?tab=screening → Create Screening Role → AI generate criteria
> **Show:** The Create a screening role sheet after AI generate criteria has filled in the must-have skills, nice-to-have skills, knockouts and weights, with the "Criteria generated" message
> **Highlight:** The filled-in skills and knockouts
> **Data:** demo data only

> [!screenshot] Screenshot needed: Screened candidates on a role
> **Screen:** /dashboard/recruiter/jobs?tab=screening → a role → Candidates
> **Show:** A screening role's Candidates tab with scored candidates (Overall Score, Knocked Out marker, flags), the role's tabs (Candidates, Rankings, AI Insights, Activity) and the AI Screen, Bulk AI Screen and Multi-Agent Screen buttons
> **Highlight:** The score bands and the Bulk AI Screen button
> **Data:** demo data only

> ⚠️ **The AI ranks. You decide.** AI scores are a sorting tool, not a hiring decision. They can be unfair to unusual career paths, career gaps and under-represented groups. Under POPIA (section 71), a decision about a person must not rest on an automated score alone. Read the reasoning, and look at the candidates the AI ranked low.

## Auto-screening rules

Screening Roles rank people with AI. **Auto-screening rules** are different: they are plain "if this, then that" rules on one job, with no AI. They run once, when someone with a Sebenza Hub account applies, and compare the rule with the candidate's profile.

1. Open **Jobs**, find the job on the **Postings** tab and click **More** on its row.
2. Click **Screening rules**. The **Auto-Screening Rules** window opens.
3. Click **Add Rule**. Build the rule as **IF** a field, a test and a value, **THEN** an action. The fields are **Years of Experience**, **Education Level (NQF)**, **Has Skill**, **Location**, **Salary Expectation**, **Notice Period**, **Driver's License** and **Language**.
4. Choose the action: **Auto-Shortlist**, **Auto-Reject** or **Flag for Review**.
5. Add more rules if you need them, then click **Save Rules**.

Rules are checked from top to bottom, and the first one that matches wins. A rule about a field the candidate hasn't filled in is skipped. It is never counted as a fail.

To see what a rule did for one person, open their application and its **Screening** tab. It shows whether a rule fired, no rule fired, or the rules never ran (for example, for applications that came in by WhatsApp). [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Chapter 31]] covers applications.

> [!screenshot] Screenshot needed: Auto-Screening Rules window
> **Screen:** /dashboard/recruiter/jobs → Postings → a job's More menu → Screening rules
> **Show:** The Auto-Screening Rules window with two demo rules (IF Years of Experience >= 3 THEN Auto-Shortlist; IF Driver's License Has THEN Flag for Review), the Add Rule button and Save Rules
> **Highlight:** The IF and THEN parts of one rule
> **Data:** demo data only

> ⚠️ **Use Auto-Reject with care.** A rule that turns people away is an automated decision. Under POPIA (section 71), a decision about a person must not rest on an automated process alone. Prefer **Flag for Review**, and check the people a rule rejected.

## Screening questions on the job

In the job's create pane, open the **Apply** tab and find **Screening questions**. Type a yes/no question and click **Add question**, or pick one **Suggested from the checklist**. A new question starts as a knock-out, with **Must answer Yes** ticked. Untick it if a "no" is acceptable.

> **Good to know:** today, screening questions and their knock-out marks are **recorded on the posting only**. Candidates aren't asked them yet when they apply on Sebenza Hub, and nobody is turned away because of them. The pane says so. Until that changes, use the questions as your own checklist when you review applications.

If the job uses a **WhatsApp screening flow**, a knock-out question in that flow **is** asked, and a wrong answer ends the conversation ([[01 How-To Documents/recruiter/63-take-applications-by-whatsapp-and-qr-code|Chapter 63]]). To add one, open the job from the Jobs list, go to its **Screening** tab and use the **Knock-out question** card. Choose which answer turns the candidate away, and add an optional message for them. If the flow is live, click **Pause screening** first, add the question, then resume.

### How to write good knock-outs

A knock-out should be:

- **Hard.** Truly disqualifying. If you'd accept "no", it isn't a knock-out.
- **Clear.** "Do you have 5 or more years of Postgres experience?" is clear. "Are you familiar with databases?" isn't.
- **Honest to answer.** Don't ask things only an interview could find out.

![[r-ch15-knockout-questions-editor.png]]

> [!screenshot] Screenshot needed: Screening questions on the Apply tab (r-ch15-knockout-questions-editor.png)
> **Screen:** /dashboard/recruiter/jobs → a job → Edit → Apply
> **Show:** The Screening questions card with two yes/no questions, each with its Must answer Yes tick, the Add question box, and the note that questions are recorded on the posting only
> **Highlight:** The Must answer Yes tick
> **Data:** demo data only

### Examples that work

- "Do you have the right to work in South Africa?"
- "Can you work from our Sandton office at least 2 days a week?"
- "Do you have at least 5 years of professional experience with [technology]?"
- "Do you have a valid driver's licence?"

### Examples that don't work

- "Are you a hard worker?" (everyone says yes)
- "Are you familiar with agile?" (too vague)
- "Do you have leadership experience?" (too subjective)

### How many

Two to four is the sweet spot. Five or more feels hostile and fewer people apply.

## Tests

The Apply tab also has **Competency test required before screening**. Today that's recorded on the posting, and the test isn't sent automatically. To build a test, see [[01 How-To Documents/recruiter/35-build-a-test|Chapter 35 — Build a test]].

## The right screening for the right role

| Role type | Knock-outs | Screening role | Tests |
|---|---|---|---|
| **High-volume junior** (for example graduates) | 3 to 4 | Yes, with Bulk AI Screen | Yes, a short aptitude test |
| **Mid-level specialist** | 2 to 3 | Yes | Yes, a technical test |
| **Senior specialist** | 2 | Optional | Optional |
| **Leadership or executive** | 1 to 2 (location, right to work) | For context only | No |

The general rule: **the more senior the role, the lighter the automation.** Junior roles get hundreds of applications. Senior roles need a human touch.

## Adjusting a live job's screening

- **Too few applications?** Loosen your requirements. Often one requirement does most of the filtering.
- **Too many weak applications?** Sharpen the must-have skills or add a test.
- **Right number, wrong fit?** Compare the AI ranking with the people you actually shortlisted, and adjust the weights.

**AI Workbench → Requirement Check** helps with this kind of review. The old Requirement Check page now opens there. See [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]].

## Pro tips

- **Walk through the application yourself.** If a question confuses you, it'll confuse candidates too.
- **Adjust once, after about 20 applications.** Then leave it alone.
- **Write down why you screened someone out.** When a client asks, you'll have a clear answer.
- **Watch the diversity numbers.** A heavy screen can skew who gets through. Check **Equity → Diversity Analytics** regularly ([[01 How-To Documents/recruiter/79-track-bbbee-and-diversity|Chapter 79]]).

## Checklist

- [ ] You've created a screening role for each role family you fill often
- [ ] You've tried **AI generate criteria** instead of writing criteria from scratch
- [ ] Your scoring weights reflect what matters for the role
- [ ] Any auto-screening rules prefer Flag for Review over Auto-Reject
- [ ] Your job has 2 to 4 clear knock-out questions
- [ ] You know screening questions are recorded only, for now
- [ ] You treat AI scores as a ranking, never a decision
- [ ] You'll review the screening after about 20 applications

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Screening Roles | Jobs → Screening |
| 2 | AI generate criteria | Jobs → Screening → Create Screening Role |
| 3 | AI Screen, Bulk AI Screen, Multi-Agent Screen | Jobs → Screening → a role |
| 4 | Auto-screening rules | Jobs → Postings → a job → More → Screening rules |
| 5 | Screening questions | Create pane → Apply |
| 6 | Knock-out question for WhatsApp screening | A job → Screening tab |
| 7 | Requirement Check | AI Workbench |

## Next chapter

[[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]]

## References

- [[02-concepts/ai-features]] — AI scoring and screening
- [[02-concepts/application-lifecycle]] — Where screening sits in the full lifecycle
- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Chapter 31 — Work your applications inbox]]
- [[01 How-To Documents/recruiter/32-check-match-scores-and-verdicts|Chapter 32 — Check match scores and verdicts]]
- [[01 How-To Documents/recruiter/35-build-a-test|Chapter 35 — Build a test]]
