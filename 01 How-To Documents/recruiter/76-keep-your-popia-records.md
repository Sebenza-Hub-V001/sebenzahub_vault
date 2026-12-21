---
title: "Chapter 76 — Keep your POPIA records"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, compliance, popia, information-officer, data-map, training, dpa, audit-trail]
status: active
user-types: [recruiter]
part: "Part 11 — Compliance"
plan-chapter: 76
dashboard-path: /dashboard/recruiter/compliance
---

# Chapter 76 — Keep your POPIA records

POPIA expects you to be able to show your work: who your Information Officer is, what personal data you hold and why, who you share it with, that your team is trained, and what you've filed with the Information Regulator. This chapter walks through the six records that prove it: **Officers**, **Data Map**, **DPAs**, **Training**, **Filings** and the **Audit Trail**. Set them up once, then keep them current.

## Where it lives

All six are tabs on **Compliance** in the side menu (under **Compliance & Governance**), on the **POPIA Compliance Centre** page.

| What | Where | Link |
|---|---|---|
| **Officers** | **Compliance → Officers** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=officers](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=officers) |
| **Data Map** | **Compliance → Data Map** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=data-mapping](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=data-mapping) |
| **DPAs** | **Compliance → DPAs** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=dpas](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=dpas) |
| **Training** | **Compliance → Training** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=training](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=training) |
| **Filings** | **Compliance → Filings** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=filings](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=filings) |
| **Audit Trail** | **Compliance → Audit Trail** | [https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=audit](https://www.sebenzahub.co.za/dashboard/recruiter/compliance?tab=audit) |

The **Audit Trail** tab only shows for your firm's owner and admins.

## 1. Appoint your Information Officer

POPIA section 55 requires an **Information Officer**. They handle DSARs, breaches and contact with the Information Regulator. Until you appoint someone, the register shows **No Information Officer Appointed**; a "To Be Designated" placeholder never counts as an appointment.

1. Open **Compliance → Officers** and click **Appoint Officer**.
2. Fill in **Full Name**, **Role** (**Information Officer** or **Deputy IO**), **Email**, **Phone** and **Department**.
3. Tick their **Responsibilities**, such as handling DSARs, managing breach notifications, conducting privacy impact assessments and liaising with the Information Regulator.
4. Click **Appoint**.

Each officer's card shows **Registered** or **Not Registered**, and **Trained** once their training is done. When you've registered them with the Information Regulator, click **Mark Registered**. When they've finished their training, click **Mark Trained**. Add your deputies the same way.

> [!screenshot] Screenshot needed: Appoint Information Officer
> **Screen:** /dashboard/recruiter/compliance → **Officers**
> **Show:** The **Appoint Information Officer** dialog open over the Officers tab ("Appoint an Information Officer or Deputy IO as required by POPIA Section 55"), with a demo name filled in.
> **Highlight:** The **Appoint Officer** button and the dialog's **Appoint** button.
> **Data:** demo data only

## 2. Map your data

The **Data Map** is your inventory of personal information: what you collect, why, where it's kept and who sees it.

1. Open **Compliance → Data Map** and click **Add Entry**.
2. Fill in:
   - **Data Category** — such as personal info, special personal info, financial, health, criminal or employment.
   - **Legal Basis** — such as consent, contract or legal obligation.
   - **Data Elements (comma-separated)** — for example: name, email, phone.
   - **Source** — Direct Collection, Third Party, Public Records or Referral.
   - **Storage Location** — Database, File Server, Cloud Storage or Paper Records.
   - **Processing Purpose**, **Retention Period** and **Responsible Person**.
   - **Security Measures** — for example encryption and access controls.
   - **Third-Party Recipients (comma-separated)** — for example your background check provider.
   - **Cross-border data transfer** — switch on and list the **Countries** if the data leaves South Africa.
3. Click **Create Entry**.

Add one entry for each kind of processing, such as CVs, interview recordings and background checks. To remove an entry, click the bin on its card.

> [!screenshot] Screenshot needed: Data Map entries
> **Screen:** /dashboard/recruiter/compliance?tab=data-mapping
> **Show:** Two or three demo data map cards, each with its category and legal basis badges, data elements, source, storage, retention, responsible person and purpose, one with the **Cross-border** badge.
> **Highlight:** The **Add Entry** button.
> **Data:** demo data only

## 3. Record your data processing agreements (DPAs)

A DPA is your agreement with a company that processes personal data for you, such as a cloud provider, a background check provider or a payroll service.

1. Open **Compliance → DPAs** and click **Add Agreement**.
2. Fill in **Processor Name**, **Type**, **Contact Person**, **Contact Email** and **Processing Purpose**.
3. Tick the **Data Types Shared**.
4. Under **Required Clauses**, confirm the agreement has **Breach notification within 72 hours**, **Sub-processor restrictions** and **Data return/deletion on termination**. Switch on **Cross-border data transfer** and list the **Transfer Countries** if it applies.
5. Add any **Notes** and click **Create DPA**.

A new agreement is a **Draft**. Click **Activate** once it's signed. An active agreement shows **Unverified** until you click **Verify**, after you've checked the processor really meets the terms. Each card shows a tick or a cross for each clause. The counters at the top show **Total**, **Active**, **Unverified** and **Expiring Soon**.

> [!screenshot] Screenshot needed: DPAs list
> **Screen:** /dashboard/recruiter/compliance?tab=dpas
> **Show:** The four counters and two demo agreements: one **Draft** with **Activate**, and one active and **Unverified** with **Verify**, with the clause ticks (Breach notification, Sub-processor, Data return).
> **Highlight:** The **Verify** button.
> **Data:** demo data only

## 4. Track your team's POPIA training

1. Open **Compliance → Training** and click **Assign Training**.
2. Fill in the **Employee Name** and **Employee Email**.
3. Pick the **Training Module**: POPIA basics, data handling, breach response, consent management, DSAR processing or security awareness.
4. Click **Assign**.

The table lists each person, their module and status. Click **Start** when they begin and **Complete** when they've finished. The **Training Modules** card shows how many people have completed each module, and the counters show **Total Assigned**, **Completed** and **Overdue**.

Having no POPIA training records at all lowers your compliance score as much as overdue training does.

> [!screenshot] Screenshot needed: POPIA training
> **Screen:** /dashboard/recruiter/compliance?tab=training
> **Show:** The counters, the **Training Modules** card with completion bars, and the table with demo team members, their modules and statuses, with **Start** and **Complete** on an unfinished row.
> **Highlight:** The **Assign Training** button.
> **Data:** demo data only

## 5. Track your filings with the Information Regulator

Keep every filing and letter to the Information Regulator in one place: your Information Officer registration, breach notifications, annual reports and responses to complaints. If the list is empty, start by recording your Information Officer registration.

1. Open **Compliance → Filings** and click **New Filing**.
2. Pick the **Filing Type**: IO registration, breach notification, annual report, section 57 application, complaint response or prior authorization.
3. Fill in the **Title**, **Description**, **Reference Number** (optional) and **Due Date**.
4. Click **Create Filing**.

A new filing is a **Draft**. Click **Submit** once you've sent it; the date is recorded. When the Regulator confirms receipt, click **Acknowledged**. After that, use **Update...** to mark it **Approved**, **Rejected** or **Completed**. A filing past its due date that isn't done shows **Overdue!**.

> [!screenshot] Screenshot needed: Regulatory filings
> **Screen:** /dashboard/recruiter/compliance?tab=filings
> **Show:** The counters (Total, Submitted, Completed, Overdue) and demo filings: a **Draft** IO registration with **Submit**, and a submitted breach notification with **Acknowledged**.
> **Highlight:** The **New Filing** button.
> **Data:** demo data only

## 6. Use the Audit Trail

The **Audit Trail** records who did what, and when, across the platform. It's for your firm's owner and admins. Its tabs are **Overview**, **Activity Feed**, **Anomaly Detection**, **Geo Security**, **Risk Alerts**, **Watch Rules**, **Sessions** and **Compliance**.

| Tab | What it shows |
|---|---|
| **Overview** | Activity over time, by severity, category and device, the most active users and top actions |
| **Activity Feed** | Every recorded action. Search it and filter by severity, category and entity |
| **Anomaly Detection** | Unusual behaviour, such as impossible travel, volume spikes, off-hours access or an unusual export. Click **Run Scan** to check now |
| **Geo Security** | Where your team signs in from, by country and city, and an access-time heatmap |
| **Risk Alerts** | Events with a high risk score, and how risk scoring works |
| **Watch Rules** | Your own alerts for risky actions |
| **Sessions** | Each user's sessions, with device and location |
| **Compliance** | POPIA events, sign-in events, data exports, deletions and permission changes |

At the top, **Compliance Report** opens a **Compliance Readiness Report**, and **CSV** and **JSON** download the trail.

![[r-ch28-audit-trail-timeline.png]]

> [!screenshot] Screenshot needed: Audit Trail Activity Feed (r-ch28-audit-trail-timeline.png)
> **Screen:** /dashboard/recruiter/compliance → **Audit Trail** → **Activity Feed**
> **Show:** The Audit Trail tabs and the Activity Feed with the search box ("Search actions, entities, URLs...") and the severity filter, listing demo actions with names, times and places.
> **Highlight:** The search box.
> **Data:** demo data only

### Anomalies

On **Anomaly Detection**, each open anomaly has three buttons: **Investigate** while you look into it, **Resolve** if it turned out to be expected behaviour, and **False +** if it was a false alarm.

### Watch rules

On **Watch Rules**, click **New Watch Rule** to be alerted to risky actions.

1. Give it a **Rule Name** and a **Description**.
2. Pick a **Rule Type**, such as Threshold or Time-based, and a **Severity**.
3. Set the condition under **Condition — What to Watch**, for example **Export count**, **Greater than**, 100.
4. Choose **Notify Via** (**In-App Notification**, **Email** or **Webhook**) and a **Cooldown (minutes)**.
5. Click **Create Rule**.

> [!screenshot] Screenshot needed: Create Watch Rule
> **Screen:** /dashboard/recruiter/compliance → **Audit Trail** → **Watch Rules** → **New Watch Rule**
> **Show:** The **Create Watch Rule** dialog with a demo rule "Excessive data exports": Threshold type, a severity, the condition Export count / Greater than / 100, and Notify Via set to Email.
> **Highlight:** The **Create Rule** button.
> **Data:** demo data only

### When the audit trail saves you

**A client disputes a fee.** On **Activity Feed**, search for that client and show when the terms were agreed, the approvals, the submission, the offer and the acceptance, each with a date and a name.

**A candidate alleges discrimination.** Search for their record and show the reject reason, the screening criteria and the scorecards. If your team records reasons and scorecards properly, the record protects you.

**An employee leaves and you suspect data theft.** Search for that person and check their exports and the records they viewed.

## Plans

Free has a basic audit trail; Starter and above have the full audit trail.

## Pro tips

- **Appoint your Information Officer today.** It's a legal requirement.
- **Record every processor.** If a company touches your candidates' data, it needs a DPA.
- **Train your team, and record it** on **Training**.
- **Limit who can see the audit trail.** It holds sensitive information.
- **Tell your team that actions are recorded.** It's about accountability, not surveillance.
- **Show the evidence.** In a dispute, pull up the entries rather than saying "we have records".

## Checklist

- [ ] Your Information Officer is recorded on **Officers**, and marked registered
- [ ] Your main kinds of processing are on the **Data Map**
- [ ] Every processor has an active, verified DPA
- [ ] Your team's POPIA training is recorded on **Training**
- [ ] Your IO registration is recorded on **Filings**
- [ ] You have at least one watch rule on the audit trail

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Information Officer and deputies | Compliance → Officers |
| 2 | Data map | Compliance → Data Map |
| 3 | Data processing agreements | Compliance → DPAs |
| 4 | POPIA training | Compliance → Training |
| 5 | Regulatory filings | Compliance → Filings |
| 6 | Audit trail and watch rules | Compliance → Audit Trail |

## Next chapter

[[01 How-To Documents/recruiter/77-set-up-employment-equity|Chapter 77 — Set up employment equity]]

## References

- [[02-concepts/compliance]] — POPIA and the legal context
- [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]
- [[01 How-To Documents/recruiter/75-handle-breaches-and-complaints|Chapter 75 — Handle breaches and complaints]]
- [[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
