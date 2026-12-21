---
title: "Chapter 13 — Workforce and HR"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, workforce-planning, hris, internal-mobility, performance, succession, contract-workers, team-dna]
status: active
user-types: [business]
---

# Chapter 13 — Workforce and HR

The **Workforce & HR** sidebar group is everything that sits above and around the job post: where your employee data comes from, how headcount gets planned, how internal candidates compete for roles, how performance is recorded, how successors are identified, and how contract staff are tracked. Seven pages.

The pages you'll use:

- **HRIS** ([https://www.sebenzahub.co.za/dashboard/business/hris-integration](https://www.sebenzahub.co.za/dashboard/business/hris-integration)) — sync your employee directory from your HRIS.
- **Workforce Planning** ([https://www.sebenzahub.co.za/dashboard/business/workforce-planning](https://www.sebenzahub.co.za/dashboard/business/workforce-planning)) — planning scenarios, headcount and budget, and AI projections.
- **Internal Job Board** ([https://www.sebenzahub.co.za/dashboard/business/internal-job-board](https://www.sebenzahub.co.za/dashboard/business/internal-job-board)) — promote roles to existing employees, with eligibility rules and manager approval.
- **Performance** ([https://www.sebenzahub.co.za/dashboard/business/performance](https://www.sebenzahub.co.za/dashboard/business/performance)) — employee performance records, goals and feedback.
- **Succession** ([https://www.sebenzahub.co.za/dashboard/business/succession-planning](https://www.sebenzahub.co.za/dashboard/business/succession-planning)) — successors for critical roles on a 9-box grid.
- **Contract Workers** ([https://www.sebenzahub.co.za/dashboard/business/contract-workers](https://www.sebenzahub.co.za/dashboard/business/contract-workers)) — contractors, freelancers and temporary staff.
- **Team DNA** ([https://www.sebenzahub.co.za/dashboard/business/team-dna](https://www.sebenzahub.co.za/dashboard/business/team-dna)) — AI tools that profile a team and what makes hires succeed in it.

> [!screenshot] Screenshot needed: Workforce & HR sidebar group
> **Screen:** /dashboard/business/workforce-planning (sidebar open)
> **Show:** The Workforce & HR group expanded, listing HRIS, Workforce Planning, Internal Job Board, Performance, Succession, Contract Workers and Team DNA
> **Highlight:** The group heading
> **Data:** demo data only

## Wire to your HRIS

### HRIS Integration — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/hris-integration](https://www.sebenzahub.co.za/dashboard/business/hris-integration), in the **Workforce & HR** sidebar group, labelled **HRIS**. The page is titled **HRIS Integrations**.

**What this feature is.** HRIS Integration syncs your employee directory from your HRIS into Sebenza Hub. **BambooHR** is fully wired. **Workday**, **SAP SuccessFactors** and **Sage People** appear in the provider list marked "(coming soon)".

**Why it matters.** With your employee list in Sebenza Hub, internal mobility, succession and workforce planning start from the real people in your organisation rather than a hand-typed list.

**How to use it.**

1. Open HRIS and click **Add Connection**.
2. In the **Add HRIS Connection** dialog, choose the **Provider**. For BambooHR, enter your **BambooHR API key** (from BambooHR → API Keys) and **Company subdomain** (for example "acme" from acme.bamboohr.com), then save.

![[c-ch08-hris-integration-config.png]]

> [!screenshot] Screenshot needed: Add HRIS Connection dialog (c-ch08-hris-integration-config.png)
> **Screen:** /dashboard/business/hris-integration → Add Connection
> **Show:** The Add HRIS Connection dialog with the Provider dropdown open (BambooHR, plus Workday, SAP SuccessFactors and Sage People marked "coming soon"), and the BambooHR API key and Company subdomain fields
> **Highlight:** The Provider dropdown
> **Data:** demo data only

3. On the connection card, click **Test** to check the credentials, then **Sync now** to pull your employees.
4. Click the people icon on the card to see **Synced employees**, each marked Active or Terminated. Run **Sync now** again whenever you need a fresh copy.

## Plan the workforce

### Workforce Planning — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/workforce-planning](https://www.sebenzahub.co.za/dashboard/business/workforce-planning), in the **Workforce & HR** sidebar group.

**What this feature is.** Workforce Planning is where you create and manage planning scenarios. Each plan card shows its status (draft or active), the fiscal year, headcount (current → planned) and total budget. A plan's detail view shows **Headcount and budget** (department, period, current, planned and approved headcount, net new hires, total budget and spent) and its **Roles**. Below the plans, **AI Scenario Modeling** generates projections, scenarios and risks from your plans.

**Why it matters.** Hiring without a plan produces two failure modes that cost real money: overspend (hiring above plan) and capacity gaps (under-hiring because nobody noticed the plan needed revising). Keeping the plan in the same system as your hiring makes the gap visible.

**How to use it.**

1. Click **Create Plan**. In **Create Workforce Plan**, give it a **Plan Name** (for example "Q3 2026 Expansion") and **Notes** describing the scenario and its objectives, then click **Create Plan**. New plans start as drafts for the current fiscal year.

![[c-ch09-workforce-planning-dashboard.png]]

> [!screenshot] Screenshot needed: Workforce Planning plans (c-ch09-workforce-planning-dashboard.png)
> **Screen:** /dashboard/business/workforce-planning
> **Show:** The Workforce Planning header with the Create Plan button, two plan cards (one draft with an Activate button, one active) showing headcount and budget, and the AI Scenario Modeling card below
> **Highlight:** The Activate button on the draft plan
> **Data:** demo data only

2. Click **View** on a plan to see its headcount, budget and roles.

![[c-ch09-headcount-forecast-chart.png]]

> [!screenshot] Screenshot needed: Workforce plan detail (c-ch09-headcount-forecast-chart.png)
> **Screen:** /dashboard/business/workforce-planning → View on a plan
> **Show:** The plan detail with the Headcount and budget section (Department, Period, Current headcount, Planned headcount, Approved headcount, Net new hires, Total budget, Spent) and the Roles list
> **Highlight:** Planned headcount versus current headcount
> **Data:** demo data only

3. When the plan is agreed, click **Activate**.
4. Click **Run AI Model** under **AI Scenario Modeling**. The results show **Projections**, **Scenarios**, **Risks** and an **Analysis**. Use them as a starting point for planning conversations with Finance, not as a forecast you commit to.
5. Review the plan monthly with the relevant business leaders.

**Forecasting accuracy.** First-year plans will be wrong. They always are. The point isn't a perfect forecast; it's a defensible plan that you update as reality differs from it.

## Run a real internal mobility programme

### Internal Job Board — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/internal-job-board](https://www.sebenzahub.co.za/dashboard/business/internal-job-board), in the **Workforce & HR** sidebar group.

**What this feature is.** The Internal Job Board promotes roles to existing employees. Each internal posting is based on one of your existing jobs and has a visibility rule, a minimum tenure, an eligibility window, and an optional manager-approval gate. The page has two tabs: **Postings** and **Applications**.

**Why it matters.** Internal mobility programmes that live in a policy document produce three failure modes: employees don't know what's open, managers find out their report applied elsewhere from the offer letter, and HR can't report on internal hires. A dedicated board makes the programme real. It's also one of the cheapest ways to lift retention.

**How to use it.**

1. Click **New Internal Posting**.
2. Pick the **Source job** (the existing job to promote internally).
3. Set **Visibility**: **All employees**, **Same department only** or **Management only**.
4. Set **Min tenure (months)** (employees must have been with you at least this long) and **Eligibility window (days)** (the posting closes itself after this many days).
5. Switch on **Require manager approval** if an applicant's manager must approve before the application goes ahead. Click **Create posting**.

![[c-ch06-internal-job-board-list.png]]

> [!screenshot] Screenshot needed: Internal Job Board postings (c-ch06-internal-job-board-list.png)
> **Screen:** /dashboard/business/internal-job-board → Postings tab
> **Show:** The Internal Job Board header with New Internal Posting, the Postings and Applications tabs, and a list of internal postings with their visibility, tenure and window details (one marked "Window expired")
> **Highlight:** The New Internal Posting button
> **Data:** demo data only

6. On the **Applications** tab, applications waiting for manager approval show **Approve** and **Reject**. Rejecting needs a **Reason** for the audit trail; you can add optional notes either way.
7. Run a quarterly review of internal versus external hires. If very few hires are internal, the programme has a discoverability problem (employees don't know what's posted) or a credibility problem (employees who applied before felt punished for it). Both are fixable.

**The credibility test.** The first internal applicant who feels they were treated worse than an external candidate will tell five colleagues, and the programme dies. Train hiring managers explicitly: internal candidates get a real interview, real feedback and real follow-through.

## Record performance

### Performance — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/performance](https://www.sebenzahub.co.za/dashboard/business/performance), in the **Workforce & HR** sidebar group. The page is titled **Performance Management**.

**What this feature is.** Performance tracks employee performance records, goals and feedback. Each record has the employee, the review period, an overall rating (Needs Improvement, Below Expectations, Meets Expectations, Exceeds Expectations or Outstanding), goals, feedback, and an optional **Source of Hire**. **Get AI Insights** generates performance trends, at-risk employees and a team health score.

**Why it matters.** Most hiring tools stop at the offer letter. Recording the **Source of Hire** on each performance record lets you start asking which channels produce your strongest performers.

**How to use it.**

1. Click **Add Record**. In **Add Performance Record**, enter the **Employee Name**, **Review Period** (for example "Q1 2026"), **Overall Rating**, **Goals** (one per line), **Feedback** and, if you know it, **Source of Hire** (for example "LinkedIn" or "Internal Referral"). Click **Save Record**.
2. The table lists each record with Employee, Period, Rating and Source of Hire. Click **View** to read the goals and feedback.

![[c-ch06-performance-management-review.png]]

> [!screenshot] Screenshot needed: Performance Management records (c-ch06-performance-management-review.png)
> **Screen:** /dashboard/business/performance
> **Show:** The Performance Management header with Add Record, the records table (Employee, Period, Rating, Source of Hire, Actions), and the AI insights card with Team Health Score, Trends and At-Risk Employees after Get AI Insights has run
> **Highlight:** The Source of Hire column
> **Data:** demo data only

3. Click **Get AI Insights** once you have a few records. Read the **Team Health Score**, **Trends** and **At-Risk Employees** as prompts for a conversation, not as verdicts.

**This is a long game.** Performance data becomes useful after a full review cycle. On day one the page is empty. Start recording now and the picture builds.

## Build a succession pipeline

### Succession Planning — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/succession-planning](https://www.sebenzahub.co.za/dashboard/business/succession-planning), in the **Workforce & HR** sidebar group, labelled **Succession**.

**What this feature is.** Succession Planning identifies successors for critical roles. You create a plan per critical role, then run regular talent reviews that plot each successor candidate on a 9-box grid (performance × potential) and record their readiness. The page has two tabs: **Plans** and **9-Box Grid**.

**Why it matters.** Sudden senior exits are a board-level risk. A succession plan that lives in a Word document decays the moment the org chart changes. A live plan with a review cadence gives you a real answer when the board asks "if your CFO leaves tomorrow, what happens?"

**How to use it.**

1. Identify your **critical roles**: every C-level, every direct report to the CEO, and any specialist role with a single point of failure.
2. For each one, click **New Plan**. In **New Succession Plan**, enter the **Position title** (required), **Current holder**, **Risk level** (Low, Medium or High) and **Review cadence (months)**.
3. On the plan, click **Run review**. In **Run Talent Review**, enter the **Candidate name** (required) and **Candidate email**, rate their **Performance** and **Potential**, set **Readiness** (**Ready now**, **1–2 years**, **3+ years** or **Not a fit**), add **Development notes**, and click **Record review**. Repeat for each potential successor.

![[c-ch06-succession-planning-chart.png]]

> [!screenshot] Screenshot needed: 9-Box Talent Grid (c-ch06-succession-planning-chart.png)
> **Screen:** /dashboard/business/succession-planning → 9-Box Grid tab
> **Show:** The 9-Box Talent Grid with successor candidates plotted in boxes such as Stars, High Potentials and Core Players, each with a readiness badge
> **Highlight:** The Stars box
> **Data:** demo data only

4. Keep to the review cadence. A plan past its cadence shows **Review overdue**. Use **Show history** on a plan to see past reviews.
5. When a critical role opens, run the succession plan first. The successor either gets the role, gets a development plan toward it, or you learn nobody is actually ready and go external.

**Honest tradeoffs.** Succession planning produces uncomfortable conversations: people identified as successors expect promotion timelines; people *not* identified find out and react. Decide your transparency policy before you start.

## Track contract workers

### Contract Workers — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/contract-workers](https://www.sebenzahub.co.za/dashboard/business/contract-workers), in the **Workforce & HR** sidebar group.

**What this feature is.** Contract Workers is the register of your contractors, freelancers and temporary staff. Each worker has a name, worker type, start date, end date (or "Ongoing"), hourly rate in ZAR and status. **AI Contract Insights** generates renewal predictions and a cost analysis.

**Why it matters.** Many SA corporates run permanent hiring in one system and contract staff in spreadsheets, with no single view of the total workforce. Keeping contract workers on the same platform gives you one place to answer "what's our contingent workforce, and when do the contracts end?"

**How to use it.**

1. If you're hiring for a contract role, set the job's employment type when you post it ([[01 How-To Documents/corporate/05-posting-jobs|Chapter 5]]): the options include Contract, Temporary, Freelance and Fixed-term.
2. To add someone to the register, click **Add Worker**. In **Add Contract Worker**, enter the **Full Name**, **Worker Type** (Contractor, Freelancer, Temporary Staff or Consultant), **Start Date**, **End Date (optional)**, **Hourly Rate (ZAR, optional)** and **Department (optional)**. Click **Add Worker**.

![[c-ch05-contract-worker-form.png]]

> [!screenshot] Screenshot needed: Add Contract Worker dialog (c-ch05-contract-worker-form.png)
> **Screen:** /dashboard/business/contract-workers → Add Worker
> **Show:** The Add Contract Worker dialog with Full Name, Worker Type, Start Date, End Date (optional), Hourly Rate (ZAR, optional) and Department (optional)
> **Highlight:** The Worker Type dropdown
> **Data:** demo data only

3. Use the table to see every worker with their type, dates, rate and status. Sort out renewals before end dates arrive.

![[c-ch05-contract-end-date-dashboard.png]]

> [!screenshot] Screenshot needed: Contract Workers register (c-ch05-contract-end-date-dashboard.png)
> **Screen:** /dashboard/business/contract-workers
> **Show:** The Contract Workers table (Name, Type, Start Date, End Date, Rate (ZAR/hr), Status) with a mix of worker types, one marked Ongoing, and the AI Contract Insights card with Renewal Predictions and Cost Analysis
> **Highlight:** The End Date column
> **Data:** demo data only

4. Click **AI Contract Insights** for **Renewal Predictions** and a **Cost Analysis**. Treat them as prompts; the renewal decision still needs the budget conversation in Workforce Planning above.

**Compliance reality.** SA labour law treats fixed-term and temporary employment differently from permanent (Section 198 of the Labour Relations Act, the labour broker rules, and the dependent-contractor tests). Sebenza Hub helps you keep track; it does not give legal advice or replace your labour law counsel. For the underlying compliance model see [[02-concepts/compliance]].

## Profile a team

### Team DNA — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/team-dna](https://www.sebenzahub.co.za/dashboard/business/team-dna), in the **Workforce & HR** sidebar group. The page is titled **Team DNA Intelligence Suite**: 18 AI tools to decode your team, match candidates, predict conflicts and make data-driven hiring decisions.

**What it does.** The tools include **Command Center**, **DNA Profiler**, **Candidate Match**, **JD Writer**, **Scenario Lab**, **Conflict Predictor**, **DNA Vault**, **Composition Map**, **Gap Analysis**, **Hiring Persona**, **Dynamics Sim**, **Succession Plan**, **Team Health**, **Role Evolution**, **Collaboration**, **Retention Radar**, **DNA Scorecard** and **Benchmark**. Two to start with:

- **DNA Profiler** — click **Build Team DNA Profile** after describing the **Role to Fill**, the team, successful past hires, team culture and current challenges. The AI returns the ideal candidate's traits, skill patterns, culture markers, success indicators, red flags and interview focus areas. Profiles are saved to your **DNA Vault**.
- **Composition Map** — add your team members (name, role, seniority, key skills, personality) with **Add Member**, choose the industry, and get a picture of roles and archetypes, seniority distribution, a skill heatmap and recommendations.

**Why it matters.** Most hiring decisions get made one role at a time, and the effect on the team is invisible until something breaks. Team DNA makes the team's shape visible before you brief the next hire.

**When to use it.**

- Annually as part of workforce planning: what does each team need to look like in 12 months?
- When briefing a senior or critical hire: it turns "we need a strong engineer" into "we need a strong engineer who deepens our payments expertise because the rest of the team is platform-leaning".
- Alongside Succession Planning.

> [!screenshot] Screenshot needed: Team DNA Profiler
> **Screen:** /dashboard/business/team-dna → DNA Profiler
> **Show:** The Team DNA Intelligence Suite header, the tool list, and the Build Team DNA Profile form (Role to Fill, Team Description, Successful Past Hires, Team Culture, Current Challenges) with a generated profile below it
> **Highlight:** The Build Team DNA Profile button
> **Data:** demo data only

## Checklist

- [ ] HRIS is connected (BambooHR), tested, and synced recently
- [ ] Workforce Planning has an active plan, reviewed monthly with business leaders
- [ ] Internal Job Board postings have a clear visibility rule, minimum tenure and manager-approval setting
- [ ] Performance records are being captured, with Source of Hire where known
- [ ] Critical roles each have a succession plan with reviews recorded and no "Review overdue" flags
- [ ] Every contractor, freelancer and temp is on the Contract Workers register with an end date where one exists
- [ ] Team DNA is used as input on senior hires

## Features covered in this chapter

| # | Feature | Tier | Route |
|---|---------|------|-------|
| 1 | HRIS Integration | Premium | [https://www.sebenzahub.co.za/dashboard/business/hris-integration](https://www.sebenzahub.co.za/dashboard/business/hris-integration) |
| 2 | Workforce Planning | Premium | [https://www.sebenzahub.co.za/dashboard/business/workforce-planning](https://www.sebenzahub.co.za/dashboard/business/workforce-planning) |
| 3 | Internal Job Board | Premium | [https://www.sebenzahub.co.za/dashboard/business/internal-job-board](https://www.sebenzahub.co.za/dashboard/business/internal-job-board) |
| 4 | Performance | Premium | [https://www.sebenzahub.co.za/dashboard/business/performance](https://www.sebenzahub.co.za/dashboard/business/performance) |
| 5 | Succession Planning | Premium | [https://www.sebenzahub.co.za/dashboard/business/succession-planning](https://www.sebenzahub.co.za/dashboard/business/succession-planning) |
| 6 | Contract Workers | Premium | [https://www.sebenzahub.co.za/dashboard/business/contract-workers](https://www.sebenzahub.co.za/dashboard/business/contract-workers) |
| 7 | Team DNA | Premium | [https://www.sebenzahub.co.za/dashboard/business/team-dna](https://www.sebenzahub.co.za/dashboard/business/team-dna) |

## Next chapter

[[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]

## References

- [[02-concepts/compliance]] — POPIA, B-BBEE, EE, and labour law context
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[03-workflows/business-journey]] — End-to-end corporate hiring journey
