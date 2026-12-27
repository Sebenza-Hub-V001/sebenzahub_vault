---
title: "Chapter 19 — Manage your live jobs"
type: concept
created: 2026-12-21
updated: 2026-12-27
tags: [how-to, recruiter, jobs, job-statuses, job-health, job-import, compliance]
status: active
user-types: [recruiter]
part: "Part 4 — Jobs"
plan-chapter: 19
dashboard-path: /dashboard/recruiter/jobs
---

# Chapter 19 — Manage your live jobs

Publishing a job is the start, not the end. Jobs close, go quiet, get stuck waiting for approval, or end up as duplicates. The **Job postings** page keeps every role your firm is hiring for in one place, with a tab for each kind of check. In this chapter you'll learn to read the page, bring in jobs in bulk, and use the **Board**, **Closing**, **Health**, **Reach**, **Held**, **Hygiene** and **Compliance** tabs to keep every job healthy.

## Where it lives

Open **Jobs** in the side menu (Jobs & Sourcing): [https://www.sebenzahub.co.za/dashboard/recruiter/jobs](https://www.sebenzahub.co.za/dashboard/recruiter/jobs).

The page is called **Job postings**. Its tabs are **Postings**, **Board**, **Closing**, **Health**, **Reach**, **Held**, **Hygiene** and **Compliance**. Two more tabs sit after them: **AI Writer** ([[01 How-To Documents/recruiter/17-write-a-job-description-with-ai-writer|Chapter 17]]) and **Screening** ([[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20]]). Each tab has its own web address, for example [https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=closing](https://www.sebenzahub.co.za/dashboard/recruiter/jobs?tab=closing).

Click any job on any tab and it opens over the list, with its own tabs. Close it to come back to where you were.

![[recruiter-19-01-jobs-page.webp]]
*The Job postings page. 1: Jobs in the side menu. 2: closing, quiet and waiting counts. 3: the 7 day figures. 4: Status. 5: Actions, with Create job. 6: Everyone or Mine only. 7: the tabs.*

![[recruiter-19-02-postings-tab.webp]]
*The top of the Postings tab. 1: what needs you. 2: search. 3: view. 4: sort. 5: Filters.*

## Read the top of the page

The dark band at the top gives you the whole picture:

- **The status segments.** **All**, then **Live**, **Draft**, **Paused**, **Closed** and **Filled**, with a count on each. Held and archived states appear when you have jobs in them. Click a segment to show only those jobs.
- **What needs you.** Tiles such as **Closing within 7 days**, **Quiet** (live 7 days or more with no applications) and **Waiting for a first read**. Click a tile to see those jobs on the Postings tab. Click it again to clear it.
- **The week's signals**, such as **Applications · 7d** and **Published · 7d**, with the change since the week before.
- **Mine only** or **Everyone**: see just your own postings, or the whole firm's.
- **See it read-only**: hides every button that changes something, so you can show the page to someone safely.

A dash (—) means "not measured", not zero. For example, a draft has no views because it has never been out.

The side panel has **Needs attention**, a **Next best action** (such as postings past their closing date, held postings, possible duplicates or quiet postings) and the **Rule list** it works from.

## Job statuses

A job is **Draft**, **Live**, **Paused**, **Closed**, **Filled** or **Archived**. While it waits, it shows **Awaiting approval** (your team's approvers) or **Pending review** (a Sebenza Hub check), and it sits on the **Held** tab. A job that fails review shows **Rejected**. A live job past its closing date says **Expired** beside it. The app checks every hour and pauses jobs whose closing day is over. It doesn't send you a message. Drafts never count toward your plan.

## The Postings tab

This is the list of every posting.

- **Search** by title, client, reference, town or industry.
- Click **Filters** to narrow by industry, sub-industry, employment type, seniority, work arrangement or who posted it.
- Pick a **view**, such as **Closing within 7 days**, **Past the closing date**, **Quiet · live 7d+ with no applications**, **Drafts stale 60 days or more** or **Compliance gaps**.
- **Sort** by newest, oldest, title, most applications, most views, closing soonest or status.

Each row has quick actions: **Publish**, **Pause**, **Resume** or **Repost** (whichever fits the job's status), **Share**, **Applicants**, **Edit**, **Duplicate** and **PDF**. Click **More** for **Preview**, **Copy link**, **AI bias check**, **Performance**, **Screening rules**, **Broadcast**, **Smart clone**, **Fill this role**, **Market position** and, on drafts, **Schedule publish**.

Some of these aren't finished yet. **Broadcast** and the **Broadcast Now** button in **Fill this role** send nothing, and **Performance** under **More** has nothing to show. For a job's figures, use its **Performance** tab (see Watch how a live job is doing below).

Every status change opens a window that tells you what will happen and asks for a reason. Nothing changes silently. There is no box for a note, and applicants get no message.

Changed the wrong job? Under **Done today**, click **Undo** beside the change. It reverses a pause, resume, close, fill, archive or extension. Publish, repost, duplicate and delete have no undo.

### Working on many jobs at once

Click **Select**, tick the jobs (or pick a set, such as **Drafts** or **Closing within 7 days**), then choose **Publish…**, **Pause…**, **Close…**, **Mark filled…** or **Delete…**. The sheet shows how many will go through. Each job gets its own answer, and a job that can't be changed says why.

**Delete has no undo.** The applications on the job are deleted with it. A live job with applications is better closed than deleted, because closing keeps the record.

Click **Export CSV** to download the list as filtered.

![[recruiter-19-03-select-postings.webp]]
*Postings in select mode. 1: Select all on this page. 2: Select a group. 3: the tick box.*

![[recruiter-19-04-bulk-buttons.webp]]
*4: the bulk buttons, with the number of postings you selected.*

## Import jobs

Moving from another system, or have a spreadsheet of roles? Click **Import…** at the top of the page. It opens the **Create a job posting** sheet, where you can paste text, import a filled-in Sebenza Hub Word template, or bring in many jobs from a spreadsheet.

To import a spreadsheet:

1. Choose **CSV / Excel**, then **Open the import wizard**. The **Bulk-import jobs from CSV / Excel** window opens.
2. Drop a CSV or Excel file on the box, or click to browse. One file can hold up to 500 jobs and 10 MB. A longer file is refused as soon as you add it, so split it first.
3. Match your columns to Sebenza Hub's fields. **Job title** is the only required one. Others include reference number, industry, employment type, location, responsibilities, skills, salary, closing date and client name.
4. If your file has industries that don't match the list, pick an industry for each one under **Job Industry mapping**, or choose "let the job title decide". Import stays blocked until you decide.
5. Click **Preview**. You see **Total**, **Valid** and **Invalid (missing title)** rows.
6. Click **Import** to bring in the valid rows.

Every imported job is saved as a **Draft** with its own reference number. Nothing is published. Open each one, tick the POPIA and background check consents on its **Compliance** tab, then publish it.

![[recruiter-19-05-import-preview.webp]]
*The preview step, with the Total, Valid and Invalid counts. Here one industry must still be matched, so the import button waits.*

## The Board tab

The Board shows your jobs as cards in columns by status: **Draft**, **Live**, **Paused**, **Closed** and **Filled**, plus **Awaiting approval**, **Pending review**, **Rejected** and **Archived** when you have jobs in them.

Drag a card to another column, or use the move button on the card (**Publish**, **Pause**, **Resume** or **Repost**). Either way, the status window opens so you can give a reason. The card moves only after you confirm. Moving a closed job back to Live opens the repost sheet instead.

![[recruiter-19-06-board-first-columns.webp]]
*The Board tab, first columns. 4: the tab. Each card has its own move button.*

![[recruiter-19-07-board-last-columns.webp]]
*The Board tab, last columns: Live, Paused, Closed and Filled.*

## The Closing tab

The Closing tab lists jobs that close soon or have already passed their closing date, grouped as **Expired**, **Expires today**, **Within 3 days**, **Within 7 days** and **Within 14 days**.

A job stays under **Expired** for a short time only. Within about an hour the app pauses it, and it moves to the **Paused** list. To bring it back, open it there, click **Edit**, set a new closing date on the **Apply** tab and save. Then click **Resume**. Resume is refused while the old date is on the job.

For each job you can:

- **Extend 30 days** to move the closing date out. You can undo it under **Done today**. Nothing is re-sent to the boards.
- **Repost…** to put the job live again with a closing date 30 days out. You must say what changed: **Pay**, **Title or wording**, **More boards** or **Requirements**. Your answer goes on the job's history, but it doesn't change the advert. Click **Edit** and make the change first, then repost.
- **Mark filled…** or **Close…** to end the job. Both open the job's status sheet.

![[recruiter-19-08-closing-tab.webp]]
*The Closing tab. 5: the tab. Each row has Extend 30 days, Repost and Mark filled.*

## The Health tab

The Health tab ranks scored jobs **worst first**, so the ones in trouble are at the top. A job's health score is out of 10 and matches the **Job health** card on the job itself. It is the average of the job's scored dimensions, such as salary competitiveness, role clarity and interview process. Scores of 7 and up are **Healthy**, 4 to 6 are **Fair**, and below 4 is **Weak**.

Jobs without a score are listed under **Not scored**, with the reason. A draft has no score because it has never been out, which is not the same as a bad score. Scoring a job is not yet available in the app, so most jobs show here as not scored for now.

## The Reach tab

The Reach tab answers "where is each posting?" Its table, **Where each posting is**, has a row per job and a column for Sebenza Hub and each board the job was sent to. Each cell shows the board's real answer:

| State | What it means |
|---|---|
| **Queued** | Waiting to be sent |
| **Sent** | Sent, waiting for the board to confirm |
| **Live** | The board has it up |
| **Update queued** | A change is waiting to be sent |
| **Dormant** | No longer up on the board |
| **Failed** or **Rejected** | The board did not take it. The reason shows beside it |
| **Not sent** | Never sent to that board |

Don't assume a job is up until it says **Live**. Click **Distribute…** on a row to open the job's Reach tab and its **Push to a board** sheet, where you pick boards and submit. [[01 How-To Documents/recruiter/22-publish-to-job-boards|Chapter 22]] covers job boards in full.

Below the table, **Before the application** lists views, saves and apply starts, which are not counted yet, and **Client links** is for sharing a read-only page with a client, which is not available yet.

![[recruiter-19-09-reach-tab.webp]]
*The Reach tab. 7: the tab. Each column is a job board, with Distribute at the end of the row.*

## The Held tab

The Held tab lists **Held postings**: jobs waiting on an approver, a reviewer or a fraud check. Each shows why it is held.

- For a job **Awaiting approval**, click **Nudge the approver**. Your approvers get a reminder in the app, and by email where they allow it. You can nudge once every 24 hours per job, and the nudge is logged on the job's history.
- For a job under review, click **Open the review** to see what's happening on the job itself.

While a job is waiting on your organisation's approvers, its status can't be changed from the list. To approve job posts, see [[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]].

## The Hygiene tab

The Hygiene tab finds clutter:

- **Possible duplicates**: jobs with the same title and client within 30 days. Click **Keep this one** on the job you want to keep. The other copies in the group that are drafts with no applications are deleted, with no undo. Anything live or with applications is left for you to close yourself.
- **Stale drafts · 60 days or more**: drafts nobody has touched in 60 days. Click **Archive…** on one, or **Archive all** for the lot. You pick a reason, and nothing is deleted. An archived draft can be reopened from the **Archived** segment.

![[recruiter-19-10-hygiene-tab.webp]]
*The Hygiene tab. 9: the tab. Stale drafts are at the top and possible duplicates below.*

## The Compliance tab

The Compliance tab asks "**Would an auditor pass it?**" Each job gets four dots:

| Dot | What it checks |
|---|---|
| **EEA-2 fields** | The EE occupational level is on the job |
| **POPIA notice** | POPIA processing consent is ticked against the current notice |
| **Pay shown** | A salary band is published, not "Market related" |
| **Legal floor** | Not checked yet |

Jobs with a gap are listed first, with the reason for each missing dot. Click **Fix in the panel** to open the job on its **Compliance** tab and fix it there.

![[recruiter-19-11-compliance-tab.webp]]
*The Compliance tab. 10: the tab. Each job shows its four dots, the reasons and Fix in the panel.*

## Watch how a live job is doing

- Open a live job and click **Edit**, then the **Performance** tab, to see how the posting is doing.
- **Home → "Where is each role stuck?"** shows where each live role's candidates sit.

Check every new role weekly in its first month. If a job is struggling, fix the salary or requirements early, before it goes stale.

![[recruiter-19-12-performance-tab.webp]]
*The Performance tab. 1: the funnel. 2: Spend control. 3: Diagnosis and next action. 4: Performance. 5: Improve this posting.*

## Pro tips

- **Start your week on the Closing tab.** Extend the jobs that are still open before their date passes, because the app pauses them without telling you.
- **Repost with a real change.** New pay, a clearer title or more boards work. The same advert again rarely does.
- **Clean up monthly.** Use Hygiene to clear duplicates and old drafts so your counts stay honest.
- **Close, don't delete.** Closing keeps the record you may need for EE reports.
- **Press ?** on a computer to see the keyboard shortcuts, such as **/** to search and **[ ]** to move between tabs.

## Checklist

- [ ] You can read the status segments and the What needs you tiles
- [ ] You know how to filter, sort and pick a view on the Postings tab
- [ ] You've tried a bulk action with Select
- [ ] You know how to import jobs from a spreadsheet, and that they land as drafts
- [ ] You check the Closing tab weekly and extend or repost with a real change
- [ ] You check the Reach tab until each board says **Live**
- [ ] You nudge approvers from the Held tab when a job waits too long
- [ ] You clear duplicates and stale drafts on the Hygiene tab
- [ ] You fix compliance gaps from the Compliance tab

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Status segments, tiles and signals | Jobs → top band |
| 2 | Search, filters, views and sort | Jobs → Postings |
| 3 | Row actions and the More menu | Jobs → Postings → a row |
| 4 | Bulk actions and Export CSV | Jobs → Select, Export CSV |
| 5 | Bulk import from CSV or Excel | Jobs → Import… |
| 6 | Board | Jobs → Board |
| 7 | Extend, Repost, Mark filled, Close | Jobs → Closing |
| 8 | Health ranking | Jobs → Health |
| 9 | Where each posting is | Jobs → Reach |
| 10 | Held postings and Nudge the approver | Jobs → Held |
| 11 | Possible duplicates and stale drafts | Jobs → Hygiene |
| 12 | Would an auditor pass it? | Jobs → Compliance |
| 13 | Performance | A job → Edit → Performance |

## Next chapter

[[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]

## References

- [[02-concepts/application-lifecycle]] — Status and pipeline stages
- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]]
- [[01 How-To Documents/recruiter/22-publish-to-job-boards|Chapter 22 — Publish to job boards]]
- [[01 How-To Documents/recruiter/17-write-a-job-description-with-ai-writer|Chapter 17 — Write a job description with AI Writer]]
