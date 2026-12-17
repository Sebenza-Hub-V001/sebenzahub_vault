---
title: "Chapter 15 — Configuring screening at the job level"
type: concept
created: 2026-04-09
updated: 2026-12-17
tags: [how-to, recruiter, screening, knockouts, screening-roles, screening-criteria]
status: draft
user-types: [recruiter]
---

# Chapter 15 — Configuring screening at the job level

You posted a job in Chapter 11. Now we set up how its candidates get screened. Fifteen minutes here saves hours of reading CVs later.

This chapter covers two things:

- **Screening Roles** — your hiring rules for a role, which the AI uses to rank candidates.
- **Screening questions** — the yes/no questions on the job itself.

## Screening Roles

Open **Jobs → Screening**: [https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=screening](https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=screening). The old Screening Roles page now opens here.

A screening role holds the criteria the AI ranks candidates against. Set one up per role, or per family of roles you fill often (for example "Senior backend developer" or "Graduate programme"). Then the whole team screens the same way, every time.

### Creating a screening role

1. Click **Create Screening Role**.
2. Fill in the **Job title**, **Department**, **Location**, **Urgency** and **Description**.
3. Click **AI generate criteria** to have the AI suggest the criteria from the title and description. (It asks for AI consent the first time.)
4. Review and edit:
   - **Must-have skills** — at least one is required.
   - **Nice-to-have skills**.
   - **Knockouts** — hard requirements, separated by commas.
   - **Scoring weights** — how much each part counts: **Must-have skills**, **Nice-to-have skills**, **Experience relevance** and **Overall quality**. They must total 100%.
5. Click **Create role**.

Saving a role scores nobody and tells nobody. Nothing happens until you add candidates.

![[r-ch15-screening-roles-config.png]]

### Screening candidates against the role

1. Open the role and add candidates: by hand, from your candidate pool, or by dropping CVs.
2. Click **AI Screen** for one candidate, **Bulk AI Screen** for many, or **Multi-Agent Screen**, where four AI agents each look at a different side of the candidate.
3. Each candidate gets an **Overall Score**, with **AI Reasoning**, any **Flags**, and whether they were **Knocked Out**.

Scores fall into bands: **Excellent** (80 and up), **Good** (60 to 79), **Average** (40 to 59) and **Below** (under 40).

The role's tabs are **Candidates**, **Rankings**, **AI Insights** (recurring concerns across candidates) and **Activity** (a log of every screening action). From a candidate you can **Shortlist**, **Reject**, **Add to talent pool** or add a note.

![[r-ch15-criteria-generator-output.png]]

> ⚠️ **The AI ranks. You decide.** AI scores are a sorting tool, not a hiring decision. They can be unfair to unusual career paths, career gaps and under-represented groups. Under POPIA (section 71), a decision about a person must not rest on an automated score alone. Read the reasoning, and look at the candidates the AI ranked low.

## Screening questions on the job

In the job's create pane, open the **Apply** tab and find **Screening questions**. Type a yes/no question and add it. Tick **Must answer Yes** to mark it as a knock-out.

> **Good to know:** today, screening questions and their knock-out marks are **recorded on the posting only**. Candidates aren't asked them yet when they apply on Sebenza Hub, and nobody is turned away automatically. The pane says so. Until that changes, use the questions as your own checklist when you review applications.

If the job uses a **WhatsApp screening flow**, a knock-out question in that flow **is** asked, and a wrong answer ends the conversation (Chapter 24).

### How to write good knock-outs

A knock-out should be:

- **Hard.** Truly disqualifying. If you'd accept "no", it isn't a knock-out.
- **Clear.** "Do you have 5 or more years of Postgres experience?" is clear. "Are you familiar with databases?" isn't.
- **Honest to answer.** Don't ask things only an interview could find out.

![[r-ch15-knockout-questions-editor.png]]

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

The Apply tab also has **Competency test required before screening**. Today that's recorded on the posting, and the test isn't sent automatically. Send tests yourself from **Tests** in the side menu (Screen & Evaluate). Chapter 17 covers tests.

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

**AI Workbench → Requirement Check** helps with this kind of review. The old Requirement Check page now opens there.

## Pro tips

- **Walk through the application yourself.** If a question confuses you, it'll confuse candidates too.
- **Adjust once, after about 20 applications.** Then leave it alone.
- **Write down why you screened someone out.** When a client asks, you'll have a clear answer.
- **Watch the diversity numbers.** A heavy screen can skew who gets through. Check **Equity → Diversity** regularly (Chapter 26).

## Checklist

- [ ] You've created a screening role for each role family you fill often
- [ ] You've tried **AI generate criteria** instead of writing criteria from scratch
- [ ] Your scoring weights reflect what matters for the role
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
| 4 | Screening questions | Create pane → Apply |
| 5 | Requirement Check | AI Workbench |

## Next chapter

[[01 How-To Documents/recruiter/16-the-pipeline|Chapter 16 — The Pipeline (Kanban): your daily workspace]]

## References

- [[02-concepts/ai-features]] — AI scoring and screening
- [[02-concepts/application-lifecycle]] — Where screening sits in the full lifecycle
- [[01 How-To Documents/recruiter/11-posting-a-job|Chapter 11 — Posting a job]]
- [[01 How-To Documents/recruiter/16-the-pipeline|Chapter 16 — The Pipeline]]
- [[01 How-To Documents/recruiter/17-screening-tools|Chapter 17 — Screening tools]]
