---
title: "Chapter 10 — Add and import clients"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, clients, client-import, crm]
status: active
user-types: [recruiter]
part: "Part 3 — Clients"
plan-chapter: 10
dashboard-path: /dashboard/recruiter/clients
---

# Chapter 10 — Add and import clients

In Sebenza Hub, a **client** is a company that buys your placement services: the company you submit candidates to and earn fees from. Clients are full records, not notes on a job. Every job, submission, placement and invoice ties back to a client, so get your clients in first and the rest of the platform works.

In this chapter you'll add one client by hand, or bring in a whole list from a spreadsheet.

## Where it lives

Open **Clients** in the side menu (**Agency & Clients**): [https://www.sebenzahub.co.za/dashboard/recruiter/clients](https://www.sebenzahub.co.za/dashboard/recruiter/clients).

The Clients page is your client **book**. The two buttons you need for this chapter sit at the top right: **Import** and **Add client**.

![[r-ch08-client-list-view.png]]

> [!screenshot] Screenshot needed: Clients book (r-ch08-client-list-view.png)
> **Screen:** /dashboard/recruiter/clients → **Clients** tab
> **Show:** The Clients page with the Revenue YTD, Outstanding and Attention tiles, the status chips, the **Import** and **Add client** buttons, the tab row (Clients, Attention, Leaderboard, Breakdown, Renewals, Receivables, Quiet, Board, Calls), the search box, the tier chips (All tiers, Enterprise, Premium, Standard), and a list of demo clients.
> **Highlight:** The **Import** and **Add client** buttons.
> **Data:** demo data only

## Add one client

Click **Add client**. A panel opens.

At the top is a **Status** row: pick **Prospect**, **Qualified** or **Active** for a new client. **Key account**, **Dormant** and **Lost** are greyed out, because a client earns those later. Below it is a row of seven section tabs: **Company**, **Contacts**, **Agreement & terms**, **Compliance**, **Billing**, **First requisition** and **Source & notes**. Only the name is required. You can fill in the rest now, or from the client's record later.

### 1. Company

- **Registered or trading name**, for example "Polokwane Cold Storage (Pty) Ltd". This is the only field you must fill in.
- **Industry**, **Sub-industry**, **Company size**, **City and province** and **Website**.
- **Company registration no.** and **VAT number**.
- **Account manager**: you, or **Another consultant** (assign them after saving).

The name and VAT number are checked against your own book as you type, so you're warned if the client may already be there.

These fields are optional, but when you fill them in they must be in the right format, both here and when you **Edit** the client later:

| Field | Format |
|---|---|
| **Website** (and **LinkedIn URL** on Edit) | A full link that starts with `https://` |
| **VAT number** | 10 digits, starting with 4 (spaces are fine) |
| **Company registration no.** | `YYYY/NNNNNN/NN`, like `2019/123456/07` |

If one is wrong, nothing is saved. The panel jumps back to Company and marks the field to fix.

### 2. Contacts

Your people at the client: **Name**, **Their role** (for example "HR Manager"), **Email**, **Direct line or mobile** and how they **Prefer** to be reached (Not stated, Email, WhatsApp or Phone). Click **Add another** for more people, and **Make primary** on your day-to-day person.

### 3. Agreement & terms

- **Master services agreement**: where it stands (Not sent, Sent awaiting signature, or Signed — on file), with the date it was **Signed on**.
- **Commercial terms**: **Payment terms**, **Fee basis**, **Fee rate** (for example "15%" or "R48 000") and **Exclusivity**.

[[01 How-To Documents/recruiter/12-record-agreements-fees-and-documents|Chapter 12 — Record agreements, fees and documents]] explains each of these.

### 4. Compliance

Record where each document stands: **Data processing agreement** (POPIA), **B-BBEE certificate** (with its **Level** and **Expires** date), **Employment Equity** and **Tax clearance**.

### 5. Billing

**Invoice email**, **Billing contact**, **Invoice cadence** and **Billing address**. Currency is always ZAR here. Tick **Purchase order required before invoicing** if the client's finance team needs a PO number on every invoice.

### 6. First requisition (optional)

Tick **Open a role on save** to create the client's first job at the same time: **Role title**, **Seats**, **Industry**, **Sub-industry**, **Employment type**, **Location**, **Salary band** and **Brief**. The job then starts from these details instead of a blank form.

### 7. Source & notes

- **Source** and **Referred by**: where the client came from.
- **Tags**: your own labels. Press Enter to keep each one.
- **Internal note**: what you know that the fields don't say.

### Save

Click **Save client**. The top of the panel shows the client's **Account health** score as you fill in more, so you can see what's still missing.

![[r-ch08-add-client-form.png]]

> [!screenshot] Screenshot needed: Add client panel (r-ch08-add-client-form.png)
> **Screen:** /dashboard/recruiter/clients → **Add client**
> **Show:** The new client panel with the **Status** row (Prospect, Qualified, Active, then the greyed-out Key account, Dormant and Lost), the **Account health** tile, the seven section tabs, and the **Company** section filled in with a demo company name, industry, city and website.
> **Highlight:** The section tabs and the **Save client** button.
> **Data:** demo data only

## Import a list of clients

Have your clients in a spreadsheet? Click **Import** next to **Add client**. The **Import Clients** dialog has four steps:

1. **Upload**: drop a CSV or Excel file (.csv, .xlsx or .xls, up to 10 MB or 10,000 rows), or click **Choose file**. **Download CSV template** gives you a file with the right columns. Status accepts Prospect, Qualified, Active, Key account, Dormant or Lost; leave it blank for Active.
2. **Map columns**: match each column in your file to a client field. **Company Name** is the only one you must map. Click **Next: Preview**.
3. **Preview**: see how many rows are **Valid**, **Duplicates** or **Errors**. Choose what happens when a client already exists: **Skip** duplicates (safest), **Update** existing, or **Create anyway**. Then click the import button.
4. **Done**: how many clients were **Created**, **Updated** or **Skipped**, and any **Errors**.

The import checks website and LinkedIn links the same way the form does, and puts `https://` in front of a bare address such as `acme.co.za`.

> [!screenshot] Screenshot needed: Import clients preview
> **Screen:** /dashboard/recruiter/clients → **Import** → step 3, Preview
> **Show:** The **Import Clients** dialog on the Preview step, with the Total, Valid, Duplicates and Errors counts and the three choices for existing clients (Skip, Update, Create anyway).
> **Highlight:** The duplicate choices.
> **Data:** demo data only

## What comes next

- To open a client and work with its contacts, jobs, activity and status, see [[01 How-To Documents/recruiter/11-work-with-a-client-record|Chapter 11 — Work with a client record]].
- To record signed agreements, fees and documents, see [[01 How-To Documents/recruiter/12-record-agreements-fees-and-documents|Chapter 12 — Record agreements, fees and documents]].

## Pro tips

- **Add the client before you start sourcing for them.** Candidates sourced without a client record aren't tied to anything.
- **Hiring for your own agency?** Add your own agency as a client, so those jobs still link to a client.
- **Fill in the paperwork early.** Finance teams ask for registration, VAT and B-BBEE details at onboarding, and the Renewals tab can only warn you about what it knows.
- **Import with Skip first.** If your file has clients you already added, Skip keeps the records you have. Run it again with Update only when you mean to overwrite.

## Checklist

- [ ] You've added at least one client (even if it's your own agency, for direct hires)
- [ ] Each new client has a status, an account manager and at least one contact
- [ ] Website, VAT and registration numbers are in the right format
- [ ] If you had a spreadsheet, you've imported it and checked the Done step for errors

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Add client panel (seven sections) | Clients → **Add client** |
| 2 | Duplicate warning on name and VAT number | Clients → **Add client** → Company |
| 3 | First requisition on save | Clients → **Add client** → First requisition |
| 4 | Client import (upload, map, preview, done) | Clients → **Import** |

## Next chapter

[[01 How-To Documents/recruiter/11-work-with-a-client-record|Chapter 11 — Work with a client record]]

## References

- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
- [[01 How-To Documents/recruiter/11-work-with-a-client-record|Chapter 11 — Work with a client record]]
- [[01 How-To Documents/recruiter/12-record-agreements-fees-and-documents|Chapter 12 — Record agreements, fees and documents]]
- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[02-concepts/multi-tenancy]] — Why each agency has its own client list
