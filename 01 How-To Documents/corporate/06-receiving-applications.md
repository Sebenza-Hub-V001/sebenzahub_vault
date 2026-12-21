---
title: "Chapter 6 — Receiving applications"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, applications, pipeline, candidates, ats, kanban]
status: active
user-types: [business]
---

# Chapter 6 — Receiving applications

Once a requisition is live, applications start landing. The **Receive Applications** sidebar group has three pages and they map to three different jobs to be done: the inbox of incoming applications, the kanban-style pipeline view of the requisition, and the durable candidate database. You'll move between all three many times a day — knowing which one to use when is the single biggest productivity gain a TA team makes in their first month. (Applications and Pipeline also appear in the **Screen & Evaluate** group; they're the same pages.)

The pages you'll use:

- **Applications** ([https://www.sebenzahub.co.za/dashboard/business/applications](https://www.sebenzahub.co.za/dashboard/business/applications)) — the inbox of every application across all requisitions, filterable and sortable. The triage view.
- **Pipeline** ([https://www.sebenzahub.co.za/dashboard/business/pipeline](https://www.sebenzahub.co.za/dashboard/business/pipeline)) — the per-requisition kanban: candidates grouped by stage, drag-to-advance.
- **Candidates** ([https://www.sebenzahub.co.za/dashboard/business/candidates](https://www.sebenzahub.co.za/dashboard/business/candidates)) — the candidate database. Same person may have applied to multiple roles; this is the unified record.

## Triage what's coming in

### Applications

**What this feature is.** Applications is the cross-requisition inbox of every application that's landed in the system. Its tabs are **Inbox**, **Stalled**, **Verdicts**, **By job**, **Sources**, **Notifications**, **Duplicates** and **Consents**. It's where the recruiter starts the day to see what's new and what needs attention.

**Why it matters.** Without a single triage view, recruiters either work requisition-by-requisition (and miss volume) or scan email (and miss context). The Applications view is the cheapest productivity win — five minutes of scanning replaces an hour of clicking through individual reqs.

**How to use it.**

1. Open **Applications**. On the **Inbox** tab, use **Search applications**, pick a job (or leave **All jobs**), and set the window to **Any time**, **Last 24h** or **Last 7 days** (typically the last 24 hours, or the last 7 days for a Monday catch-up). You can also sort (**Newest**, **Oldest**, **Highest match**) and set a minimum match score. Save a filter set you use often with **Save this view**.
2. Click an application to open it. The application pane has the tabs **Overview**, **Match**, **CV & documents**, **Profile**, **Screening**, **Messages**, **Activity**, **Interviews** and **Background checks**. From there you can move the candidate to another stage, shortlist, reject, email them, book an interview or add a note.

![[c-ch06-applications-triage-view.png]]

> [!screenshot] Screenshot needed: Applications inbox (c-ch06-applications-triage-view.png)
> **Screen:** /dashboard/business/applications
> **Show:** The page with the eyebrow "Business · Applications", the tab strip (Inbox, Stalled, Verdicts, By job, Sources, Notifications, Duplicates, Consents), the search box, the All jobs filter, the window and sort controls, and a list of demo applications
> **Highlight:** The search box and the job filter
> **Data:** demo data only

3. To act on many at once, click **Select**, tick the applications, and use **Move to** with a reason. You can choose to tell the candidates (**Tell them**) as part of the move.
4. Open the **Sources** tab weekly to see where applications come from. If applications from a specific source are uniformly poor quality, that's the trigger to pause that channel rather than train recruiters to ignore it.

![[c-ch06-source-effectiveness-breakdown.png]]

> [!screenshot] Screenshot needed: Applications Sources tab (c-ch06-source-effectiveness-breakdown.png)
> **Screen:** /dashboard/business/applications?tab=sources
> **Show:** The Sources tab with the "Where applications come from" card and its bars per source, using demo counts
> **Highlight:** The source bars
> **Data:** demo data only

## Run the pipeline

### Pipeline

**What this feature is.** Pipeline is the per-requisition kanban view: candidates grouped by stage. The default stages are **New**, **Screening**, **Interview**, **Offer**, **Hired**, **Rejected** and **Withdrawn**; you can customise them in Settings (see [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5]]). You drag candidates across columns to advance them. The page's tabs are **Board**, **Stages**, **Compare**, **Team votes**, **Auto-Pilot** and **Equity**.

**Why it matters.** The pipeline is the daily operational view of a requisition. It's where the recruiter spends most of their morning, the hiring manager glances at progress before standups, and the TA leader spots a stuck stage. Spreadsheets and email threads cannot show "where is each candidate right now?" at a glance — the pipeline does. If you only opened one page in Sebenza Hub every morning, this should be it.

**How to use it.**

1. Open **Pipeline** and pick the requisition in the switcher at the top. To look at several jobs side by side, use **Compare roles** to show them in lanes.

![[c-ch04-basic-ats-pipeline-view.png]]

> [!screenshot] Screenshot needed: Pipeline board (c-ch04-basic-ats-pipeline-view.png)
> **Screen:** /dashboard/business/pipeline
> **Show:** The Pipeline page on the Board tab for one demo requisition, with the columns New, Screening, Interview, Offer, Hired, Rejected and Withdrawn holding demo cards, and the tab strip (Board, Stages, Compare, Team votes, Auto-Pilot, Equity)
> **Highlight:** The job switcher and the tab strip
> **Data:** demo data only

2. Drag a card to another column to move the candidate, or click the card to open the full record.
3. Leave notes on the application, and use scorecards (covered in [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7]]) for interview feedback so the decision rationale is preserved. Use **Team votes** to see where the hiring team agrees.
4. When you're ready to offer, move the candidate to **Offer** — the offer flow lives in [[01 How-To Documents/corporate/09-making-offers|Chapter 9]].
5. When the candidate accepts, move them to **Hired**.

**Ask before notifying** decides whether each move asks if the candidate should be told. On, every move asks. Off, moves are quiet. Leave it on until you know your process well.

The Pipeline view is also where the bottleneck of any requisition is most visible. If candidates pile up at **Screening** the issue is recruiter capacity; if they pile up at **Interview** the issue is often hiring-manager engagement. The shape of the column heights tells you where to push.

### How to read the Pipeline at a glance

The Pipeline tells you four things in 30 seconds:

1. **How healthy is each requisition?** A requisition with 50 candidates in New, 5 in Screening, and 0 in Interview is in trouble — the screening stage is the bottleneck.
2. **Where are people stuck?** The **Stages** tab shows how many sit in each stage, how long they've been there, and who is past the stage's day target.
3. **Where's your next hire coming from?** Strong cards in Offer are your imminent fills. If that column is empty, your forecast is empty.
4. **What's waiting on you?** Order the board by **Waiting on**, or use the quick filter **Who waits on me here?**.

Each card shows the candidate (or a reference instead of a name if blind hiring is on), their AI match score, and what's waiting. The coloured rail on the left says whose move it is.

![[c-ch06-pipeline-card-anatomy.png]]

> [!screenshot] Screenshot needed: Pipeline card close-up (c-ch06-pipeline-card-anatomy.png)
> **Screen:** /dashboard/business/pipeline → Board
> **Show:** A single demo card zoomed in, showing the candidate name, the AI match score, what's waiting, and the coloured left rail
> **Highlight:** The match score and the left rail
> **Data:** demo data only

### Find requirements that shrink the pool

**What this feature is.** The **AI bias check** reads a job's requirements and flags the ones that are unnecessarily restricting your candidate pool — "5+ years" when 3 would do, "degree required" when work-sample would do. It shows a **Restrictiveness** score out of 100, the **Flagged requirements** with a suggestion for each, and a **Suggested requirements** list.

**Why it matters.** Every nice-to-have your hiring manager treats as a must-have cuts the funnel. The check gives you something concrete to take into the conversation about what's "essential", instead of arguing on gut feel.

**How to use it.** Go to **Jobs**, find the requisition that's short of applicants, open its row's **More** menu and choose **AI bias check**. It asks for your AI consent the first time. Take the result into your next hiring-manager check-in when you need them to soften a requirement.

![[c-ch06-requirement-restriction-flags.png]]

> [!screenshot] Screenshot needed: AI bias check result (c-ch06-requirement-restriction-flags.png)
> **Screen:** /dashboard/business/jobs → a job row → More → AI bias check
> **Show:** The AI bias check sheet for a demo job with the Restrictiveness score, the Talent pool line, the Flagged requirements with a "Try" suggestion each, and the Suggested requirements list
> **Highlight:** The Flagged requirements
> **Data:** demo data only

## Filters that matter

The Pipeline board has quick filters for the questions you ask most:

| Filter | What it does |
|---|---|
| **Who waits on me here?** | The cards where you owe the next step |
| **Which cards are over the SLA?** | Cards past the stage's day target |
| **Whose scorecard is owed?** | Interviews still missing a scorecard |
| **Match** | Filter by score: **Excellent (80%+)**, **Good (60 to 79%)**, **Fair (40 to 59%)**, **Low (under 40%)** or **Not scored** |
| **Search this board** | Find a candidate by name, email or skills |

You can also change the **View** (**Board**, **List** or **Compact**) and the **Order** (for example **Waiting on**, **Highest match**, **Newest** or **Board order**).

![[c-ch06-pipeline-filters-bar.png]]

> [!screenshot] Screenshot needed: Pipeline quick filters (c-ch06-pipeline-filters-bar.png)
> **Screen:** /dashboard/business/pipeline → Board
> **Show:** The row of quick filters (Who waits on me here?, Which cards are over the SLA?, Whose scorecard is owed?) with the Match, View and Order controls and the "Search this board" box
> **Highlight:** The quick filters
> **Data:** demo data only

## Bulk actions

For high-volume requisitions, single-card actions are too slow. Click **Select** (or Ctrl or Cmd and click a card; Shift and click selects a run) and the **Selected** rail lets you:

- **Move to** another stage (any card that can't move is named, never skipped silently)
- **Message** the selected candidates

The two bulk moves that save the most time:

1. **Clear the New column after your first review pass.** Move the obvious "no"s to **Rejected** in one go, and tell them. Don't leave them ghosted — that hurts your employer brand.
2. **Keep strong near-misses findable.** Strong candidates who didn't fit *this* requisition often fit a future one. Make sure their record in **Candidates** carries a note or tag so you can find them when the next similar req opens.

![[c-ch06-bulk-actions-menu.png]]

> [!screenshot] Screenshot needed: Pipeline Selected rail (c-ch06-bulk-actions-menu.png)
> **Screen:** /dashboard/business/pipeline → Board → Select
> **Show:** Three demo cards selected and the Selected rail showing "3 selected", **Move to**, **Message 3**, **Select all visible** and **Done**
> **Highlight:** The **Move to** control
> **Data:** demo data only

## The daily Pipeline routine

The TA functions that hit their fill rates run a tight daily routine. This is the one to copy:

### Morning (15 minutes, first thing)

1. **Who waits on me here?** Action each card — message, schedule, escalate to the hiring manager, or reject. Five minutes.
2. **Offer column.** Any offers waiting on a candidate response? Send a follow-up. Any waiting on you to push through approvals? Push it now. Two minutes.
3. **Interview column.** Any interviews today? Confirm them. Any feedback from yesterday's interviews not yet logged? Use **Whose scorecard is owed?** and chase the interviewer. Three minutes.
4. **New column, ordered by Highest match.** Review the top 5 new applications. Move them to Screening or reject. Five minutes.

### Midday (10 minutes)

5. **Over the SLA?** Use **Which cards are over the SLA?** and nudge anyone who's been sitting too long.

### End of day (10 minutes)

6. **Plan tomorrow.** Which 5 candidates need your attention first thing tomorrow? Note them so you start there.

That's 35 minutes a day on the Pipeline itself. Everything else (sourcing, vendor management, analytics) sits *around* the Pipeline routine, not instead of it.

## Stage configuration

You can customise the stages in Settings ([https://www.sebenzahub.co.za/dashboard/business/settings?tab=pipeline](https://www.sebenzahub.co.za/dashboard/business/settings?tab=pipeline)) → Pipeline, with **Add Stage**. Common customisations for corporate hiring:

- **Add a "HM Review" stage** between Screening and Interview, for the hand-off when a hiring manager validates the recruiter's shortlist before scheduling
- **Split "Interview" into "Interview Round 1" and "Interview Round 2 (Panel)"** for multi-stage interview processes — the norm for senior or specialised roles
- **Add a "Reference / Background Check" stage** between Interview and Offer, for the verification window that's a hard gate in regulated sectors
- **Add a "Hired — In Notice" stage** between Offer and Hired, for the window when the candidate has accepted but hasn't started yet — useful for HRBPs running onboarding prep

Don't go overboard with stages. Five to seven is the sweet spot; more than ten and the Kanban becomes unreadable. Resist the urge to encode every approval gate as its own stage.

![[c-ch06-stage-config-settings.png]]

> [!screenshot] Screenshot needed: Add Pipeline Stage dialog (c-ch06-stage-config-settings.png)
> **Screen:** /dashboard/business/settings?tab=pipeline → Add Stage
> **Show:** The Add Pipeline Stage dialog with Stage Name "HM Review", the Slug filled in and a Color chosen, over the Pipeline Stages list
> **Highlight:** The Stage Name field
> **Data:** demo data only

## Pipeline as the source of truth

A candidate's stage in the Pipeline is the **single source of truth** for where they are. Don't keep parallel notes in spreadsheets, Slack threads, or email folders — the Pipeline is the record everyone on the team relies on, including your KPI dashboards, your audit trail (see [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]]), and your EE reporting.

If a stage move doesn't reflect reality, fix it. If your team is moving cards inconsistently (one recruiter uses "Interview" loosely, another only after first round confirmed), have the conversation and standardise. This is a TA-leader responsibility, not a recruiter one.

## Pro tips

- **Time in stage is your most important metric.** A pipeline with no stage-age problems means everyone's moving. A pipeline littered with 14-day stuck cards means your process is broken. The **Stages** tab shows it.
- **One stage per candidate.** Move them when reality moves them. Don't pre-promote.
- **Give a reason when you reject.** Rejecting asks for the reason. Consistent reasons make your funnel easier to diagnose and your EE numbers easier to defend.
- **Screen-share the Pipeline in TA standups.** It's the most honest view of function activity.
- **Don't multi-task in the Pipeline.** Pick one requisition, work it, switch. Trying to juggle 6 reqs simultaneously is how candidates get forgotten.

## Manage the candidate database

### Candidates

**What this feature is.** Candidates is the durable, cross-requisition database of every person who has applied to your organisation, plus anyone added directly. Its tabs are **Database**, **Board**, **Consent**, **Duplicates**, **Coverage**, **Imports** and **Retention**. Each candidate has one record with the tabs **Overview**, **Applications**, **Activity**, **Messages**, **Documents**, **Skills**, **Assessments**, **Notes**, **AI**, **Consent** and **Availability**.

**Why it matters.** The candidate, not the application, is the long-term object. Someone who applied to your Senior Engineer role last year and didn't get it might be a perfect fit for a different role this year — but only if their record is preserved and findable. The Candidates database is what turns a hiring system into a talent pool.

**How to use it.**

1. Open **Candidates** to see the unified candidate list on the **Database** tab.
2. Click into a candidate record to see their full history — every application (**Applications**), every interaction (**Activity**, **Messages**) and their documents.
3. Use **Notes** for context that should outlive any one requisition: "spoke with on Senior PM role in June, passed on us for offer competition reasons, would consider us for VP role in 2027". That context is what makes re-engagement work.
4. Check the **Consent** tab before you contact someone about a new role. The database-level **Consent** and **Retention** tabs show who agreed to what and what is due for removal. See [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]] for the POPIA mechanics.

> [!screenshot] Screenshot needed: Candidates database
> **Screen:** /dashboard/business/candidates
> **Show:** The Candidates page on the Database tab with the tab strip (Database, Board, Consent, Duplicates, Coverage, Imports, Retention) and a demo candidate record open showing its tabs
> **Highlight:** The candidate record's tab strip
> **Data:** demo data only

For active sourcing beyond the database, see [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10]].

## Checklist

- [ ] The Applications inbox is the start-of-day habit for recruiters, not the requisition list
- [ ] Pipeline is being used daily; decisions are left as notes and scorecard entries
- [ ] Channel performance is reviewed weekly from the Applications **Sources** tab — bad channels get paused rather than tolerated
- [ ] Candidate records carry context that outlives the requisition (notes, consent)
- [ ] You've opened the Pipeline and dragged a candidate from one stage to another to test the flow
- [ ] You've decided whether **Ask before notifying** stays on
- [ ] You have a daily morning ritual of 15 minutes on the Pipeline
- [ ] You give a reason every time you reject
- [ ] You've run the **AI bias check** on any requisition that's stuck for volume

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Applications | [https://www.sebenzahub.co.za/dashboard/business/applications](https://www.sebenzahub.co.za/dashboard/business/applications) |
| 2 | Pipeline | [https://www.sebenzahub.co.za/dashboard/business/pipeline](https://www.sebenzahub.co.za/dashboard/business/pipeline) |
| 3 | Candidates | [https://www.sebenzahub.co.za/dashboard/business/candidates](https://www.sebenzahub.co.za/dashboard/business/candidates) |
| 4 | AI bias check (requirement restriction) | Jobs → a job row → More |
| 5 | Pipeline stages | Settings → Pipeline |

## Next chapter

[[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]

## References

- [[02-concepts/application-lifecycle]] — Candidate lifecycle and stage model
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
