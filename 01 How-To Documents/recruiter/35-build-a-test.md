---
title: "Chapter 35 — Build a test"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, tests, assessments, test-library, ai-test-generation]
status: active
user-types: [recruiter]
part: "Part 6 — Screen and evaluate"
plan-chapter: 35
dashboard-path: /dashboard/recruiter/tests
---

# Chapter 35 — Build a test

A short competency test gives you real evidence of what a candidate can do, beyond what their CV says. This chapter shows you how to build one: from a blank page, with AI, from the **Library**, from a **Template**, or by copying a test you already have. Chapter 36 covers sending it and reading the results.

Nothing you build reaches a candidate until you activate the test and send it.

## Where it lives

Open **Tests** in the side menu (Screen & Evaluate): [https://www.sebenzahub.co.za/dashboard/recruiter/tests](https://www.sebenzahub.co.za/dashboard/recruiter/tests).

| Tab | What it's for |
|---|---|
| **Today** | What needs your attention today |
| **Tests** | Your tests. Create, edit and invite candidates |
| **Results** | Every finished attempt (Chapter 36) |
| **Insights** | How your tests perform (Chapter 36) |
| **Library** | Ready-made tests you can copy |
| **Templates** | Question sets to start from |
| **Compare** | Compare two to four tests side by side |
| **Culture fit** | Values questionnaires (Chapter 36) |

The band at the top shows how many tests you have, how many candidates were invited and completed, and three tiles: **Awaiting grading**, **Integrity to review** and **Never sent**. The **Firm** / **Mine** switch shows the whole firm's results or only your own invitations.

> [!screenshot] Screenshot needed: Tests page
> **Screen:** /dashboard/recruiter/tests → Tests
> **Show:** The Tests page on the **Tests** tab: the band with the three tiles (Awaiting grading, Integrity to review, Never sent), the **Invite candidates** and **Create a test** buttons, the tab strip, and a few tests with their Active and Draft status pills
> **Highlight:** The **Create a test** button
> **Data:** demo data only

## Tests and your plan

| Plan | Competency tests | AI test generation |
|---|---|---|
| Free | Not included | Not included |
| Starter | 10 a month | 5 a month |
| Growth and above | Unlimited | Unlimited |

When you use AI, the page shows how many AI runs you've used. If AI test generation isn't on your plan, it says so and links to the plans (Chapter 4).

## 1. Start a new test

1. Click **Create a test** in the band. The **New competency test** pane opens.
2. Under **Start**, pick how you want to begin:

| Start | What it does |
|---|---|
| **Blank** | An empty test you fill in yourself |
| **AI generate** | AI writes a first draft of the questions |
| **Library** | Copies a ready-made test from the library |
| **Template** | Starts from a question set's shape |
| **Duplicate** | Copies one of your own tests |

3. Fill in the details:
   - **Title** (required) and **Job title**
   - **Category**: Cognitive ability, Personality & culture, Situational judgement, Role-specific skills, Software skills, Programming skills or Language
   - **Industry** and **Seniority** (Mid-level by default)
   - **Duration** in minutes (5 to 180, 30 by default)
   - **Pass bar**, as a % of points (70 by default)
   - **Deadline** (optional) and **Tags**
   - **Anti-cheat on**, which also randomises the question order
4. Click **Create the draft** (or **Generate and create the draft** for AI). The new test opens on its **Questions** tab, ready to edit.

> [!screenshot] Screenshot needed: New competency test
> **Screen:** /dashboard/recruiter/tests → Create a test
> **Show:** The **New competency test** pane with the **Start** rail (Blank, AI generate, Library, Template, Duplicate), the Title, Category, Duration and Pass bar fields, and the **Create the draft** button
> **Highlight:** The **Start** rail
> **Data:** demo data only

### Generate questions with AI

Choose **AI generate** under **Start**, or click **Generate with AI** in the builder later.

1. Under **Skills to test**, list what you want to check, for example "Excel pivot tables, VAT returns".
2. Pick the **Difficulty**: Easy, Medium, Hard, Expert or Mixed.
3. Set **How many** questions (1 to 40).
4. Tick the question kinds: **Multiple choice**, **True / false**, **Essay** or **Coding**.
5. Click **Generate and create the draft**.

The first time, you're asked for AI consent. What AI writes is a draft. Read every question and fix anything that's wrong or unclear before you send it.

## 2. Start from the Library

The **Library** holds ready-made tests. Many are marked **SA-curated**.

1. Open the **Library** tab.
2. Search the library, or narrow it with **All**, **For your postings** or a category. Sort by **The library's order**, **Most used first**, **Shortest first** or **A – Z**.
3. Each card shows the category and industry, how many questions and minutes, the default pass bar, and how many firms use it. A **Fits** chip shows when it suits one of your postings.
4. Click **Preview** to see what comes with the test, then **Use this test**. Or click **Use** on the card.

The test is copied into your book and opens on its **Questions** tab. Every question can be edited in the builder before you invite anyone. A test you've already copied shows **In your book**.

![[r-ch17-test-templates-library.png]]

> [!screenshot] Screenshot needed: Tests library (r-ch17-test-templates-library.png)
> **Screen:** /dashboard/recruiter/tests?tab=library
> **Show:** The Tests page on the **Library** tab with ready-made tests listed (some marked SA-curated), the Preview slip open on one test with **Use this test**, and the tab strip (Today, Tests, Results, Insights, Library, Templates, Compare, Culture fit) above
> **Highlight:** The **Library** tab and the **Use this test** button
> **Data:** demo data only

## 3. Start from a Template

A **template** is a question set's shape: the mix of answer formats, how many questions and how long. A library test, by contrast, is a ready, finished test.

1. Open the **Templates** tab and pick a category.
2. Each card shows the mix of answer formats as a bar, plus the number of questions, formats and minutes. If the library has a ready test in the same category, the card says so.
3. Click **Use this template**. A copy opens on its **Questions** tab, ready for you to edit.

> [!screenshot] Screenshot needed: Test templates
> **Screen:** /dashboard/recruiter/tests?tab=templates
> **Show:** The **Templates** tab with several template cards, each showing its answer-format bar and the **Use this template** button
> **Highlight:** One card's answer-format bar
> **Data:** demo data only

## 4. Write and edit questions in the builder

Open a test and click **Open the builder** (or **Builder** on its row). The builder has three views: **Edit**, **Preview** and **Checks**.

1. Click **Add a question** and choose the type: **Multiple choice**, **True / false**, **Essay** or **Coding**.
2. Fill in the **Question**, the **Correct answer** (or **Accepted answers**), and for essays a **Rubric**. For coding questions, choose the **Language** and add **Starter code**.
3. Set the **Difficulty** (easy 1 point, medium 2, hard 3), the **Points**, an optional **Time limit** and the **Section**. Add sections with **+ Section**.
4. Use the actions rail to add more: **Generate with AI**, **Question bank**, **Import** (paste JSON or CSV) and **Export JSON**.
5. Check **Preview** to see the test as a candidate will, and **Checks** for any problems.
6. Click **Save the questions**.

> [!screenshot] Screenshot needed: Test builder
> **Screen:** /dashboard/recruiter/tests → a test → Open the builder
> **Show:** The builder on its **Edit** view: the summary (Questions, Points, Minutes, Sections), one multiple-choice question open in the editor, and the actions rail (Generate with AI, Question bank, Import, Export JSON)
> **Highlight:** The **Add a question** button
> **Data:** demo data only

## 5. Activate the test

A new test is a **Draft**. To send it, make it **Active**:

1. Open the test and use the **Status** chips to choose **Active**.
2. Confirm in the sheet.

A test can't be activated until it has at least one question and no question has a problem. Cognitive and personality tests also need a validity record before they go live, because the Employment Equity Act (section 8) requires psychological tests to be valid, reliable and fair. When a test is no longer needed, set it to **Archived**.

### Tests on a job posting

A job's **Apply** tab has **Competency test required before screening**. Today that's recorded on the posting, and the test isn't sent automatically. Send tests yourself from **Tests** (Chapter 36), or bind a test to a posting stage so people are invited when they reach it.

## Pro tips

- **Start from the Library.** A curated test is faster and better tested than one written from scratch.
- **Keep it short.** 20 to 30 minutes is plenty for most roles. Long tests lose good candidates.
- **Test the job, not trivia.** Every question should link to something the person will do in the role.
- **Take it yourself first.** Use **Preview** before you send it.
- **Read every AI question.** AI drafts quickly, but it can be wrong.

## Checklist

- [ ] You've opened **Tests** and know what each tab is for
- [ ] You've created a test from the **Library** or a **Template**
- [ ] You've added or edited a question in the builder
- [ ] You've tried **Generate with AI** and checked every question
- [ ] You've activated a test

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Create a test (Blank, AI, Library, Template, Duplicate) | Tests → Create a test |
| 2 | AI test generation | Tests → Create a test → AI generate |
| 3 | Ready-made tests | Tests → Library |
| 4 | Question-set templates | Tests → Templates |
| 5 | Question builder, import and export | Tests → a test → Open the builder |
| 6 | Activate and archive | Tests → a test → Status |
| 7 | Compare tests | Tests → Compare |

## Next chapter

[[01 How-To Documents/recruiter/36-send-a-test-and-read-the-results|Chapter 36 — Send a test and read the results]]

## References

- [[02-concepts/ai-features]] — AI test generation
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/36-send-a-test-and-read-the-results|Chapter 36 — Send a test and read the results]]
