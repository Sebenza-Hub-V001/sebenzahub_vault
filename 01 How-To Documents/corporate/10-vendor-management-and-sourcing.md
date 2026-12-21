---
title: "Chapter 10 — Vendor management and sourcing"
type: concept
created: 2026-04-20
updated: 2026-12-21
tags: [how-to, corporate, vendor-management, agencies, placements, sourcing, talent-crm, candidate-import, candidate-comparison]
status: active
user-types: [business]
---

# Chapter 10 — Vendor management and sourcing

You don't only hire from people who apply. The **Vendor & Sourcing** sidebar group covers the two places candidates come from outside the inbound flow: the recruitment agencies you contract, and the long-running Talent CRM you're building from past applicants and outbound research.

The pages you'll use:

- **Vendor Management** ([https://www.sebenzahub.co.za/dashboard/business/vendors](https://www.sebenzahub.co.za/dashboard/business/vendors)) — your agency list, their SLA and fee terms, the placements each one made, and a performance score.
- **Talent CRM** ([https://www.sebenzahub.co.za/dashboard/business/talent-crm](https://www.sebenzahub.co.za/dashboard/business/talent-crm)) — the durable database of contacts worth engaging with over time.

> [!screenshot] Screenshot needed: Vendor & Sourcing sidebar group
> **Screen:** /dashboard/business/vendors (sidebar open)
> **Show:** The business sidebar with the Parallel Tracks section expanded and the Vendor & Sourcing group open, showing Vendor Management and Talent CRM
> **Highlight:** The two items in the Vendor & Sourcing group
> **Data:** demo data only

## Manage your external agencies

### Vendor Management — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/vendors](https://www.sebenzahub.co.za/dashboard/business/vendors), in the **Vendor & Sourcing** sidebar group, labelled **Vendor Management**.

**What this feature is.** Vendor Management is the list of every external recruitment agency you work with. The page header says what it does: track agencies, record placements, compute fees, and score vendor performance against SLAs. Each vendor card holds the vendor's terms (contract type, time-to-fill SLA, guarantee period, and fee) and a performance summary: **Score**, **Placements**, **Avg TTF** (average time to fill) and **Total fees**.

**Why it matters.** When every agency's results sit side by side, it's much easier to see which ones deliver and which ones don't. Fees are worked out from the terms you set, so the invoice amount for a placement is never a guess.

**How to use it.**

1. Click **Add Vendor** (top right) for each agency you currently engage with. The **Add Vendor** dialog asks for:
   - **Vendor name** (required).
   - **Contact email**.
   - **Contract type** (a free-text field; it starts as "contingency").
   - **SLA — Time to fill (days)** (starts at 30).
   - **Guarantee period (days)** (starts at 90).
   - **Fee % of annual salary** (starts at 18) **OR flat fee (ZAR)**. Fill in one or the other; typing a flat fee clears the percentage.

   Click **Add vendor** to save. The terms you set here are used to price every placement for this vendor.

> [!screenshot] Screenshot needed: Add Vendor dialog
> **Screen:** /dashboard/business/vendors → Add Vendor
> **Show:** The Add Vendor dialog with Vendor name, Contact email, Contract type, SLA — Time to fill (days), Guarantee period (days), Fee % of annual salary and OR flat fee (ZAR) filled in, and the Add vendor button
> **Highlight:** The fee fields (percentage or flat fee)
> **Data:** demo data only

2. When an agency places someone, click **Record placement** on that vendor's card. The **Record Placement** dialog asks for **Candidate name** (required), **Job title**, **Sourced on** (required), **Placed on**, and **Annual salary (ZAR)**. The fee is computed automatically from the vendor's contract terms.
3. Click **Show history** on a vendor card to see its placements. Each row shows the candidate, job title, placement status, invoice status, the sourced and placed dates, and the fee. Where a fee was computed, a download icon gives you the placement's invoice as a PDF.

![[c-ch07-agency-performance-comparison.png]]

> [!screenshot] Screenshot needed: Vendor cards with performance summary (c-ch07-agency-performance-comparison.png)
> **Screen:** /dashboard/business/vendors
> **Show:** Two or three vendor cards, each with name, status and contract-type badges, the SLA / fee / guarantee line, and the four-column summary (Score, Placements, Avg TTF, Total fees); one card expanded with Show history so its placement rows are visible
> **Highlight:** The Score column and the Record placement button
> **Data:** demo data only

4. Use the four numbers on each card for your quarterly vendor review.

**How the score works.** A vendor's score (out of 100) combines two things: how many placements stayed (retention) and how many were filled inside the SLA. The score only appears when there is enough data:

- A vendor with no SLA shows **Not scored** ("A vendor needs an SLA to get a score").
- A vendor with too few placements that have a final outcome shows **Not enough data**, with its retention and on-SLA rates listed underneath instead.
- A vendor whose on-SLA rate drops below 80% gets a red **SLA breach** badge.

**POPIA across vendors.** Every agency you engage is processing your candidate data on your behalf, which makes them an "Operator" under POPIA. Your agreement with each agency needs to include the standard Operator obligations. Vendor Management does not store those agreements; keep them with your contracts (the POPIA page's **DPAs** tab in [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]] is one place to record them). See [[02-concepts/compliance]] for the underlying POPIA model.

## Build a long-running talent CRM

### Talent CRM — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/talent-crm](https://www.sebenzahub.co.za/dashboard/business/talent-crm), in the **Vendor & Sourcing** sidebar group.

**What it does.** Talent CRM is the durable database of people worth staying in touch with over time: silver-medallists from previous interview rounds, contacts from outbound research, referrals that didn't have an open role at the time, alumni you'd consider rehiring. The page has five tabs: **Overview**, **Contacts**, **Pipeline**, **Revenue** and **Network**.

**Why it matters.** The application database (covered in [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6]]) is reactive: it captures who shows up. The Talent CRM is the proactive layer where you keep relationships with candidates worth the long game. For senior, scarce-skill and executive roles, this warm pool is often where the hire comes from.

The buttons along the top of the page are **Smart Match**, **Enrich All**, **Import**, **Export** and **Add Contact**.

> [!screenshot] Screenshot needed: Talent CRM overview
> **Screen:** /dashboard/business/talent-crm → Overview tab
> **Show:** The page header with Smart Match, Enrich All, Import, Export and Add Contact buttons, the five tabs, and the four stat cards (Total Contacts, Contacted (30d), Recently Contacted, Needs Attention)
> **Highlight:** The Needs Attention card
> **Data:** demo data only

A contact record holds:

- **Status** — one of Lead, Contacted, Engaged, Qualified, Nurturing, Client, Placed or Inactive
- **Engagement** — Hot, Warm, Cooling, Cold or Not contacted
- **Tags** — searchable labels (skills, fit, location)
- **Notes** and **Custom Fields** — your private observations
- **Pipeline Stage** — where the contact sits on the CRM's own pipeline
- **Activity Timeline** — every call, email, meeting or note you log with **Log Activity** (types include Phone Call, Email, Meeting, Note, LinkedIn, SMS/WhatsApp, Interview, Referral, Follow-up and Offer Sent)
- **Total Activities**, **Last Contact** and **Added** dates

From a contact record you can also click **Edit**, **AI Insights**, **Enrich** and **Autopilot** (the Nurture Autopilot, which asks for a nurture goal, how often to make contact, channels, maximum touchpoints and duration).

**How to use it.**

1. Add people with **Add Contact** (Full Name and Email are required; Phone, Source, Status, Tags, Notes and Custom Fields are optional), or bring in a spreadsheet with **Import** (see "Migrating data in and out" below).
2. Tag consistently: role family, seniority, location, scarce-skill flags. Tags are how you find the right people when a real role opens. On the **Contacts** tab you can search by name, email, phone, tags or notes, and filter by **Status**, **Source** and **Engagement**.
3. Keep a regular touch cadence with your high-value contacts. Log each touch with **Log Activity** so **Last Contact** stays accurate, or switch on **Autopilot** for a contact you want nurtured on a schedule.
4. When a relevant job opens, click **Smart Match**, pick the job under **Select a Job to Match Against**, and click **Find Matches**. Each match shows a percentage match, so the warm pool comes first.
5. POPIA still applies to everyone in the CRM. See [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]] for consent and retention controls.

![[c-ch10-talent-crm-record-view.png]]

> [!screenshot] Screenshot needed: Talent CRM contact record (c-ch10-talent-crm-record-view.png)
> **Screen:** /dashboard/business/talent-crm → open a contact from the Contacts tab
> **Show:** The contact header with status and engagement badges and tags, the Edit, AI Insights, Enrich and Autopilot buttons, the Total Activities / Last Contact / Added cards, Pipeline Stage, Notes, and the Activity Timeline with the Log Activity button
> **Highlight:** The Log Activity button
> **Data:** demo data only

### Auto-tag a candidate — _Tier: Standard_

**What this feature is.** On the **Candidates** page ([https://www.sebenzahub.co.za/dashboard/business/candidates](https://www.sebenzahub.co.za/dashboard/business/candidates)), each row has an **Auto-tag…** quick action. It opens a sheet titled "Auto-tag" with the person's name; the AI reads that person's record and adds classification tags to it. It runs only when you ask it to, one candidate at a time, and it sits behind the AI consent check.

**Why it matters.** Manual tagging gets skipped by busy teams, which weakens search over time. Auto-tag does the first pass for you on the records that matter.

**How to use it.** Open the Candidates page, click **Auto-tag…** on a candidate's row, confirm, and review what it found. Add or fix tags yourself afterwards if needed.

![[c-ch10-auto-tag-candidate.png]]

> [!screenshot] Screenshot needed: Auto-tag sheet (c-ch10-auto-tag-candidate.png)
> **Screen:** /dashboard/business/candidates → Database tab → Auto-tag… on a row
> **Show:** The Auto-tag sheet for one candidate, after it has run, showing "What auto-tag found" and the tags added
> **Highlight:** The Auto-tag… quick action on the row
> **Data:** demo data only

### Side-by-side comparison — _Tier: Standard_

**What this feature is.** The **Compare** page ([https://www.sebenzahub.co.za/dashboard/business/comparison](https://www.sebenzahub.co.za/dashboard/business/comparison), in the **Screen & Evaluate** sidebar group) is titled **Candidate Comparison**. It puts two to six candidates on one job side by side, weighted the way the decision is actually being made.

**Why it matters.** Hiring managers need to defend their choice to panels and HR business partners. A shared comparison replaces a long debate with a view that shows the trade-offs explicitly, and the decision stays on record.

**How to use it.** Open Compare and click **New Comparison**. The panel walks through **Candidates**, **Scoring weights**, **Purpose & notes**, **Decision setup**, **Share** and **Analysis on save**. Pick two to six candidates on one job, then review them side by side. See [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7]] for the full screening toolkit.

![[c-ch10-side-by-side-comparison.png]]

> [!screenshot] Screenshot needed: Candidate Comparison (c-ch10-side-by-side-comparison.png)
> **Screen:** /dashboard/business/comparison
> **Show:** The Candidate Comparison page with its header, the New Comparison button, and a list of saved comparison cards; one comparison open showing candidates on one job side by side
> **Highlight:** The New Comparison button
> **Data:** demo data only

### A "candidate health" rhythm

Weekly, run two CRM reviews:

1. **Needs Attention check** (10 minutes) — on the Overview tab, the **Needs Attention** card counts contacts with no contact in 30+ days. Open the Contacts tab, sort by **Last Contact**, and send a quick "anything change for you?" to the high-value people at the top.
2. **Activity review** (10 minutes) — go through the contacts you spoke to this week and make sure each touch is logged with **Log Activity**, with a note on what to do next.

Twenty minutes per week. The TA teams that turn their database into a hiring advantage are the ones that do this steadily instead of treating the CRM as a one-time tool.

## How Vendor and CRM work together

A typical workflow on a new senior requisition:

1. **Open the Talent CRM** and run **Smart Match** against the new job, or filter the Contacts tab by tags. The contacts active recently are your immediate outreach list: no agency fee, no cold conversation.
2. **In parallel, brief the agencies** you trust for that role family. When one of them places someone, record the placement on their vendor card so the fee and their score stay accurate.
3. **Use Compare** when shortlists from both sources converge: a defensible decision, panel-ready.

## Find specific candidates fast

The business sidebar has no search page of its own. The old AI Search link ([https://www.sebenzahub.co.za/dashboard/business/ai-search](https://www.sebenzahub.co.za/dashboard/business/ai-search)) now opens the **Search** tab of the **Find Talent** page. That tab searches the people you already hold; nothing is fetched from LinkedIn or the open web. You can search by word match (free) or by meaning with AI, start from an open job, and keep **Saved searches**.

For day-to-day work inside the business dashboard, use the search and filters on the **Candidates** page and the **Contacts** tab of the Talent CRM.

![[c-ch10-ai-search-natural-language-results.png]]

> [!screenshot] Screenshot needed: Find Talent search (c-ch10-ai-search-natural-language-results.png)
> **Screen:** /dashboard/business/ai-search (opens Find Talent → Search)
> **Show:** The Search tab with a query typed, the "Word match · free" and "Search with AI" options, and a list of results
> **Highlight:** The Search with AI button
> **Data:** demo data only

## Migrating data in and out

The platform has to handle both arrival (you've just signed up with thousands of candidate records from your old system) and departure (an audit needs an export, or a candidate exercised their POPIA rights).

### Bulk import — _Tier: Standard_

**What this feature is.** Bulk import takes a spreadsheet of candidates, lets you map its columns to Sebenza Hub fields, checks for duplicates, and brings the rows in one go. It accepts .csv, .xlsx and .xls files up to 10 MB or 10,000 rows.

**Why it matters.** Teams switching from another system arrive with a spreadsheet of thousands of candidates. Without bulk import, the migration becomes a manual re-keying project that nobody finishes.

**How to use it.**

1. Open [https://www.sebenzahub.co.za/dashboard/business/candidates](https://www.sebenzahub.co.za/dashboard/business/candidates) and click **Import…** (spreadsheet or bulk CVs). The Talent CRM has its own **Import** button for CRM contacts.
2. Drop your CSV or Excel file on the upload area, or click to browse.
3. Map each **Source column** to a Sebenza Hub field under **Maps to** (or **Ignore** it), then click **Next: Preview**.

![[c-ch10-csv-bulk-import-mapping.png]]

> [!screenshot] Screenshot needed: Import column mapping (c-ch10-csv-bulk-import-mapping.png)
> **Screen:** /dashboard/business/candidates → Import… → From spreadsheet
> **Show:** The Import Candidates dialog on the mapping step, with the Source column, Sample value and Maps to columns, and the Next: Preview button
> **Highlight:** The Maps to dropdowns
> **Data:** demo data only

4. On the preview, check the duplicates and errors counts and choose what happens to duplicates: **Skip** (keep the existing record untouched, the safest), **Update** (merge the new values into the existing record) or **Create anyway**. Answer "Why may you hold these people's details?" so the reason for holding the data is on record.
5. Confirm and import. The result step shows how many rows were created, updated and skipped.

### Bulk export — _Tier: Standard_

**What this feature is.** **Export CSV** on the Candidates page downloads the candidate list as filtered. The Talent CRM's **Export** button does the same for CRM contacts.

**Why it matters.** Auditors and candidates who make a POPIA access request want the data back, and EE reporting cycles need export-ready data.

**How to use it.** Filter the list to what you need, then click **Export CSV** (Candidates) or **Export** (Talent CRM).

## Pro tips

- **Tags are the foundation.** Without tags, CRM search is weak. Agree a consistent tag vocabulary (e.g. `tech_stack:python`, `level:senior`, `location:cpt`) and use it across the team.
- **Notes should capture the why, not the what.** "Said no" is useless. "Said no, wants to stay another year for stock vesting, open after April" is gold a year from now.
- **Don't let CRM become busywork.** If you're spending more than 30 minutes a week on CRM hygiene, you're over-tracking.
- **Audit your tags every quarter.** "Cape Town" / "CPT" / "cape-town" all coexisting reduces search quality. Standardise periodically.
- **Set an SLA for every vendor.** Without one, a vendor can never get a score.

## Checklist

- [ ] Every active agency is on Vendor Management with its SLA, guarantee period and fee terms
- [ ] Every agency placement is recorded on the vendor's card so fees and scores are accurate
- [ ] Quarterly vendor review uses the Score, Placements, Avg TTF and Total fees on each card, not vibes
- [ ] Operator agreements with each agency are on file (see Chapter 12)
- [ ] Talent CRM has tags and a touch cadence for the senior / scarce-skill contacts you want to keep warm
- [ ] The Needs Attention count is checked weekly
- [ ] Compare is your default for shortlist-decision debriefs with hiring managers
- [ ] You know how to bulk import (CSV or Excel) and export (CSV) when you need to

## Features covered in this chapter

| # | Feature | Tier | Route |
|---|---------|------|-------|
| 1 | Vendor Management | Premium | [https://www.sebenzahub.co.za/dashboard/business/vendors](https://www.sebenzahub.co.za/dashboard/business/vendors) |
| 2 | Talent CRM | Premium | [https://www.sebenzahub.co.za/dashboard/business/talent-crm](https://www.sebenzahub.co.za/dashboard/business/talent-crm) |
| 3 | Auto-tag | Standard | _Auto-tag… on a Candidates row_ |
| 4 | Candidate Comparison | Standard | [https://www.sebenzahub.co.za/dashboard/business/comparison](https://www.sebenzahub.co.za/dashboard/business/comparison) |
| 5 | Find Talent search | — | _old link: [https://www.sebenzahub.co.za/dashboard/business/ai-search](https://www.sebenzahub.co.za/dashboard/business/ai-search)_ |
| 6 | Bulk import | Standard | _Candidates → Import… · Talent CRM → Import_ |
| 7 | Bulk export | Standard | _Candidates → Export CSV · Talent CRM → Export_ |

## Next chapter

[[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11 — Communication and automation]]

## References

- [[02-concepts/compliance]] — POPIA, B-BBEE, EE context
- [[02-concepts/ai-features]] — AI capabilities behind these tools
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]
- [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]
- [[01 How-To Documents/corporate/09-making-offers|Chapter 9 — Making offers]]
- [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11 — Communication and automation]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
- [[03-workflows/business-journey]] — End-to-end corporate hiring journey
