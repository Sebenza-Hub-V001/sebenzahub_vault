---
title: "Chapter 5 — Posting jobs"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, jobs, requisitions, ai-jd-writer, screening-roles, content-repurpose, pipeline-stages]
status: active
user-types: [business]
---

# Chapter 5 — Posting jobs

A requisition is the unit of work in a corporate hiring system: one approved role, one budget, one pipeline, one hire (usually). This chapter is about getting that role drafted, configured, and published. The four pages you'll touch span three sidebar groups, because each tool lives where you'll use it day-to-day rather than only at posting time:

- **Jobs** ([https://www.sebenzahub.co.za/dashboard/business/jobs](https://www.sebenzahub.co.za/dashboard/business/jobs)) — your book of job postings and the create pane where each job is written. _Post Jobs sidebar group._
- **AI JD Writer** ([https://www.sebenzahub.co.za/dashboard/business/ai-writer](https://www.sebenzahub.co.za/dashboard/business/ai-writer)) — drafts the job description from a brief. _Post Jobs sidebar group._
- **Screening Roles** ([https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles)) — the criteria the AI ranks candidates against. _Screen & Evaluate sidebar group_ — you'll set it up around the time you post, then return to it as criteria evolve.
- **Content Repurpose** ([https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose)) — turns a job posting into WhatsApp, LinkedIn, email and SMS versions. _Communication & Automation sidebar group_ — sits next to Brand Voice because it's a content tool, not a posting tool.

Read end-to-end the first time. After that, treat each section as reference — most teams will draft a JD with the AI, publish the job, set up a screening role, and only then think about distribution.

## Know what your plan allows

Every Business plan includes applicant tracking. What changes between plans is how many jobs you can post, how many pipeline stages you get, and how many automation rules you can run. The Pricing page lists the Business plans as follows:

| Plan | Job posts | Applicant tracking | Auto-Pilot rules |
|------|-----------|--------------------|------------------|
| **Free** | 5 live at the same time (live, held and paused jobs count; drafts don't) | Basic applicant tracking, 3 pipeline stages | None |
| **Starter** | 75 new posts a month | Full ATS with custom stages | 5 rules |
| **Growth and above** | Unlimited | Full ATS | Unlimited |

There is no harm in starting small — the data model is the same, so an upgrade later doesn't lose history. The publish step tells you where you stand against your plan's limit each time you publish.

## Create a requisition

### Jobs

**What this feature is.** The Jobs page is your book of job postings. Its tabs are **Postings**, **Board**, **Closing**, **Health**, **Reach**, **Held**, **Hygiene** and **Compliance**. Every job is written in the **create pane**, which holds the role details, pay, requirements, how candidates apply, compliance, publishing settings and a history of every change.

**Why it matters.** Without a structured requisition, hiring lives in spreadsheets and email — which means no audit trail when EE reporting is due, no consistency across hiring managers, and no way to tell where the bottleneck is. The Jobs page is the floor: it's what makes any other corporate hiring feature possible. See [[02-concepts/application-lifecycle]] for the underlying model.

**How to use it.**

1. Go to **Jobs** and click **Create job**. The **Create a job posting** sheet offers five ways to start: **Blank**, **From a template**, **Paste text (AI)**, **Sebenza DOCX** (fill in the Word template, then import it) and **CSV / Excel** (many jobs at once, each landing as a draft). Every start except CSV / Excel ends in the create pane.

![[c-ch04-create-requisition-form.png]]

> [!screenshot] Screenshot needed: Create pane on the Role tab (c-ch04-create-requisition-form.png)
> **Screen:** /dashboard/business/jobs → Create job → Blank
> **Show:** The create pane with the eyebrow starting "Business · Jobs", the tab strip (Role, Requirements, Pay & perks, Company & place, Getting there, Apply, Compliance, Publishing, Preview, History) and the Role tab filled in with a demo job title, department, employment type and work arrangement
> **Highlight:** The tab strip and the **Save draft** button
> **Data:** demo data only

2. Fill in the tabs. **Role** holds the title, department, employment type (permanent, contract and so on; see [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]] for contract workers), seniority and work arrangement. **Pay & perks** holds the salary range. **Apply** holds how candidates apply (**Sebenza Hub**, **WhatsApp** or **External site**), the closing date, screening questions and the hiring team. **Compliance** holds the EE fields and the POPIA consent wording.
3. Click **Save draft**. Save only works when nothing required is missing; if something is, it shows you the list. Until you save, your work is kept as you type.
4. Click **Publish…**. The publish sheet checks the job line by line: the compliance checks, your plan limit, and the reference number (save first to get one). If your team requires approval for job posts, the job goes for approval instead of going live. If your organisation's domain is not yet verified, a Sebenza administrator checks the posting before it goes live.
5. Once the job is live, candidates start landing in the **New** stage — what happens to them next is covered in [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6]]. Sourcing through your engaged recruitment agencies and the internal job board is covered in [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10]] and [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]].

> [!screenshot] Screenshot needed: Publish sheet
> **Screen:** /dashboard/business/jobs → a saved draft → Publish…
> **Show:** The Publish sheet with its "Before Publish" rows: every form check passed, the plan row (for example "3 of 5 live" on Free) and the reference number, plus the Publish button
> **Highlight:** The plan row and the **Publish** button
> **Data:** demo data only

The default stages are **New**, **Screening**, **Interview**, **Offer**, **Hired**, **Rejected** and **Withdrawn**. They cover most office-based hiring. If you find them limiting (e.g., your sales hiring needs an extra "ride-along" stage, your engineering hiring needs separate "tech screen" and "system design" stages), that's the signal to customise them — next section.

## Customise stages and automation

### Pipeline stages, SLA timers and automation rules

**What this feature is.** Three settings shape how your pipeline behaves across every job: the list of pipeline stages, the day targets (SLAs) for each stage, and "when X happens, do Y" automation rules. On top of that, each job's Pipeline has an **Auto-Pilot** tab for rules that act on that one requisition.

**Why it matters.** Engineering hiring is different from sales hiring is different from warehouse hiring. Custom stages let the pipeline match how you actually hire, and SLA timers and automation rules stop candidates from sitting unnoticed.

**How to use it.**

1. Go to **Settings → Pipeline** ([https://www.sebenzahub.co.za/dashboard/business/settings?tab=pipeline](https://www.sebenzahub.co.za/dashboard/business/settings?tab=pipeline)). If you have no custom stages yet, click **Create Default Stages** to start from the standard set, or **Add Stage** to add your own (for example, "Technical Interview"). Each stage has a name and a colour, and the **Pipeline Flow Preview** shows the order.

![[c-ch04-full-ats-custom-stages-editor.png]]

> [!screenshot] Screenshot needed: Settings Pipeline Stages (c-ch04-full-ats-custom-stages-editor.png)
> **Screen:** /dashboard/business/settings?tab=pipeline
> **Show:** The Pipeline Stages card with the stage list (New, Screening, Interview, Offer, Hired, Rejected, Withdrawn plus one demo custom stage), the **Add Stage** button and the Pipeline Flow Preview underneath
> **Highlight:** The **Add Stage** button
> **Data:** demo data only

2. Go to **Settings → Candidate XP** and set the **Stage SLA Timers**: the maximum number of days a candidate should stay in each stage. Breached SLAs trigger alerts, and the Pipeline's **Stages** tab shows who is past the target.
3. Go to **Settings → Automations**. Under **Automation Rules**, click **Create Rule** (or start from a template). Give the rule a name, pick **When (Trigger)** (for example **Time in Stage Exceeded**, **Candidate Inactive**, **SLA Breached** or **Stage Changed**) and **Then do (Action)** (for example **Send Email**, **Move Stage**, **Notify Team** or **Trigger AI Screening**).

![[c-ch04-automation-rules-builder.png]]

> [!screenshot] Screenshot needed: Create Automation Rule dialog (c-ch04-automation-rules-builder.png)
> **Screen:** /dashboard/business/settings?tab=automations → Create Rule
> **Show:** The Create Automation Rule dialog with Rule Name filled in, When (Trigger) set to Time in Stage Exceeded with "After how many days?" showing, and Then do (Action) set to Notify Team
> **Highlight:** The trigger and action fields
> **Data:** demo data only

4. For rules that apply to one requisition only, open that job's **Pipeline → Auto-Pilot** tab. Auto-Pilot rules act when a card enters a stage, sits too long, or gets scored.
5. Cross-requisition metrics flow through to the analytics surface covered in [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14]].

Don't go wild with custom stages on day one. Start with the default stages, find the actual gaps from a month of running real reqs, then add the stages you genuinely need. Stages are easy to over-engineer.

## Draft the job description with AI

### AI JD Writer

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/ai-writer](https://www.sebenzahub.co.za/dashboard/business/ai-writer), in the **Post Jobs** sidebar group. The page is called **AI Job Description Writer**.

**What it does.** You fill in a brief (job title, seniority, department, industry, location, employment type, work arrangement, tone, audience, length and skills) and the AI writes the description. Three buttons at the top start a draft: **New JD**, **Import & enhance** (improve a description you already have) and **Three variations**. Each draft then has tabs to improve it: **Brief**, **Description**, **Scores & bias**, **Readability**, **Forecast**, **Personas & objections**, **Competitors & tone**, **Channels**, **Versions & compare**, **AI review & sections**, **Languages** and **Interview kit**. Your saved drafts are on **Drafts**. If your **Brand Voice** profile is active (covered in [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11]]), the AI writes in that voice.

> [!screenshot] Screenshot needed: AI Job Description Writer with a draft open
> **Screen:** /dashboard/business/ai-writer
> **Show:** The page head with the eyebrow "Business · AI JD Writer" and the **New JD**, **Import & enhance** and **Three variations** buttons, with a demo draft open on the Description tab and the tab strip visible
> **Highlight:** The **New JD** button and the tab strip
> **Data:** demo data only

**When to use it.** When you're spinning up a new requisition and don't have a maintained JD library — most corporates don't, even when they think they do. Treat the output as a strong first draft your hiring manager edits, not a final document.

**Hand it to a job.** When the draft is ready, click **Use in a job** (on the Brief tab) or **Create the job from this draft**. The Jobs create pane opens with the title, sections and brief filled in. It's a copy: changing the draft afterwards doesn't change the job.

## Configure screening criteria

### Screening Roles

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles), in the **Screen & Evaluate** sidebar group. See also [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7]].

**What it does.** A screening role holds the criteria the AI ranks candidates against: must-have skills, nice-to-have skills, knockouts and scoring weights. Set one up per role, or per family of roles you fill often, so the whole team screens the same way. A screening role stands on its own; you add candidates to it and screen them there (Chapter 7).

**When to use it.** Set it up when you publish a role you expect a lot of applications for. Saving a role scores nobody and tells nobody; nothing happens until you add candidates.

**How to use it.**

1. Open Screening Roles and click **Create Screening Role**.
2. Fill in the **Job title**, **Urgency**, **Description**, **Department** and **Location**. Click **AI generate criteria** to have the AI suggest the criteria from the title and description.
3. Review the **Must-have skills** (at least one is required), **Nice-to-have skills**, **Knockouts** and **Scoring weights** (**Must-have skills**, **Nice-to-have skills**, **Experience relevance** and **Overall quality**, which must total 100%). Click **Create role**.

> [!screenshot] Screenshot needed: Create a screening role
> **Screen:** /dashboard/business/screening-roles → Create Screening Role
> **Show:** The "Create a screening role" slip with Job title, Urgency, Description, Department and Location filled in, the must-have and nice-to-have skills, and the **AI generate criteria** and **Create role** buttons
> **Highlight:** The **AI generate criteria** button
> **Data:** demo data only

**Screening questions on the job.** Separately, the job's create pane has **Screening questions** on its **Apply** tab, where you can type yes/no questions and tick **Must answer Yes**. Today these are recorded on the posting only: applicants are not asked them yet, and nobody is knocked out automatically.

## Distribute the role

### Content Repurpose

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose), in the **Communication & Automation** sidebar group, next to Brand Voice — see also [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11]].

**What it does.** Pick one of your job postings under **Generate Channel Content** and click **Generate All**. The AI writes four versions from the job's details: **WhatsApp**, **LinkedIn**, **Email** (subject and body) and **SMS**. Each tab has a copy button so you can paste the text where you need it.

> [!screenshot] Screenshot needed: Content Repurpose results
> **Screen:** /dashboard/business/content-repurpose
> **Show:** A demo job picked in "Select a job posting", the **Generate All** button, and the generated content with the WhatsApp, LinkedIn, Email and SMS tabs, WhatsApp open
> **Highlight:** The channel tabs and a copy button
> **Data:** demo data only

**When to use it.** Every time you publish a role you intend to push beyond the career page. Saves the recruiter an hour of reformatting. Read each version before you post it.

## Checklist

- [ ] You know your plan's job-post limit and how many pipeline stages and automation rules it includes
- [ ] You've created, saved and published your first job
- [ ] The Brand Voice profile is set so the AI JD Writer produces on-brand copy (configured in Chapter 11)
- [ ] A screening role exists for each role family you fill often
- [ ] Your pipeline stages, SLA timers and any automation rules are set in Settings
- [ ] Content Repurpose has been used for any role distributed beyond the career page

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Jobs and the create pane | [https://www.sebenzahub.co.za/dashboard/business/jobs](https://www.sebenzahub.co.za/dashboard/business/jobs) |
| 2 | Pipeline stages, SLA timers, automation rules | Settings → Pipeline, Candidate XP, Automations |
| 3 | AI JD Writer | [https://www.sebenzahub.co.za/dashboard/business/ai-writer](https://www.sebenzahub.co.za/dashboard/business/ai-writer) |
| 4 | Screening Roles | [https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles) |
| 5 | Content Repurpose | [https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose) |

## Next chapter

[[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]

## References

- [[02-concepts/application-lifecycle]] — Candidate lifecycle and stage model
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11 — Communication and automation]]
- [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[03-workflows/business-journey]] — End-to-end corporate hiring journey
