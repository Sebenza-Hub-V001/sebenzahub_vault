---
title: "Chapter 1 — What Sebenza Hub is for corporates"
type: concept
created: 2026-04-20
updated: 2026-12-21
tags: [how-to, corporate, introduction, ats, hris, workforce-planning]
status: active
user-types: [business]
---

# Chapter 1 — What Sebenza Hub is for corporates

![[c-ch01-corporate-dashboard-hero.png]]

> [!screenshot] Screenshot needed: Corporate dashboard overview (c-ch01-corporate-dashboard-hero.png)
> **Screen:** /dashboard/business/home
> **Show:** The full Business dashboard: left sidebar with the "Hiring Path" and "Parallel Tracks" headers, the "Welcome, <first name>" header, the Getting Started checklist, the three Key Metrics tiles (Active Jobs, Total Applications, Avg Applications/Job) and the Quick Actions card
> **Highlight:** nothing
> **Data:** demo data only

Sebenza Hub is a South African recruitment platform built for three audiences: job seekers, recruitment agencies, and **corporate hiring teams**. As a **Corporate** customer — typically an enterprise of around 500+ employees with an in-house Talent Acquisition or HR function — you use it as your applicant tracking system, your internal mobility board, your vendor management layer for the agencies you contract, and your workforce-planning tool. It's where requisitions, candidates, hires, and headcount strategy all live in one place.

## Who Corporate is for

You should be using the Corporate product if you're at an organisation that:

- Runs **enterprise hiring in-house** with a TA or HR team responsible for end-to-end requisition management.
- Has an **HRIS** and wants its employee directory pulled into the platform. BambooHR is connected today; SAP SuccessFactors, Workday and Sage People show as "coming soon" on the HRIS page.
- Hires **at scale** — 50+ permanent hires a year, possibly mixed with a substantial contract workforce.
- Engages **multiple recruitment agencies** and needs a single place to manage POs, performance, compliance, and spend across them.
- Is subject to **SA compliance reality** — POPIA for candidate data, B-BBEE and Employment Equity for reporting.
- Needs **SSO, RBAC, and white-labelling** to satisfy IT, security, and brand teams before procurement will sign.

If you're a recruitment agency rather than an in-house team, you want the Recruiter product instead. If you're a small company without a dedicated TA team, the Recruiter product may also fit you better — Corporate is built around the assumption that you have multiple stakeholders (recruiters, hiring managers, HRBPs, interviewers) and a structured headcount-planning process.

## What problems Corporate solves

In one sentence: it replaces the four-tool stack most SA enterprises currently run — an ATS (Greenhouse / Lever / SmartRecruiters), a vendor-management spreadsheet, an HRIS sync nobody trusts, and a workforce-planning deck that gets rebuilt every quarter — with a single platform that does all four and was built for the SA regulatory context from the start.

Specifically:

- **Applicant tracking that scales.** Structured pipelines for every requisition, with custom stages, automation rules, SLA tracking, and cross-requisition reporting once you outgrow the defaults. See [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5]] through [[01 How-To Documents/corporate/09-making-offers|Chapter 9]].
- **Internal mobility as a first-class workflow.** A private internal job board with role-visibility rules, succession planning, and performance integration — closing the loop between who you hire, how they perform, and where they go next. See [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]].
- **Vendor management that recovers spend.** Centralised PO, performance, compliance, and payment tracking across the 5–10 agencies most enterprises use, plus a Talent CRM for the people you want to keep in touch with. The transparency alone typically recovers 5–10% of agency spend. See [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10]].
- **HRIS integration that doesn't lose data.** Sync your employee directory from your HRIS so people don't get re-keyed by hand. BambooHR is fully connected; other providers are marked "coming soon". See [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]].
- **Workforce planning aligned to budget.** Headcount forecasting, capacity modelling, and budget alignment integrated with the requisition system — so the plan and the execution share one source of truth. See [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]].
- **SA compliance built in.** POPIA-compliant candidate data handling, B-BBEE and EE reporting, and an immutable audit trail. See [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]].

![[c-ch01-three-user-types-diagram.png]]

> [!screenshot] Screenshot needed: The three account types (c-ch01-three-user-types-diagram.png)
> **Screen:** /onboarding (role picker)
> **Show:** The three role cards side by side: Job Seeker, Recruiter / Agency, and Business / Corporate, each with its subtitle and four feature lines
> **Highlight:** The Business / Corporate card
> **Data:** demo data only

## How Corporate differs from the Recruiter product

The Recruiter product is built for **agencies**: multiple corporate clients, fee structures, candidate marketing, trust-tier reputation, brand pages. The Corporate product is built for **a single organisation hiring for itself**: requisition workflow, internal mobility, employee performance integration, headcount planning, and vendor management of the agencies you buy *from*.

The two products share infrastructure (auth, communication, AI matching, compliance) but the dashboards, the data models, and the journeys are different. A Corporate account cannot post jobs to multiple "clients" — there is only one organisation. A Recruiter account cannot run an internal mobility board, because the candidates aren't its employees.

If your business model is genuinely both — for example, a large group with an in-house RPO function that also takes external clients — talk to Sebenza Hub directly rather than trying to force one product to do both jobs.

## Three things to know before you continue

1. **Sebenza Hub is built around South African compliance.** POPIA, B-BBEE, and Employment Equity are not optional add-ons — they shape how candidate data is stored, how demographic fields are captured, and what you can report. This is good news if you've been retrofitting US-built ATS software for SA reality.
2. **Your role locks once your company is set up.** When you sign up and choose **Business / Corporate**, you can still go back and change it until you set up a company, join one, or ask to join one. After that, you can't convert that login into a Recruiter or Individual account. Chapter 2 covers this before you click anything.
3. **The Corporate product is built around a multi-stakeholder team.** Almost every workflow assumes you have recruiters, hiring managers, HRBPs, and interviewers using the system — not a single admin. Set team members up properly in Chapter 3 before you try to run a requisition.

Every new Business account starts on the **Free** plan. You can upgrade from the **Billing** page whenever you're ready. Chapter 4 explains the plans and how to upgrade.

## What you'll be able to do by the end of this guide

By the time you finish:

- Set up your organisation, team, RBAC, SSO, and branding (Chapters 2–3).
- Understand the plans, any trial, and how to upgrade (Chapter 4).
- Run a requisition end-to-end: posting jobs, receiving applications, screening, interviewing, and offers (Chapters 5–9).
- Manage your external recruitment agencies and source from your Talent CRM (Chapter 10).
- Run multi-channel candidate communication and approval routing (Chapter 11).
- Operate POPIA, B-BBEE, EE, and the audit trail (Chapter 12).
- Run contract workers, internal mobility, performance, succession, and workforce planning (Chapter 13).
- Read your hiring data and ship reports to the board (Chapter 14).
- Stand up the internal Knowledge Base (Chapter 15).

## Checklist

- [ ] You understand Corporate is for in-house enterprise HR/TA teams, not agencies
- [ ] You know the card to choose at signup is **Business / Corporate**
- [ ] You're aware that your role locks once your company is set up
- [ ] You've accepted that the platform is built around a multi-stakeholder team

## Next chapter

[[01 How-To Documents/corporate/02-creating-your-account|Chapter 2 — Creating your account]]

## References

- [[01 How-To Documents/corporate/02-creating-your-account|Chapter 2 — Creating your account]]
- [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your organisation]]
- [[03-workflows/business-journey]] — The full corporate hiring journey
- [[02-concepts/compliance]] — POPIA, B-BBEE, Employment Equity context
