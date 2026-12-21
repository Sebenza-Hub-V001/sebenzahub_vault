---
title: "Chapter 74 — Manage consent, data requests and retention"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, compliance, popia, privacy, consent, dsar, retention]
status: active
user-types: [recruiter]
part: "Part 11 — Compliance"
plan-chapter: 74
dashboard-path: /dashboard/recruiter/compliance
---

# Chapter 74 — Manage consent, data requests and retention

Recruiters handle a lot of personal information: CVs, contact details, pay and sometimes ID numbers. The Protection of Personal Information Act (POPIA) sets the rules. This chapter covers the three POPIA tasks you'll do most often: recording consent, answering a person's request to see or erase their data, and setting how long you keep data. It also covers what the platform does for you and what you still have to do yourself.

## Where it lives

Open **Compliance** in the side menu (under **Compliance & Governance**): [https://www.sebenzahub.co.za/dashboard/recruiter/compliance](https://www.sebenzahub.co.za/dashboard/recruiter/compliance). The page is headed **POPIA Compliance Centre**.

| Tab | What it's for | Chapter |
|---|---|---|
| **Dashboard** | Your overall POPIA picture | This chapter |
| **Consents** | Every consent, active or revoked | This chapter |
| **DSARs** | Requests from people to see or erase their data | This chapter |
| **Retention** | How long you keep each kind of data | This chapter |
| **Breaches**, **PIAs**, **Complaints** | Breaches, privacy impact assessments and complaints | [[01 How-To Documents/recruiter/75-handle-breaches-and-complaints\|Chapter 75 — Handle breaches and complaints]] |
| **Data Map**, **Training**, **DPAs**, **Officers**, **Filings**, **Audit Trail** | Your standing POPIA records | [[01 How-To Documents/recruiter/76-keep-your-popia-records\|Chapter 76 — Keep your POPIA records]] |

**Start on the Dashboard.** It shows your **Overall POPIA Compliance Score**, a card for each area (such as active breaches, open complaints and Information Officers), **Compliance Alerts**, the **POPIA 8 Conditions of Lawful Processing** with which ones you meet, and a **POPIA Readiness Checklist**. Use it to see what to fix next.

> [!screenshot] Screenshot needed: POPIA Compliance Centre Dashboard
> **Screen:** /dashboard/recruiter/compliance → **Dashboard**
> **Show:** The POPIA Compliance Centre header, the tab strip, the Overall POPIA Compliance Score and the row of area cards, with the POPIA 8 Conditions of Lawful Processing card below.
> **Highlight:** The Overall POPIA Compliance Score.
> **Data:** demo data only

On the **Candidates** page, the **Consent** and **Retention** tabs show the same picture for your candidate database. The **No confirmed reason** view lists records with no confirmed lawful reason; nothing can be sent to them. A record whose reason was stored but nobody has confirmed it yet names that reason and says **not confirmed yet**. [[01 How-To Documents/recruiter/25-keep-your-candidate-database-clean-and-lawful|Chapter 25 — Keep your candidate database clean and lawful]] covers those tabs.

## The five POPIA rules to remember

### 1. Have a lawful reason, usually consent

Every person in your database needs a lawful reason to be there. Applying for a job covers that application. For ongoing contact, such as job alerts, you need their consent.

### 2. Collect only what you need, for a clear purpose

Recruiting for a sales role? You don't need medical history. Never ask for marital status, children or religion. Talent pools carry a **purpose** for this reason ([[01 How-To Documents/recruiter/27-build-a-talent-pool|Chapter 27 — Build a talent pool]]).

### 3. People can ask what you hold

Anyone can ask, "What personal information do you have about me?" You must answer within **30 days**.

### 4. People can ask you to correct or erase it

Wrong information must be corrected. A request to erase must be honoured unless the law requires you to keep the record.

### 5. Protect the data

Sebenza Hub handles the technical side. You still have to use it properly. Don't export CVs to your personal Drive or email them to your personal address.

## 1. Consent

### What the platform does for you

Consent is recorded at the key moments, for example:

- **Video interviews** — before the camera starts ([[01 How-To Documents/recruiter/46-run-video-interviews|Chapter 46 — Run video interviews]]).
- **Background checks** — before any check runs ([[01 How-To Documents/recruiter/37-run-a-background-check|Chapter 37 — Run a background check]]).
- **WhatsApp** — Linda asks on first contact ([[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]]).
- **Sharing with a client** — only candidates who agreed are shown in a client review ([[01 How-To Documents/recruiter/16-work-with-clients-in-the-manager-portal|Chapter 16 — Work with clients in the Manager Portal]]).

Every consent is recorded with the date and kept as evidence, even if the record is later removed. You don't have to capture consent by hand, but you must honour it. No WhatsApp consent means no WhatsApp marketing messages.

### Record a consent you got another way

1. Open **Compliance → Consents**. Use the **All Consents / Active / Revoked** filter, or search by email or type.
2. Click **Record Consent**.
3. Pick the **Candidate** from your candidates, or type the **Candidate Email**.
4. Choose the **Consent Type**, such as data processing, marketing or third-party sharing.
5. Type the **Consent Text**, or pick a saved wording under **Use Template**.
6. Click **Record Consent**.

This is a record only. It does not change what a candidate's profile shows anywhere else.

To withdraw a consent, click **Revoke** on its row. It moves to **Revoked**.

**Reusable wording.** **Use Template** only appears when you have an active template for the consent type you picked. Click **Templates** to see your consent templates, and **New Template** to add one, with a **Template Name**, **Consent Type**, **Legal Basis**, the **Template Text**, an **Expiry (days)**, a **Renewal Reminder (days before)** and whether it **Requires periodic renewal**. Click **Create Template**.

![[r-ch27-popia-consent-dashboard.png]]

> [!screenshot] Screenshot needed: Compliance Consents tab (r-ch27-popia-consent-dashboard.png)
> **Screen:** /dashboard/recruiter/compliance → **Consents**
> **Show:** The Compliance tab strip and the Consents list with the **All Consents / Active / Revoked** filter, the **Templates** button and the **Record Consent** button.
> **Highlight:** The Active / Revoked filter.
> **Data:** demo data only

### Why they got the email

Every non-transactional email has an unsubscribe line that says why the person is getting it. Someone with a Sebenza Hub account reads that they opted in on Sebenza Hub. A candidate your agency added (typed in, from a CV or from a spreadsheet) reads that your agency holds their details for recruitment and contacted them through Sebenza Hub. Someone with no account who gets a testimonial request, reminder or referral invite reads that a Sebenza Hub user gave us their email address. A one-to-one email from **Find Talent** carries an unsubscribe link too.

**Book imports.** When someone from a **Bring your book** import says no or asks to be removed, their record is blanked, and the notes and work history attached to it are deleted too. Erasing an import row clears the name, phone, email, employer and city.

## 2. Handle a data subject access request (DSAR)

A DSAR is a person asking to see, correct or erase their data.

1. **Log it.** On **DSARs**, click **New DSAR**. Enter the person's **Subject Email**, **Subject Phone** or both, tick the **Data Types to Delete**, add **Notes / Reason**, and click **Submit DSAR**.
2. **Check it's really them.** Confirm their identity before you release anything.
3. **Gather and review the data.** Remove anything about other people, such as a colleague's interview notes, before you share it.
4. **Respond within 30 days.** A new request is **Pending**. Click **Process** to move it to **Processing**, then **Complete**. Or click **Reject** on a pending request.

![[r-ch27-dsar-request-screen.png]]

> [!screenshot] Screenshot needed: New DSAR (r-ch27-dsar-request-screen.png)
> **Screen:** /dashboard/recruiter/compliance → **DSARs** → **New DSAR**
> **Show:** The **New Data Subject Access Request** dialog with Subject Email, Subject Phone, Data Types to Delete and Notes / Reason, over the DSAR list with its status filter.
> **Highlight:** The **Submit DSAR** button.
> **Data:** demo data only

### Erasure requests

Clicking **Complete** on a request **runs the erasure. It can't be undone.** The platform asks you to confirm first, with **Erase and complete**. Only your firm's records for that person are erased; their own Sebenza Hub account is left alone.

**When not to erase.** Sometimes the law says you must keep a record, for example during a legal dispute or where a regulator requires records. Then reject the request and explain the legal reason. Don't just ignore it.

## 3. Set your data retention

POPIA says don't keep data longer than you need it.

1. Open **Compliance → Retention** and click **Add Policy**.
2. Give it a **Policy Name** and pick the **Data Type**.
3. Set the **Retention Period (days)**.
4. Turn on **Auto-delete data after retention period** if you want data past its period removed.
5. Add a **Description** that says why you chose this period, and click **Create**.

How retention runs:

- Policies run every night at **04:15 SAST**.
- Each policy shows an **Auto-delete** or **Manual review** badge. A period over three years also shows **Long retention**.
- Some types, such as call notes, are only **counted**, never deleted, whatever the Auto-delete switch says. Their badge reads **Dry run only**.

Don't keep data "forever". Set a policy and stick to it.

![[r-ch27-consent-audit-log.png]]

> [!screenshot] Screenshot needed: Retention policies (r-ch27-consent-audit-log.png)
> **Screen:** /dashboard/recruiter/compliance → **Retention**
> **Show:** The retention policy list with each policy's period and its **Auto-delete** or **Manual review** badge, including a call-notes policy with the **Dry run only** badge and the note that it is counted, not deleted.
> **Highlight:** The **Add Policy** button.
> **Data:** demo data only

## Breaches and your Information Officer

- If personal data is lost, stolen or exposed, see [[01 How-To Documents/recruiter/75-handle-breaches-and-complaints|Chapter 75 — Handle breaches and complaints]].
- To record your Information Officer, see [[01 How-To Documents/recruiter/76-keep-your-popia-records|Chapter 76 — Keep your POPIA records]].

## Common mistakes

| Mistake | Do this instead |
|---|---|
| **Sharing CVs by personal email** | Use the platform, so it's recorded |
| **Asking for photos with applications** | Don't. They aren't relevant and they invite bias |
| **Asking for ID numbers at application** | Only collect them at offer or background check |
| **Storing CVs in Dropbox or Drive** | Keep them on the platform |
| **Forwarding WhatsApp screenshots** | Use the Inbox ([[01 How-To Documents/recruiter/58-use-your-inbox\|Chapter 58 — Use your inbox]]) |
| **Keeping rejected candidates "just in case"** | Set a retention policy |
| **Bulk emails with no way to opt out** | Always include an opt-out |

## Candidate experience

POPIA is the legal minimum. How candidates feel about you is what builds trust. **Analytics → Candidate NPS** shows how candidates rate your process ([[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]). A candidate who feels mishandled is the one most likely to complain.

![[r-ch27-candidate-nps-results.png]]

> [!screenshot] Screenshot needed: Candidate NPS results (r-ch27-candidate-nps-results.png)
> **Screen:** /dashboard/recruiter/analytics → **Candidate NPS** → **Overview**
> **Show:** The NPS score with the split of promoters (9 to 10), passives (7 to 8) and detractors (0 to 6), and the **Request Feedback** button.
> **Highlight:** The NPS score.
> **Data:** demo data only

## Plans

POPIA consent tracking is on every plan, Free included.

## Pro tips

- **Set retention policies early.** It's harder to clean up later.
- **Log every DSAR, even small ones.** The record protects you.
- **Save your consent wording as templates**, so everyone records consent the same way.

## Checklist

- [ ] You know how to record and revoke a consent
- [ ] You know how to log a DSAR and the 30-day deadline
- [ ] You know that completing an erasure can't be undone
- [ ] You have retention policies for your main data types
- [ ] Your team doesn't share CVs outside the platform
- [ ] You never message without consent

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Consents and consent templates | Compliance → Consents |
| 2 | DSARs and erasure | Compliance → DSARs |
| 3 | Retention policies | Compliance → Retention |
| 4 | Candidate consent and retention | Candidates → Consent, Retention |

## Next chapter

[[01 How-To Documents/recruiter/75-handle-breaches-and-complaints|Chapter 75 — Handle breaches and complaints]]

## References

- [[02-concepts/compliance]] — POPIA and the legal context
- [[01 How-To Documents/recruiter/25-keep-your-candidate-database-clean-and-lawful|Chapter 25 — Keep your candidate database clean and lawful]]
- [[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]]
- [[01 How-To Documents/recruiter/75-handle-breaches-and-complaints|Chapter 75 — Handle breaches and complaints]]
- [[01 How-To Documents/recruiter/76-keep-your-popia-records|Chapter 76 — Keep your POPIA records]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
