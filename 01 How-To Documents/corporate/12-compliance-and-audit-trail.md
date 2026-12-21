---
title: "Chapter 12 — Compliance and audit trail"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, compliance, popia, bbbee, employment-equity, audit-trail, wsp, s12h]
status: active
user-types: [business]
---

# Chapter 12 — Compliance and audit trail

SA hiring is a regulated activity. POPIA governs what you can do with candidate personal information; B-BBEE governs how the demographics of who you employ are scored against your scorecard; Employment Equity governs whether the demographics of who you hire match the plan you filed with the Department of Employment and Labour. None of these are optional. All of them assume you can produce evidence on request — not next quarter, today.

The **Compliance & Governance** sidebar group gives you four pages dedicated to that evidence: **POPIA**, **B-BBEE**, **Employment Equity** and **Audit Trail**. Two skills-compliance pages, **WSP / ATR** and **s12H Allowance**, sit in the **Learning & Development** group and are covered at the end of this chapter. None of these pages replaces your legal counsel or your B-BBEE verification agency — they capture and surface the data those parties need.

> [!screenshot] Screenshot needed: Compliance & Governance sidebar group
> **Screen:** /dashboard/business/popia-compliance (sidebar open)
> **Show:** The Compliance & Governance group expanded, listing POPIA, B-BBEE, Employment Equity and Audit Trail
> **Highlight:** The group heading
> **Data:** demo data only

## POPIA Compliance

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/popia-compliance](https://www.sebenzahub.co.za/dashboard/business/popia-compliance), in the **Compliance & Governance** sidebar group, labelled **POPIA**. The page is titled **POPIA Compliance Centre**.

**What it does.** Centralises the POPIA controls that touch personal data. The page has twelve tabs:

- **Dashboard** — an overall POPIA compliance score, the eight conditions of lawful processing, a deadline tracker, a risk scanner and a readiness checklist.
- **Consents** — every consent record. **Record Consent** ties a consent to a candidate (or an email), with the consent type and text. Reusable consent text lives under **Consent Templates**.
- **DSARs** — data subject access requests under POPIA sections 23–25, which must be answered within 30 days. **New DSAR** logs a request. Completing a deletion request runs the erasure, and it cannot be undone.
- **Retention** — retention policies (POPIA section 14). **Add Policy** sets a policy name, a retention period in days and an **Auto-delete data after retention period** switch.
- **Data Map**, **Breaches**, **PIAs** (privacy impact assessments), **Training** and **Complaints**.
- **DPAs** — data processing agreements with third-party processors (POPIA sections 20–21). This is where you record the Operator agreements with agencies, background-check providers, your HRIS and other processors.
- **Officers** — your Information Officer and deputies.
- **Filings** — regulatory filings.

It's the page you open when the Information Regulator asks "show me your POPIA controls".

**When to use it.**

- **At setup.** Appoint your Information Officer on **Officers**, add your retention policies on **Retention**, and record the processor agreements you already have on **DPAs**.
- **On every DSAR.** Candidates have the right to ask what data you hold and request deletion. Log the request on **DSARs** and work it through to completion; the record is your evidence that you did.
- **Quarterly.** Review **DPAs** against your live integrations. Any new vendor that receives candidate data needs an agreement on file before they start processing.

![[c-ch12-popia-compliance-console.png]]

> [!screenshot] Screenshot needed: POPIA Compliance Centre dashboard (c-ch12-popia-compliance-console.png)
> **Screen:** /dashboard/business/popia-compliance → Dashboard tab
> **Show:** The POPIA Compliance Centre header, the tab row (Dashboard, Consents, DSARs, Retention, Data Map, Breaches, PIAs, Training, Complaints, DPAs, Officers, Filings), the Overall POPIA Compliance Score and the summary cards
> **Highlight:** The DSARs and DPAs tabs
> **Data:** demo data only

## B-BBEE

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/bbbee](https://www.sebenzahub.co.za/dashboard/business/bbbee), in the **Compliance & Governance** sidebar group. The page is titled **B-BBEE Compliance Hub**.

**What it does.** B-BBEE scoring is multi-element: Ownership, Management Control, Skills Development, Enterprise & Supplier Development, Socio-Economic Development and Preferential Procurement. The hub holds your scorecard and the evidence behind it. On your first visit, click **Get Started** under "Set Up Your B-BBEE Scorecard"; after that, **Edit Scorecard** updates it. The Overview shows your health score, total score, certificate expiry, a compliance checklist and smart recommendations, and it warns you about possible fronting risks. Other tabs include **Simulator**, **Checklist**, **Fronting**, **Risk**, **Calendar**, **Committee**, **Vault** (documents), **Certs**, **Ownership**, **Suppliers**, **Skills**, **SED**, **Plans**, **AI Strategy**, **Forecast** and **Report**.

**When to use it.**

- **Annually, ahead of verification.** Keep the certificate, scorecard and supporting documents current in the hub so you can hand your verification agency what they ask for.
- **Quarterly.** Use **Simulator** and **Forecast** to see whether your plans keep you on the level you're targeting. If you're slipping, that's the trigger to adjust while there's still time.

![[c-ch12-bbbee-management-control-projection.png]]

> [!screenshot] Screenshot needed: B-BBEE Compliance Hub (c-ch12-bbbee-management-control-projection.png)
> **Screen:** /dashboard/business/bbbee → Overview tab
> **Show:** The B-BBEE Compliance Hub header with Edit Scorecard, the tab row, the health score, total score and certificate expiry cards, and the compliance checklist
> **Highlight:** The Simulator and Forecast tabs
> **Data:** demo data only

## Employment Equity

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/employment-equity](https://www.sebenzahub.co.za/dashboard/business/employment-equity), in the **Compliance & Governance** sidebar group.

**What it does.** Manages your EE work end to end: EEA2 workforce profiles, EEA4 income differentials, barrier analysis, action plans and reporting to the Department of Employment and Labour. The tabs are **Dashboard**, **Workforce Profile**, **Gap Analysis**, **Action Plans**, **Barriers**, **AA Measures**, **Income (EEA4)**, **Skills Dev (EEA2-D)**, **Consultations**, **AI Insights**, **Simulator**, **Pipeline**, **EE Composition**, **EE Setup**, **Trends** and **Compliance**. The workforce profile counts people per occupational level (Top Management through Unskilled) by race, gender, foreign nationals and disability, and can be exported as a PDF or CSV. The dashboard reminds you of the 15 January submission deadline.

**When to use it.**

- **Once a year, at plan setup.** Use **EE Setup**, **Workforce Profile** and **Action Plans** to capture your plan and its targets per occupational level. Record EE Committee meetings on **Consultations**.
- **Monthly.** Review actuals against plan on **Gap Analysis** and **Pipeline**. The Diversity view in [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14]] is the operational lens; this page is the regulatory lens. They should agree.
- **At report submission time.** Complete **Workforce Profile** (EEA2) and **Income (EEA4)**, check the **Compliance** tab's checklist, and compare the figures to what you'd report manually before you submit.

![[c-ch12-employment-equity-plan-actuals.png]]

> [!screenshot] Screenshot needed: Employment Equity workforce profile (c-ch12-employment-equity-plan-actuals.png)
> **Screen:** /dashboard/business/employment-equity → Workforce Profile tab
> **Show:** The Employment Equity header, the tab row, and the workforce profile grid by occupational level and demographic group, with the export buttons
> **Highlight:** The Income (EEA4) tab
> **Data:** demo data only

## Audit Trail

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/audit-trail](https://www.sebenzahub.co.za/dashboard/business/audit-trail), in the **Compliance & Governance** sidebar group. Only your organisation's owners and admins see this menu item. Anyone else who opens the link sees "The audit trail is for owners and admins".

**What it does.** A log of consequential actions across the platform: who logged in, who created or edited a job, who moved a candidate, who exported data, who changed a setting or permission. Each entry is timestamped and attributed to a user, with a severity and a risk score. The page has eight tabs:

- **Overview** — total events, high-risk and critical counts, an activity timeline and breakdowns by severity, category and device.
- **Activity Feed** — the searchable log. Filter by severity, category and entity (Jobs, Candidates, Applications, Users, Offers, Settings), sort newest or oldest, and export as **CSV** or **JSON**.
- **Anomaly Detection** — **Run Scan** looks for patterns like impossible travel, volume spikes, off-hours access, new devices and unusual exports.
- **Geo Security**, **Risk Alerts**, **Watch Rules** (your own alert rules, for example "Alert when anyone exports more than 100 records"), **Sessions** and **Compliance** (POPIA events, auth events, data exports, deletions and permission changes).

**Why this matters at audit time.** Internal Audit, your B-BBEE verifier and a POPIA enforcement notice all ask the same question: produce the evidence that controls were followed. Without an audit trail, the answer is a forensic exercise across email and Slack. With one, it's a filtered search.

**When to use it.**

- **On any incident.** Suspected unauthorised access, a candidate complaint, an internal control test — the audit trail is the first place to look.
- **Quarterly.** Sample-test entries against expected user behaviour. Outliers (someone exporting thousands of candidate records on a weekend) deserve a conversation. A **Watch Rule** can flag them for you.
- **At access reviews.** Cross-reference the audit trail against your current team list to find dormant accounts that should be deactivated.

![[c-ch12-audit-trail-filtered-view.png]]

> [!screenshot] Screenshot needed: Audit Trail activity feed (c-ch12-audit-trail-filtered-view.png)
> **Screen:** /dashboard/business/audit-trail → Activity Feed tab
> **Show:** The Audit Trail header, the eight tabs, the search box with Severity, Category and Entity filters applied, the CSV and JSON export buttons, and a filtered list of entries
> **Highlight:** The Entity filter and the CSV export button
> **Data:** demo data only

## Skills compliance: WSP / ATR and s12H

Two pages in the **Learning & Development** sidebar group handle the skills side of compliance.

### WSP / ATR

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/compliance/wsp](https://www.sebenzahub.co.za/dashboard/business/compliance/wsp), labelled **WSP / ATR** in the **Learning & Development** group.

**What it does.** Holds your Workplace Skills Plan and Annual Training Report, the B-BBEE scorecard it feeds, and the Annexure 2 pack you file. The tabs are:

- **Setup** — your SETA registration (SETA code and SDL number) and leviable payroll for the period.
- **Training** — training records per learner: programme title, type (for example learnership, skills programme, bursary, short course), status, provider, NQF level, dates, and whether it's a pivotal programme.
- **Return** — open and build the return for the period, then finalise it.
- **Scorecard** — scores the selected return.
- **Export** — prints the **Annexure 2 pack** or a CSV for the selected return.

> [!screenshot] Screenshot needed: WSP / ATR training records
> **Screen:** /dashboard/business/compliance/wsp → Training tab
> **Show:** The WSP / ATR header, the Setup, Training, Return, Scorecard and Export tabs, and a list of training records with learner, programme, type, status and NQF level
> **Highlight:** The Export tab
> **Data:** demo data only

### s12H Allowance

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/compliance/s12h](https://www.sebenzahub.co.za/dashboard/business/compliance/s12h), labelled **s12H Allowance** in the **Learning & Development** group.

**What it does.** Works out the SARS deduction for registered learnerships, and tracks what happened to each learner afterwards. Pick the **Year of assessment**. The **Schedule** tab lists each learner with registration, qualification, disability, months in the year, the annual and completion allowances, and whether it's claimable, with totals and a CSV export. The **Absorption tracker** tab records the outcome for each completed learnership (absorbed, absorption date and type); learners who still need an outcome block the absorption bonus.

> [!screenshot] Screenshot needed: s12H learnership allowance schedule
> **Screen:** /dashboard/business/compliance/s12h → Schedule tab
> **Show:** The s12H learnership allowance header, the Year of assessment picker, the Schedule and Absorption tracker tabs, the summary (learners in the year, annual allowance, deduction for the year) and the per-learner table
> **Highlight:** The Absorption tracker tab
> **Data:** demo data only

## Honest limits

These pages aggregate, surface and preserve the data you need for compliance. They do not replace:

- Your lawyer, for POPIA interpretation.
- Your B-BBEE verification agency, for scorecard verification.
- Your EE Committee, for plan negotiation.
- Your tax practitioner, for the s12H claim.
- Your Internal Audit team, for control testing.

What they do, that the spreadsheet-based incumbents don't, is keep the data continuously available rather than reconstructed annually. That alone changes the conversation from a forensic one to a managerial one.

## Checklist

- [ ] POPIA: Information Officer recorded, retention policies added, processor agreements (DPAs) recorded, DSAR process tested
- [ ] B-BBEE scorecard set up; Simulator and Forecast reviewed quarterly
- [ ] Employment Equity plan captured with per-level targets; monthly actuals tracked
- [ ] Audit Trail reviewed quarterly with a sample-test of high-risk actions; at least one Watch Rule in place
- [ ] WSP / ATR setup and training records kept current; s12H outcomes recorded for every completed learnership

## Features covered in this chapter

| # | Feature | Tier | Route |
|---|---------|------|-------|
| 1 | POPIA Compliance | Standard | [https://www.sebenzahub.co.za/dashboard/business/popia-compliance](https://www.sebenzahub.co.za/dashboard/business/popia-compliance) |
| 2 | B-BBEE | Standard | [https://www.sebenzahub.co.za/dashboard/business/bbbee](https://www.sebenzahub.co.za/dashboard/business/bbbee) |
| 3 | Employment Equity | Standard | [https://www.sebenzahub.co.za/dashboard/business/employment-equity](https://www.sebenzahub.co.za/dashboard/business/employment-equity) |
| 4 | Audit Trail | Standard | [https://www.sebenzahub.co.za/dashboard/business/audit-trail](https://www.sebenzahub.co.za/dashboard/business/audit-trail) |
| 5 | WSP / ATR | — | [https://www.sebenzahub.co.za/dashboard/business/compliance/wsp](https://www.sebenzahub.co.za/dashboard/business/compliance/wsp) |
| 6 | s12H Allowance | — | [https://www.sebenzahub.co.za/dashboard/business/compliance/s12h](https://www.sebenzahub.co.za/dashboard/business/compliance/s12h) |

## Next chapter

[[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]

## References

- [[02-concepts/compliance]] — POPIA, B-BBEE, EE context
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]
- [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
