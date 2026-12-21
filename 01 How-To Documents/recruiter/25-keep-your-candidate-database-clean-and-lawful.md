---
title: "Chapter 25 — Keep your candidate database clean and lawful"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, candidates, popia, consent, duplicates, data-quality, retention]
status: active
user-types: [recruiter]
part: "Part 5 — Find and organise candidates"
plan-chapter: 25
dashboard-path: /dashboard/recruiter/candidates
---

# Chapter 25 — Keep your candidate database clean and lawful

A big database is only useful if you're allowed to use it and you can trust it. This chapter walks through four tabs on the Candidates page that keep it that way:

- **Consent** — make sure every person has a lawful reason on record and was told you hold them.
- **Duplicates** — find and merge records for the same person.
- **Coverage** — see where your people came from, where they are and when they can start.
- **Retention** — remove records you no longer need, the right way.

Spend 15 minutes a week here and your database stays lawful and easy to search.

## Where it lives

Open **Candidates** in the side menu (Jobs & Sourcing), then the tab you need:

| Tab | Link |
|---|---|
| **Consent** | [https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=consent](https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=consent) |
| **Duplicates** | [https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=duplicates](https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=duplicates) |
| **Coverage** | [https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=coverage](https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=coverage) |
| **Retention** | [https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=retention](https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=retention) |

## 1. Consent: a reason for everyone

Under POPIA you need a lawful reason to hold each person's details, and you must tell them you hold them. Every way of adding someone (Chapter 23) asks for the reason and emails the notice. The **Consent** tab shows how your whole database stands.

The Consent tab always counts your **whole** database. The search and filters on the Database tab don't change it, so a count and the list under it are always the same people.

### Why you may hold these people

The first card shows a bar for each reason: **Consent**, **Asked us for work** and **Legitimate interest**, each with its POPIA ground. It also shows the records that still need attention:

- **Added before reasons were required** — records your organisation held before Sebenza Hub asked for a reason. Nobody gave a reason for them and no notice was sent.
- **No confirmed reason** — records with no reason on record, or a reason nobody has confirmed yet.

The pill on the card says **All confirmed**, or how many are still **to confirm**. Click a no-reason bar to see those people on the Database tab.

Nothing can be sent to a person with no confirmed reason.

### Confirm the reason

The **Confirm the reason** card lists the people who still need one, one record at a time. Each row shows the name, when they were added, where they came from, and whether you can reach them.

1. Click **Confirm the reason** on a row.
2. Pick why you may hold this person: **They gave us permission to keep their details**, **They asked us to help them find work**, or **We want to consider them for suitable jobs (legitimate interest)**.
3. Click **Record the reason**.

Sebenza Hub records the reason, who confirmed it and when, and emails the POPIA notice if there's an email address. A recorded reason can't be changed from this page, so choose carefully. There's no "confirm all" button: each person gets their own decision.

When everyone is done, the card says **Every record has a confirmed reason.**

> [!screenshot] Screenshot needed: Candidates Consent tab
> **Screen:** /dashboard/recruiter/candidates?tab=consent
> **Show:** The Consent tab with the Why you may hold these people bars (Consent, Asked us for work, Legitimate interest, Added before reasons were required, No confirmed reason), the "to confirm" pill, and the Confirm the reason card with two people listed
> **Highlight:** The Confirm the reason button on the first row
> **Data:** demo data only

> [!screenshot] Screenshot needed: Confirm the reason sheet
> **Screen:** /dashboard/recruiter/candidates?tab=consent → Confirm the reason
> **Show:** The "Confirm the reason for [name]" sheet with the three reasons, one picked, the line saying where the POPIA notice will go, and the Record the reason button
> **Highlight:** The Record the reason button
> **Data:** demo data only

### POPIA notices

The **POPIA s18 notices** card shows what happened to the notices:

- **Accepted by the mail provider** — sent.
- **Failed, retrying** — tried, and not accepted yet.
- **Queued** — waiting to go.
- **No email to send to.**
- **No confirmed reason, so no notice.**
- **Held before reasons were required, never emailed.**

Failed notices are listed by name. Click **Fix the address** to open the record, correct the email, and the next send tries again. Until then, the person hasn't been told you hold their details.

The pill says **In order**, or how many have **failed**.

### Consent renewals

The **Consent renewals** card is marked **Not built yet**. Records don't keep a consent expiry date yet.

## 2. One person's consent: the record's Consent tab

Open any record and click its **Consent** tab for the detail on one person.

**How this person was added** shows the **Lawful basis**, who recorded it, when, and the **Notice to the person**. If a notice failed for good, **Try again** sends it once more. If the record has no reason yet, **Confirm the reason** is here too.

Below that, each kind of use shows whether it's **Confirmed**, **Not confirmed** or **Not on record**:

- **Process and contact** — the reason to hold the person and email them about work.
- **Share with a client** — sending their details to a client. This needs its own yes.
- **WhatsApp channel** — WhatsApp needs its own opt-in.
- **Background check** — recorded separately, with its own wording.

### Ask for consent

You can't record consent on someone's behalf. The person answers for themselves.

1. On the record's **Consent** tab, click **Ask for consent**.
2. Read the note: it sends one email in your organisation's name, asking about **WhatsApp messages**, **emails about new jobs** and **being sent to a client**.
3. Click **Send the request**.

The person answers yes or no to each question on a page that shows the exact wording. Their answers, and the words they saw, are kept on the record. **You can ask only once.** If they say no or don't answer, your organisation can't ask again. Until they answer, the tab shows when the link expires.

> [!screenshot] Screenshot needed: Record Consent tab with Ask for consent
> **Screen:** /dashboard/recruiter/candidates → a candidate record → Consent
> **Show:** The record's Consent tab with How this person was added (Lawful basis, Recorded by, Recorded on, Notice to the person), the Process and contact, Share with a client, WhatsApp channel and Background check rows, and the Ask for consent panel open with the Send the request button
> **Highlight:** The Send the request button and the "You can ask only once" line
> **Data:** demo data only

## 3. Duplicates: one person, one record

Two records for the same person split their notes and history, and can mean the person gets messaged twice.

The **Duplicates** tab doesn't list every duplicate in the database at once. It's marked **Not built yet** and points you to the check that works today, which runs for one record at a time:

1. On the **Duplicates** tab, click **Select candidates**. You land on the Database tab with tick boxes on.
2. Tick the record you want to keep.
3. Click **Find duplicates** in the **Selected** rail.
4. The **Duplicates of [name]** sheet lists up to 10 matching records from your whole database, each with its source, when it was added, and its email and phone.
5. If they're the same person, click **Merge into this record**.
6. Check the **Merge** sheet. It names the record that's **Kept**. Each duplicate's applications, notes and tags fold into it, and the duplicate is deleted. The kept record's reason and consents stand.
7. Click **Merge**.

**A merge can't be undone.** Make sure you ticked the record you want to keep, because Merge keeps exactly that one.

If nothing matches, the sheet says **No duplicates found**.

> [!screenshot] Screenshot needed: Find duplicates and merge
> **Screen:** /dashboard/recruiter/candidates → Select → Find duplicates
> **Show:** The "Duplicates of [name]" sheet listing two matching records with source, date added, email and phone, and the Merge into this record button
> **Highlight:** The Merge into this record button
> **Data:** demo data only

### Stop duplicates at the door

- When you **type someone in**, the sheet warns you with **Looks like** if the phone, email or name already exists (Chapter 23).
- The spreadsheet and CV imports let you **Skip** or **Update** people who are already there, instead of creating new records.

## 4. Coverage: where your people are

The **Coverage** tab shows your database in bars:

- **Where they came from** — counts by source, such as Referral, LinkedIn or CV Upload.
- **Where they are** — counts by province, with how many of the nine provinces you cover.
- **When they can start** — counts by availability, as recorded.

Click any bar to filter the Database list to those people. Click it again to clear the filter. **Unknown** collects records with that field blank, and you can filter on it too, which is a quick way to find records that need updating.

Unlike Consent, Coverage follows the search and filters on the Database tab (stage is ignored).

A **Source quality** card is marked **Not built yet**. The counts by source don't yet say how many people reached an interview.

> [!screenshot] Screenshot needed: Coverage tab
> **Screen:** /dashboard/recruiter/candidates?tab=coverage
> **Show:** The Coverage tab with the Where they came from, Where they are (with the "of 9 provinces" pill) and When they can start bar cards, including an Unknown bar
> **Highlight:** The Unknown bar in Where they are
> **Data:** demo data only

### Use Coverage to plan

- A province with few people tells you where to **Connect a source** or advertise (Chapter 29).
- A big **Unknown** under availability tells you who to ask. Their Availability tab will be blank too (Chapter 24).
- A source that brings lots of people is worth keeping. A source that brings none may not be.

## 5. Retention: remove what you no longer need

POPIA says you shouldn't keep personal details longer than you need them.

The **Retention** tab is marked **Not built yet**. Records don't keep a last-activity date and there's no retention period setting, so the tab can't call anyone overdue. Agree a rule as an agency and apply it yourself. Chapter 74 covers POPIA retention in full.

To remove records:

- **One person:** open their record and click **Delete**.
- **Several people:** click **Select**, tick them, then click **Delete…** in the **Selected** rail.

The **Remove from your database?** box explains what happens:

- Their profile, work history, education, notes and ratings are deleted.
- Their CV file is kept in storage for now, and some linked records keep a copy of their details.
- Consent records are kept on purpose. They're your evidence that you had a lawful reason to hold the data.
- It doesn't remove them from Sebenza Hub or from any other agency's database.

Click **Remove from database** to confirm. It can't be undone.

A record with **submissions or placements** with a client can't be deleted. Merge it into another record, or have the person erased under POPIA instead.

**Deleting isn't erasing.** If a person asks to be erased under POPIA, that's a different request. An admin runs it, and it covers the whole platform. Chapter 74 explains data requests.

> [!screenshot] Screenshot needed: Remove from your database
> **Screen:** /dashboard/recruiter/candidates → a candidate record → Delete
> **Show:** The "Remove from your database?" box with its four effects, the note about POPIA erasure requests, and the Remove from database button
> **Highlight:** The note about erasure requests
> **Data:** demo data only

## A weekly 15-minute routine

1. **Consent** (5 minutes) — confirm the reason for anyone listed, and fix any failed notice addresses.
2. **Duplicates** (5 minutes) — run **Find duplicates** on the people added this week and merge any matches.
3. **Coverage** (5 minutes) — click **Unknown** under availability or province and update a few records.

Once a quarter, remove records your retention rule says you no longer need.

## Pro tips

- **The tiles are your to-do list.** **No confirmed reason** and **Unreachable** on the Database tab show who you can't contact yet.
- **Fix the source, not just the record.** If many records arrive with no email, look at how they're being added.
- **Merge before you message.** A duplicate can mean one person gets two messages in a week.
- **Never delete to dodge an erasure request.** Point the person to a proper POPIA request.

## Checklist

- [ ] Every record on your **Consent** tab has a confirmed reason
- [ ] No POPIA notices are failing, or you've fixed the addresses
- [ ] You've sent **Ask for consent** to someone you want to share with clients
- [ ] You've run **Find duplicates** and merged a pair
- [ ] You've used **Coverage** to find records with blank fields
- [ ] Your agency has agreed a retention rule

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Lawful reasons and Confirm the reason | Candidates → Consent |
| 2 | POPIA s18 notices | Candidates → Consent |
| 3 | Ask for consent | Candidates → a record → Consent |
| 4 | Find duplicates and Merge | Candidates → Duplicates / Database → Select |
| 5 | Coverage bars | Candidates → Coverage |
| 6 | Retention and Remove from database | Candidates → Retention / a record → Delete |

## Next chapter

[[01 How-To Documents/recruiter/26-rediscover-past-candidates|Chapter 26 — Rediscover past candidates]]

## References

- [[01 How-To Documents/recruiter/23-add-and-import-candidates|Chapter 23 — Add and import candidates]]
- [[01 How-To Documents/recruiter/24-work-with-a-candidate-record|Chapter 24 — Work with a candidate record]]
- [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]
- [[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]
- [[02-concepts/compliance]] — POPIA, lawful reasons and erasure
