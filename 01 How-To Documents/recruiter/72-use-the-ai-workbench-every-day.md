---
title: "Chapter 72 — Use the AI Workbench every day"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, ai-workbench, ai, matching, candidate-intelligence]
status: active
user-types: [recruiter]
part: "Part 10 — Analytics and AI"
plan-chapter: 72
dashboard-path: /dashboard/recruiter/ai-toolbox
---

# Chapter 72 — Use the AI Workbench every day

The **AI Workbench** puts quick AI helpers in one place. In a few clicks you can rank candidates for a job, check one candidate against a job, draft an email, pick tests, group a pool, write brand copy, read a CV, or build a full report on one candidate before an interview. This chapter walks through the seven quick tools and **AI Intelligence**, the ones you'll use most days.

## Where it lives

Open **AI Workbench** in the side menu, under **Analytics & AI**: [https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox](https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox).

The tab strip starts with the seven quick tools: **Recommend**, **Match**, **Email**, **Tests**, **Cluster**, **Brand** and **Resume**. The page opens on **Recommend**. After those come the bigger tools:

| Tab | Covered in |
|---|---|
| **AI Intelligence** | This chapter |
| **Predictive Hiring** | [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback\|Chapter 71 — Use predictions and candidate feedback]] |
| **Team DNA**, **Panel Analysis**, **Engagement**, **Requirement Check**, **Location Intel**, **Batch Jobs** | [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools\|Chapter 73 — Use the advanced AI tools]] |

Old links to Candidate Summary open **AI Intelligence**.

### Before you start: AI consent

The first time you open the AI Workbench, a card headed **AI Processing Consent Required** asks for your consent to process your data with AI systems. Read the wording and click **I Consent**. One consent covers every tab on the page. If you click **Decline**, the tools stay hidden, and **Review consent again** brings the card back.

Each tool uses your plan's AI allowance. See [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]].

> [!screenshot] Screenshot needed: AI Workbench tab strip
> **Screen:** /dashboard/recruiter/ai-toolbox
> **Show:** The AI Workbench header and the full tab strip, from Recommend to Batch Jobs, with the Recommend tool open below.
> **Highlight:** The seven quick tools at the start of the tab strip.
> **Data:** demo data only

## 1. Recommend: rank your candidates for a job

Use it when a new job comes in and you want to know who you already have.

1. Open **Recommend** (the card is headed **AI Candidate Recommendations**).
2. Pick the **Job** from the list.
3. Set **Top N**, how many candidates you want back (up to 25, 10 by default), and **Pool size**, how many candidates it looks through (5 to 100, 50 by default).
4. Click **Rank candidates**.

You get a ranked list. Each candidate shows a fit score out of 100, a label (**strong match**, **good match**, **consider** or **weak match**), a one-line headline and their top reasons. If nobody fits, it says **No matches found in your pool.**

> [!screenshot] Screenshot needed: Recommend results
> **Screen:** /dashboard/recruiter/ai-toolbox → **Recommend**
> **Show:** A demo job picked, Top N and Pool size set, and the ranked list with fit scores, match labels and top reasons.
> **Highlight:** The top-ranked candidate's fit score and label.
> **Data:** demo data only

For how match scores work across the platform, see [[01 How-To Documents/recruiter/32-check-match-scores-and-verdicts|Chapter 32 — Check match scores and verdicts]].

## 2. Match: check one candidate against one job

1. Open **Match** (headed **Candidate–Job Match**).
2. Fill in the **Candidate ID** and the **Job ID**.
3. Click **Score match**.

It shows a score with a label (**Strong match** from 80, **Reasonable match** from 60, otherwise **Weak match**), a short explanation, **Matched skills**, **Missing skills**, **Strengths** and **Concerns**.

Match asks for IDs rather than names. If you'd rather pick the job from a list, use **Recommend** instead.

> [!screenshot] Screenshot needed: Match result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=candidate-match
> **Show:** The Candidate–Job Match card after **Score match**, with the score, the match label, and the Matched skills and Missing skills badges.
> **Highlight:** The Missing skills badges.
> **Data:** demo data only

## 3. Email: draft a recruitment email

1. Open **Email** (headed **Email Composer**).
2. Type the **Context**, such as outreach, rejection or follow-up. It starts as "outreach".
3. Fill in the **Candidate name** and **Job title**. Add the **Company** if you like.
4. Under **Additional context (optional)**, add anything that helps, such as "role is fully remote".
5. Click **Compose email**.

You get a **Subject** and a **Body**. Read it, change what you need, and copy it into your message. To save emails you send often, see [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]].

> [!screenshot] Screenshot needed: Email Composer result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=compose-email
> **Show:** The Email Composer with Context set to outreach, a demo candidate name and job title, and the drafted Subject and Body below.
> **Highlight:** The drafted Subject.
> **Data:** demo data only

## 4. Tests: pick the right assessments

1. Open **Tests** (headed **Test Recommender**).
2. Fill in a **Job ID**, or paste a job title and responsibilities under **Or paste job description**.
3. Click **Recommend tests**.

It lists assessment templates that fit the role, each with a relevance score out of 100 and the reason it was picked. To build or send a test, see [[01 How-To Documents/recruiter/35-build-a-test|Chapter 35 — Build a test]] and [[01 How-To Documents/recruiter/36-send-a-test-and-read-the-results|Chapter 36 — Send a test and read the results]].

> [!screenshot] Screenshot needed: Test Recommender result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=recommend-tests
> **Show:** A pasted demo job description and the list of recommended tests with relevance scores and reasons.
> **Highlight:** The relevance score of the top test.
> **Data:** demo data only

## 5. Cluster: group a pool

1. Open **Cluster** (headed **Talent Pool Clustering**).
2. Under **Candidate IDs**, add at least 3 and at most 50 candidate IDs, separated by commas or new lines.
3. Click **Cluster pool**.

It groups similar candidates. Each group has a name, a short description, how many candidates are in it, their average experience and the skills they share. Use the groups to build talent pools ([[01 How-To Documents/recruiter/27-build-a-talent-pool|Chapter 27 — Build a talent pool]]).

> [!screenshot] Screenshot needed: Talent Pool Clustering result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=talent-pool-cluster
> **Show:** The clusters returned for a demo list of candidates, each with its name, description, count, average experience and shared skills.
> **Highlight:** One cluster's shared skills.
> **Data:** demo data only

## 6. Brand: write employer brand copy

1. Open **Brand** (headed **Employer Brand Generator**).
2. Fill in the **Company name**. Add the **Company Industry**, **Size**, **Culture** and **Benefits** for better copy.
3. Click **Generate brand copy**.

You get a **Tagline**, a **Mission**, a **Culture** description, an **Employee Value Proposition** and **Suggested sections**. Use it as a first draft for your brand page or a client's job ads ([[01 How-To Documents/recruiter/80-build-your-employer-brand-page|Chapter 80 — Build your employer brand page]]).

> [!screenshot] Screenshot needed: Employer Brand Generator result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=employer-brand
> **Show:** The form filled in for a demo company and the generated Tagline, Mission, Culture, Employee Value Proposition and Suggested sections.
> **Highlight:** The Tagline.
> **Data:** demo data only

## 7. Resume: read a CV in seconds

1. Open **Resume** (headed **Resume Parser**).
2. Paste the CV text into the box (at least 50 characters).
3. Click **Parse resume**.

It pulls out the candidate's name, contact details, skills, experience and education as structured data. To add a candidate to your database from a CV, see [[01 How-To Documents/recruiter/23-add-and-import-candidates|Chapter 23 — Add and import candidates]].

> [!screenshot] Screenshot needed: Resume Parser result
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=resume-parse
> **Show:** Demo CV text pasted in the box and the structured result below.
> **Highlight:** The **Parse resume** button.
> **Data:** demo data only

If any tool can't finish, a red box under the button says why.

## 8. AI Intelligence: a full report on one candidate

**AI Workbench → AI Intelligence** (headed **AI Candidate Intelligence**) builds a deep report on one candidate. Use it to prepare for an interview or brief a client quickly.

1. Under **Select Candidate**, choose the candidate.
2. Under **Target Job (optional)**, choose a job to compare them against, or leave it on **No specific job**.
3. Click **Generate Intelligence Report**.

The report has tabs: **Executive**, **Evidence Hub**, **Skills**, **Experience**, **Predictive**, **Market Intel**, **Team Impact**, **Growth**, **Interview**, **Culture**, **Comms DNA**, **Compensation**, **Offer Strategy**, **Battle Card**, **Decision Lab**, **Briefing**, **SA Compliance** and **AI Q&A**. Good places to start:

- **Executive** for the summary.
- **Interview** for questions to ask.
- **Briefing** to brief your client.
- **AI Q&A** to ask a follow-up question about the candidate.

At the top of the report, use **PDF** to download it, **Copy** to copy the summary, **Save** to bookmark it, and **Redo** to run it again. The clock button next to **Generate Intelligence Report** shows your **Recent Summaries** on this browser.

> [!screenshot] Screenshot needed: AI Candidate Intelligence report
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=summary
> **Show:** A demo candidate and job selected, and a finished report on the Executive tab, with the PDF, Copy, Save and Redo buttons.
> **Highlight:** The **Generate Intelligence Report** button.
> **Data:** demo data only

> **The usual warning.** Every report carries the note: "AI suggestion. A person on your team makes the hiring decision." AI summaries help you sort and prepare. They don't make decisions. A "skill gap" note doesn't mean reject the candidate.

## A daily routine

| When | Tool |
|---|---|
| A new job comes in | **Recommend**, then **Tests** |
| Before you call a candidate about a role | **Match** |
| Before an interview or a client briefing | **AI Intelligence** |
| You need to write to a candidate fast | **Email** |
| A new CV arrives as text | **Resume** |
| Once a month, to tidy a big pool | **Cluster** |
| Writing a job ad or brand page | **Brand** |

## Pro tips

- **Start with Recommend.** It searches your own pool before you spend time sourcing.
- **Always edit AI drafts.** Add your own voice before you send an email or publish brand copy.
- **Give the AI context.** The more you put in Additional context, Culture or Benefits, the better the result.
- **Never let an AI score decide.** Use it to point your attention.

## Checklist

- [ ] You've given AI consent on the AI Workbench
- [ ] You've ranked candidates for a job with Recommend
- [ ] You've drafted an email with Email
- [ ] You've picked tests for a role with Tests
- [ ] You've generated an AI Intelligence report before an interview
- [ ] You use AI results to prepare, not to decide

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | AI consent | AI Workbench |
| 2 | AI Candidate Recommendations | AI Workbench → Recommend |
| 3 | Candidate–Job Match | AI Workbench → Match |
| 4 | Email Composer | AI Workbench → Email |
| 5 | Test Recommender | AI Workbench → Tests |
| 6 | Talent Pool Clustering | AI Workbench → Cluster |
| 7 | Employer Brand Generator | AI Workbench → Brand |
| 8 | Resume Parser | AI Workbench → Resume |
| 9 | AI Candidate Intelligence | AI Workbench → AI Intelligence |

## Next chapter

[[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]

## References

- [[02-concepts/ai-features]] — How the AI features work, and their limits
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/23-add-and-import-candidates|Chapter 23 — Add and import candidates]]
- [[01 How-To Documents/recruiter/27-build-a-talent-pool|Chapter 27 — Build a talent pool]]
- [[01 How-To Documents/recruiter/32-check-match-scores-and-verdicts|Chapter 32 — Check match scores and verdicts]]
- [[01 How-To Documents/recruiter/35-build-a-test|Chapter 35 — Build a test]]
- [[01 How-To Documents/recruiter/36-send-a-test-and-read-the-results|Chapter 36 — Send a test and read the results]]
- [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]]
- [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]
- [[01 How-To Documents/recruiter/80-build-your-employer-brand-page|Chapter 80 — Build your employer brand page]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
