---
title: "Chapter 23 — Add and import candidates"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, candidates, bulk-import, cv-parsing, popia]
status: active
user-types: [recruiter]
part: "Part 5 — Find and organise candidates"
plan-chapter: 23
dashboard-path: /dashboard/recruiter/candidates
---

# Chapter 23 — Add and import candidates

Your candidate database is your agency's biggest asset. This chapter shows you how to fill it: add one person by hand, add one person from a CV, or bring in many at once from a spreadsheet or a batch of CVs. At the end you'll check what each import added on the **Imports** tab.

Every way in asks one question first: **why may you hold this person's details?** Sebenza Hub records your answer and emails the person a notice that you hold their details. That keeps you on the right side of POPIA from day one.

## Where it lives

Open **Candidates** in the side menu (Jobs & Sourcing): [https://www.sebenzahub.co.za/dashboard/recruiter/candidates](https://www.sebenzahub.co.za/dashboard/recruiter/candidates).

The page opens on the **Database** tab: every person your agency holds, in one list. The two buttons you need in this chapter sit at the top: **Add candidate** and **Import…**.

> [!screenshot] Screenshot needed: Candidates database
> **Screen:** /dashboard/recruiter/candidates → Database
> **Show:** The Candidates page with the tab strip (Database, Board, Consent, Duplicates, Coverage, Imports, Retention, Rediscover, Exports), the search box and a list of candidate records
> **Highlight:** The Add candidate and Import… buttons
> **Data:** demo data only

If your database is empty, the page says **No candidates yet** and offers **Add candidate** straight away.

## The four ways in

Click **Add candidate**. The **Add to the database** sheet opens. Under **How to add** you pick one of four starts:

| Start | Best for | What you click |
|---|---|---|
| **Type in** | One person you spoke to on the phone or met at an event | **Add candidate** |
| **Upload a CV** | One person who sent you a CV | **Parse the CV and add** |
| **From spreadsheet** | A list you already keep in Excel or CSV | **Open the import wizard** |
| **Bulk CV import** | A batch of CV files | **Open the bulk CV wizard** |

The **Import…** button on the page opens the spreadsheet and bulk CV wizards too.

![[r-ch14-csv-bulk-import.png]]

> [!screenshot] Screenshot needed: Add to the database sheet (r-ch14-csv-bulk-import.png)
> **Screen:** /dashboard/recruiter/candidates → Add candidate
> **Show:** The Add to the database sheet with the four ways in (Type in, Upload a CV, From spreadsheet, Bulk CV import), From spreadsheet selected, and the Why may you hold this person's details? question
> **Highlight:** The four ways in and the POPIA question
> **Data:** demo data only

## The POPIA question

Before anything is added, the sheet asks **Why may you hold this person's details?** Pick one answer:

- **They gave us permission to keep their details** (consent).
- **They asked us to help them find work.**
- **We want to consider them for suitable jobs (legitimate interest).** Use this for someone you found yourself, such as a referral.

Then tick the box: *"I confirm we have a lawful reason to hold this person's details. If they have an email address, we will email them a notice saying we hold them."*

Nothing is ticked or picked for you, and nobody is added until you've answered both. The two wizards ask the same question once for the whole file.

## 1. Type someone in

1. Click **Add candidate** and choose **Type in**.
2. Fill in **Full name** (the only field you must fill in), then **Email**, **Phone**, **City** and **Province**.
3. Pick a **Source** (for example Referral, LinkedIn, Job Fair or CV Upload) and an **Availability** (Immediately, 2 Weeks, 1 Month, 2 Months, 3+ Months or Not Available). Leave availability on **Not asked yet** if you don't know.
4. Add **Tags**, separated by commas, such as skills. A tag can't start with "stage:". You move people between stages on the stage rail instead.
5. Answer the POPIA question and tick the box.
6. Click **Add candidate**.

A message confirms the person was added, which reason was recorded, and whether their POPIA notice is queued. If there's no email address, no notice can go, and the record says so.

### The duplicate check as you type

While you type, Sebenza Hub checks your database for the same phone number, email or name. If it finds a match, the sheet says **Looks like** and names the record, with the reason (for example "same email"). You can:

- Click **Open [name]'s record** to update that record instead. This is usually right.
- Click **Add anyway** if it really is a different person. Both records will then show each other when you run **Find duplicates** (Chapter 25).

> [!screenshot] Screenshot needed: Type in with a duplicate warning
> **Screen:** /dashboard/recruiter/candidates → Add candidate → Type in
> **Show:** The Type in form with Full name, Email, Phone, City, Province, Source, Availability and Tags filled in, and the "Looks like" warning naming an existing record with "same email" and the Add anyway button
> **Highlight:** The Looks like warning and its two buttons
> **Data:** demo data only

## 2. Add one person from a CV

1. Click **Add candidate** and choose **Upload a CV**.
2. Drop a CV on the box, or click it and choose a file. PDF or DOCX.
3. Answer the POPIA question and tick the box.
4. Click **Parse the CV and add**.

The AI reads the CV and creates the record: name, contact details, roles, education and skills. One CV makes one record. The first time you use it, Sebenza Hub asks for your AI consent, because an AI model reads the CV.

> [!screenshot] Screenshot needed: Upload a CV
> **Screen:** /dashboard/recruiter/candidates → Add candidate → Upload a CV
> **Show:** The Upload a CV start with a chosen PDF ("Chosen: demo-cv.pdf"), the POPIA question answered and the tick box ticked
> **Highlight:** The Parse the CV and add button
> **Data:** demo data only

## 3. Import a spreadsheet

Use this for a list you already keep. Click **Add candidate → From spreadsheet → Open the import wizard**, or **Import…** on the page. The **Import Candidates** wizard has four steps.

1. **Upload.** Drop a CSV or Excel file (.csv, .xlsx or .xls, up to 10 MB or 10,000 rows). Not sure how to lay it out? Click **Download CSV template**. It has the columns Full Name, Email, Phone, City, Province, Source, Tags, Summary and Availability.
2. **Map columns.** For each column in your file, pick the field it fills, or **Ignore** it. You must map **Full Name**, or map both **First Name** and **Last Name** and Sebenza Hub joins them. Click **Next: Preview**.
3. **Preview.** You see **Total**, **Valid**, **Duplicates** and **Errors**, and the first valid rows. Open **Show rows with errors** to see what's wrong with a row. Then choose what happens when a person is already in your candidate database:
   - **Skip** keeps the existing record untouched (safest).
   - **Update** merges the new values into the existing record.
   - **Create anyway** makes a new record even if a match exists.

   A line under the choice tells you exactly what the import will do, for example "This import will: 40 created · 5 updated". Answer the POPIA question for the whole file, then click the import button.
4. **Done.** You see how many records were **Created**, **Updated** and **Skipped**, and any **Errors**. Open **View error details** to fix those rows and import them again. Click **Import another file** to carry on.

> [!screenshot] Screenshot needed: Spreadsheet import preview
> **Screen:** /dashboard/recruiter/candidates → Import… → Import Candidates (step 3. Preview)
> **Show:** The Import Candidates wizard on Preview, with the Total, Valid, Duplicates and Errors counts, the Skip / Update / Create anyway choice, the "This import will" line and the first valid rows
> **Highlight:** The duplicate choice and the "This import will" line
> **Data:** demo data only

## 4. Bulk import CVs

Use this when you have a pile of CV files. Click **Add candidate → Bulk CV import → Open the bulk CV wizard**, or **Import…** on the page. The **Bulk Import CVs** wizard has four steps: **Select**, **Review**, **Import** and **Done**.

1. **Select.** Drop up to 50 CV files at once (PDF, DOCX or DOC, up to 10 MB each), or click **Choose files**. Bulk CV import starts on the Starter plan. On the Free plan the wizard explains this and offers **View plans**. Click **Next**.
2. **Review.** Sebenza Hub first checks for CVs your team already has. You see **Total files**, **Will import** and **Exact dupes (skipped)**. A bar shows how many AI-read CVs your plan has left this month, and how many will remain after this batch. Then choose what happens when a CV's email or name matches an existing candidate:
   - **Skip** keeps the existing record untouched (safest).
   - **Update** attaches the new CV to the existing candidate, fills in what the record is missing without overwriting anything, and refreshes work history, education, certifications and skills.
   - **Create anyway** makes a new candidate even if a match exists.

   Answer the POPIA question for the whole batch, then click **Import N CVs**.
3. **Import.** The AI reads each CV in turn and shows how many are done. You can close the wizard. The import carries on, and you can reopen it to check.
4. **Done.** The heading says **Import complete**, **Imported with errors** or **Import failed**, with how many were **Created**, **Updated** and **Skipped**, and any **Errors**. Open **Per-file details** to see what happened to each file.

Each CV is read for contact details, summary, skills, languages, work history, education, certifications, projects and awards.

> [!screenshot] Screenshot needed: Bulk CV import review
> **Screen:** /dashboard/recruiter/candidates → Import… → Bulk Import CVs (step 2. Review)
> **Show:** The Review step with Total files, Will import and Exact dupes (skipped), the AI-parsed CVs this month bar, the Skip / Update / Create anyway choice and the Import button
> **Highlight:** The monthly CV bar and the Import button
> **Data:** demo data only

## 5. Check the import on the Imports tab

Open **Candidates → Imports**: [https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=imports](https://www.sebenzahub.co.za/dashboard/recruiter/candidates?tab=imports).

Every spreadsheet and bulk CV import gets a card, newest first (the 25 newest are shown). Each card shows:

- Whether it was a **Spreadsheet** or **Bulk CVs**, and the file name.
- Its status: **Completed**, **Still running** or **Failed**.
- When it ran.
- **Rows in the file**, **Added or updated**, **Skipped** and **Errors**. Added and updated people are counted together in one number.
- The **Duplicate rule** you chose, such as "Skip a row that matches a record".

If you haven't imported anything yet, the tab says so.

> [!screenshot] Screenshot needed: Imports tab
> **Screen:** /dashboard/recruiter/candidates?tab=imports
> **Show:** Two import cards, one Spreadsheet and one Bulk CVs, each with its status pill, date, Rows in the file, Added or updated, Skipped, Errors and Duplicate rule
> **Highlight:** The Added or updated and Errors counts
> **Data:** demo data only

## Pro tips

- **Clean the spreadsheet first.** One person per row, one email per cell. The preview catches errors, but a tidy file imports in one go.
- **Start with Skip.** It never touches records you already have. Switch to Update only when you know the file is newer.
- **Pick the reason carefully.** You can't change a recorded reason from the Candidates page later.
- **Agree on tags as a team.** "Cape Town", "CPT" and "cape-town" all at once make search weaker.

## Checklist

- [ ] You've added one candidate by typing them in
- [ ] You've added one candidate from a CV
- [ ] You've downloaded the CSV template and imported a spreadsheet
- [ ] You've run a bulk CV import (Starter plan and up)
- [ ] You've checked the result on the **Imports** tab
- [ ] You answered the POPIA question honestly every time

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Add to the database (Type in, Upload a CV) | Candidates → Add candidate |
| 2 | Duplicate check as you type | Candidates → Add candidate → Type in |
| 3 | Import Candidates wizard | Candidates → Import… |
| 4 | Bulk Import CVs wizard | Candidates → Import… |
| 5 | Import history | Candidates → Imports |

## Next chapter

[[01 How-To Documents/recruiter/24-work-with-a-candidate-record|Chapter 24 — Work with a candidate record]]

## References

- [[01 How-To Documents/recruiter/24-work-with-a-candidate-record|Chapter 24 — Work with a candidate record]]
- [[01 How-To Documents/recruiter/25-keep-your-candidate-database-clean-and-lawful|Chapter 25 — Keep your candidate database clean and lawful]]
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]
- [[02-concepts/compliance]] — POPIA and lawful reasons
