---
title: "Chapter 37 — Run a background check"
type: concept
created: 2026-12-21
updated: 2026-12-27
tags: [how-to, recruiter, background-checks, vetting, popia, consent, packages]
status: active
user-types: [recruiter]
part: "Part 6 — Screen and evaluate"
plan-chapter: 37
dashboard-path: /dashboard/recruiter/background-checks
---

# Chapter 37 — Run a background check

A background check confirms that the person you're about to place is who they say they are, with the record and qualifications they claim. This chapter shows you how to check the suppliers, set up packages of checks, start a check, and record the candidate's consent so it can run. Chapter 38 covers what to do when the results come back.

Background checks are paid checks run through suppliers. **MIE** (Managed Integrity Evaluation) is the main supplier for most check types, such as criminal record checks.

## Before you start

- **Consent first.** Under POPIA, a check is held until the candidate's consent is recorded. Nothing is sent to a supplier before that.
- **Cost.** Each check has a cost, shown before you start it.
- **When to order.** At the offer stage, not during screening. Only check people you're about to offer, unless the client requires checks earlier (for example in financial services).
- **At placement.** If the client needs background checks, order them when you place the candidate, not earlier (Chapter 54).
- **Privacy.** Results are sensitive. Don't export them, email them or keep them outside the platform.

Background checks are on Starter and above. A trial includes 2 checks. When they're used up, the page asks you to upgrade (Chapter 4). The page shows an estimate of the cost, but doesn't take a payment.

## Where it lives

Open **Background Checks** in the side menu (Screen & Evaluate): [https://www.sebenzahub.co.za/dashboard/recruiter/background-checks](https://www.sebenzahub.co.za/dashboard/recruiter/background-checks).

The page shows who is being vetted, what is held for consent, what came back, and what the suppliers couldn't run. The tabs are **Checks**, **Decisions**, **Disputes**, **Compliance**, **Re-screening**, **Documents**, **Packages**, **Providers**, **Settings**, **Insights**, **Campaigns** and **References**.

The band at the top has three tiles. Click one to filter the list:

| Tile | What it shows |
|---|---|
| **Held for consent** | Checks waiting for the candidate's consent |
| **Overdue** | Checks past their deadline |
| **Failed at supplier** | Checks a supplier couldn't run |

![[recruiter-37-01-background-checks-list.webp]]
*The Checks tab. 1: New check. 2: the Held for consent tile.*

## 1. Check the providers

Open the **Providers** tab. Sebenza Hub sets up the suppliers for you, so there's nothing to connect. This tab shows who runs each check and whether they can right now.

The **Suppliers** card lists each supplier, such as Managed Integrity Evaluation, SAPS Criminal Record, TransUnion SA, Experian SA, Department of Home Affairs, SAQA Qualification Verification and CIPC.

- **State:** **Configured**, **Unconfirmed**, **Not configured** or **Manual only** (a supplier without a direct link, whose checks are worked by hand).
- **Health:** **OK**, **Degraded**, **Down** or **Unknown**, with turnaround and how many checks ran late. Click **Health check** to refresh it.

If a supplier is **Unconfirmed** or **Not configured**, its checks fail after you record consent. The New check slip shows this before you order, so read the line under each check. If it says **blocked**, **not configured**, **manual** or **no supplier**, untick the check or plan to do it by hand. The **Settings** tab also has a read-only table, **Set by the platform**, showing which supplier runs each check type and its price.

![[recruiter-37-02-providers.webp]]
*The Suppliers card on the Providers tab. 1: the supplier's state. 2: its health.*

## 2. Set up packages

A **package** is a bundle of checks you can pick in one tap, for example everything a driver needs.

### Use a platform package

The **From the platform** card has ready packages: **Standard hire**, **Driver**, **Finance role** and **Security officer**. Each shows its selling price. Click **Use in a new check** to start a check with it.

**Not orderable yet** on a card lists checks that are left out of the order, such as the driver's licence check, the fraud check and the PSIRA check. Confirm those another way if the job needs them.

### Create your own

1. Open the **Packages** tab and click **Create a package**.
2. Fill in:
   - **Name** (required), for example "Standard Hire"
   - **Estimated turnaround**, in business days
   - **Description**
   - **Checks** — tick at least one. Each check shows its price.
3. Tick **Set as the default package (the slip pre-selects it)** if you use it most.
4. Click **Create the package**.

Your packages show their price at today's selling prices, turnaround and number of checks, with **Use in a new check**, **Edit** and **Delete**.

The check types are grouped like this:

| Group | Check types |
|---|---|
| **Standard** | Criminal Record, Credit Check, Employment Verification, Education Verification, Identity Verification, Reference Check, Drug Screening |
| **SA-Specific** | MIE Full Screening, SAPS Criminal Record, TransUnion Credit Report, CIPC Company Verification, SAQA Qualification Check, DHA Identity Verification, Professional Body Verification |
| **Extended** | Social Media Screening |

No supplier runs **Reference Check**, **Professional Body Verification** or **Social Media Screening** today, so those three fail. Do reference checks as Chapter 39 shows.

**Credit checks need a reason per role.** The National Credit Act only allows a credit check when the role justifies it. Don't put a credit check in your default package. The page warns you if you do.

![[recruiter-37-03-create-a-package.webp]]
*The Create a package slip. 1: the Checks in the package. 2: Create the package.*

## 3. Set your defaults

Open the **Settings** tab to save time on every check:

- **Defaults:** the **Default priority** (Low, Normal, High or Urgent). The **Default package** here isn't used by the New check slip. Tick the default on the package itself instead (section 2).
- **SLA and validity:** the **SLA warning** (how many working days before the deadline a row turns amber) and the **Validity period** (how long a result stays valid, 30 to 730 days).

Click **Save settings**.

**Auto-initiate on pipeline stage** and the two **Notify** switches are saved but do nothing yet. Start each check yourself, and open the page to see what came back.

## 4. Start a check

1. Click **New check** in the band (or press **N**). The **Start a background check** slip opens.
2. Under **Who the check is for**, choose:
   - **Type the details** — the **Candidate name** and **Email**,
   - **Pick from candidates** — search your candidates, or
   - **From a pipeline card** — pick an application from the Pipeline.
3. Add the **SA ID number** (13 digits). It's required for checks that run on an ID number. Add the **Company registration** only for a CIPC check.
4. Under **Package**, pick one of your packages or a platform package, or tick individual **Checks**. Each check shows its supplier, price and turnaround. Checks the job requires are marked **Required by job**.
5. Set the **Priority** and, if you like, an **SLA deadline**.
6. Under **POPIA consent**, choose:
   - **Hold for the candidate's consent** (the default) — the checks wait until you record consent, or
   - **Record consent now** — if the candidate has already given it to you. You choose the method and confirm the consent text, as in section 5 below.
7. Check the summary: who it's for, the checks, the **Estimate**, how long results usually take, and the consent status.
8. Click **Start N checks**. The button shows the total cost when every check is priced. If something is missing, it tells you what's needed.

A held check shows as **Awaiting consent** and appears under the **Held for consent** tile.

![[recruiter-37-04-start-a-check.webp]]
*The Start a background check slip. 1: a platform package. 2: the Checks it ticks for you.*

![[recruiter-37-05-hold-for-consent.webp]]
*Further down the same slip. 1: POPIA consent, set to hold the checks until consent is recorded.*

## 5. Record the candidate's consent

Sebenza Hub doesn't contact the candidate for you. Collect their consent yourself, for example on a signed consent form or by email, then record it.

1. On the **Checks** tab, click **Record consent** on the candidate's row (or in their pane).
2. Choose the **Method**: **Email confirmation**, **Candidate portal**, **Digital signature** or **Manual (paper form)**.
3. Check the **Consent text**. The **Expires** date is 365 days from today and can't be changed.
4. Tick the **POPIA s18 attestation**: the candidate was told what is processed, by which supplier and why, and gave this consent freely.
5. Click **Record consent**. The checks are released to the suppliers.

Recording consent means you're confirming that the candidate really gave it. The checks go to the suppliers at once and can't be called back. Keep the signed form or email.

![[recruiter-37-06-record-consent.webp]]
*The Record consent slip. 1: the POPIA s18 attestation.*

## 6. Follow the check

On the **Checks** tab:

- **Search** by candidate, email or check (press **/**).
- **Views** narrow the list, for example **Held for consent**, **Overdue**, **Failed at the supplier**, **Needs a decision** or **Expiring or expired**.
- **Status** filters: **All**, **Awaiting consent**, **Pending**, **In progress**, **Review**, **Completed**, **Failed** and **Cancelled**.
- Each row shows the candidate, when the check started, how many checks are complete, the estimate and the deadline. Row actions include **Record consent**, **Add checks**, **Decide**, **Note** and **Cancel**. A cancelled check can't be started again, and the supplier isn't told. If it was already in progress, phone the supplier.

Click a candidate to open their pane. Its tabs are **Overview**, **Consent**, **Result**, **Timeline**, **Notes** and **Documents**.

When results come back, they land under **Needs a decision**. Chapter 38 takes it from there.

## Pro tips

- **Check only the person you're offering.** Each check costs money and handles sensitive data.
- **Build packages per role family.** A driver, a finance clerk and a security officer need different checks.
- **Ask for consent early in the offer conversation.** A check can't start without it.
- **Watch the Held for consent tile.** A check stuck there is often just a consent form nobody has chased.

## Checklist

- [ ] You've looked at the **Providers** tab
- [ ] You've created a package, or picked a platform package
- [ ] You've ticked your default package and set the validity period
- [ ] You've started a check with **New check**
- [ ] You've recorded a candidate's consent
- [ ] You only order checks for people you're about to offer

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Suppliers and their health | Background Checks → Providers |
| 2 | Packages of checks | Background Checks → Packages |
| 3 | Defaults, SLA and validity | Background Checks → Settings |
| 4 | Start a check | Background Checks → New check |
| 5 | Record consent | Background Checks → Checks → Record consent |
| 6 | Follow checks and statuses | Background Checks → Checks |

## Next chapter

[[01 How-To Documents/recruiter/38-handle-check-results-disputes-and-re-screening|Chapter 38 — Handle check results, disputes and re-screening]]

## References

- [[02-concepts/compliance]] — POPIA consent
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/50-create-and-send-an-offer|Chapter 50 — Create and send an offer]]
- [[01 How-To Documents/recruiter/54-record-a-placement-and-track-your-fee|Chapter 54 — Record a placement and track your fee]]
- [[01 How-To Documents/recruiter/38-handle-check-results-disputes-and-re-screening|Chapter 38 — Handle check results, disputes and re-screening]]
- [[01 How-To Documents/recruiter/39-do-reference-checks|Chapter 39 — Do reference checks]]
