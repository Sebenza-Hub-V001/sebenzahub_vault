---
title: "Chapter 84 — Build a team knowledge base"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, knowledge-base, wiki, ai, market-intel]
status: active
user-types: [recruiter]
part: "Part 13 — Account and help"
plan-chapter: 84
dashboard-path: /dashboard/recruiter/wiki
---

# Chapter 84 — Build a team knowledge base

Every agency builds up know-how: what each client likes, how a role really works, what the market is paying. Too often it lives in someone's head or a pile of emails. The **Knowledge Base** turns it into wikis: sets of linked pages that AI writes and keeps organised from the documents you give it. In this chapter you create a wiki, add your first sources, turn them into pages, and ask it questions.

## Where it lives

Open **Wikis** in the side menu (Account): [https://www.sebenzahub.co.za/dashboard/recruiter/wiki](https://www.sebenzahub.co.za/dashboard/recruiter/wiki).

The page is called **Knowledge Base**. It lists your wikis as cards, each with its number of pages and sources and when it was last updated.

Each wiki you create is yours. Only you see it when you sign in.

## 1. Create a wiki

1. Click **Create Wiki** (or **Create Your First Wiki** if you have none yet).
2. Give it a **Name**, such as "Client Intel", "Market Research" or "Tech Talent".
3. Add a **Description** if you like, saying what it's about.
4. Click **Create Wiki**.

The wiki opens straight away. It starts with one page, **Index**, which lists your pages as the wiki grows.

> [!screenshot] Screenshot needed: Create a wiki
> **Screen:** /dashboard/recruiter/wiki → **Create Wiki**
> **Show:** The Knowledge Base page with two demo wiki cards (pages and sources counts, Updated date), and the Create a New Wiki dialog open with Name and Description filled in.
> **Highlight:** The **Create Wiki** button in the dialog.
> **Data:** demo data only

Tip: make one wiki per subject rather than one for everything. "Client Intel" and "Market Research" stay easier to search than one big wiki.

## 2. Find your way around a wiki

Inside a wiki, its name and description are at the top, with a **Back** button and badges for the number of pages and sources.

On the left are five tabs, shown as icons:

| Tab | What it's for |
|---|---|
| **Pages** | Every page, grouped by type. Click one to read it on the right. |
| **Sources** | The documents you've added, and the button to turn them into pages |
| **Chat** | Ask the wiki a question, and run a health check |
| **Log** | Everything that's happened in this wiki, in order |
| **Graph** | Every page and how many links connect them |

> [!screenshot] Screenshot needed: Inside a wiki
> **Screen:** /dashboard/recruiter/wiki/{wiki} → **Pages**
> **Show:** The wiki header with its name, **Back** button and pages and sources badges, the five icon tabs on the left with **Pages** open and pages grouped by type (index, client, role, market-intel), and one page open on the right with its type badge, linked page names and the "Referenced by" and "Links to" lists.
> **Highlight:** The five icon tabs.
> **Data:** demo data only

## 3. Add a source

Sources are what the wiki learns from: a client brief, a job spec, notes from a call, a market report.

1. Open the **Sources** tab and click **Add Source**.
2. Give it a title, such as "Client Brief" or "Job Spec".
3. Pick the type: **Text**, **Markdown** or **URL / Article**.
4. Paste the content into the big box. For an article, paste the article's text itself, not only its link.
5. Click **Add Source**. It shows in the list as **pending**.

> [!screenshot] Screenshot needed: Add a source
> **Screen:** /dashboard/recruiter/wiki/{wiki} → **Sources** → **Add Source**
> **Show:** The Add Source dialog with a demo title ("Client Brief"), the type set to Text and demo text pasted in, and the Sources list behind it with one source marked pending and its **Ingest** button.
> **Highlight:** The **Add Source** button in the dialog.
> **Data:** demo data only

Only add what you're allowed to keep. Leave out candidates' ID numbers, health details and anything else personal that the wiki doesn't need.

## 4. Turn the source into pages

1. On **Sources**, click **Ingest** beside the source.
2. Wait while it shows **processing**. The AI reads the source, writes a summary page, creates or updates pages for the clients, roles and ideas it finds, links them together and updates the **Index**.
3. When it's done, the source shows **ingested** and a message says how many pages were made.
4. Open **Pages** to read them. Click any underlined page name to jump to that page.

If a source shows **error**, read the message under it and click **Retry**. Click the bin icon to remove a source you don't need.

> [!screenshot] Screenshot needed: Ingested source
> **Screen:** /dashboard/recruiter/wiki/{wiki} → **Sources**
> **Show:** The Sources list with one source marked ingested, one marked pending with its **Ingest** button, and one marked error with its message and **Retry** button.
> **Highlight:** The **Ingest** button.
> **Data:** demo data only

Read the new pages. The AI does the filing, but you know your clients. If something is wrong, add a corrected source and ingest it.

## 5. Ask your wiki a question

1. Open the **Chat** tab.
2. Type a question, such as "What does this client look for in a finance manager?"
3. Click **Ask**. The **AI Answer** appears on the right, with **Citations** naming the pages it used. Click a citation to open that page.
4. Want to keep the answer? Click the save button beside **Ask** instead. It asks your question and saves the answer as a new page.

> [!screenshot] Screenshot needed: Ask the wiki
> **Screen:** /dashboard/recruiter/wiki/{wiki} → **Chat**
> **Show:** The Chat tab with a demo question typed in, the **Ask** button and the save button beside it, **Health Check** below, and the AI Answer card on the right with its Citations badges.
> **Highlight:** The **Ask** button.
> **Data:** demo data only

## 6. Keep it healthy

On the **Chat** tab, click **Health Check** now and then. It looks for problems, such as pages that disagree, pages nothing links to, content that looks out of date and topics that deserve a page, and lists suggestions. If all is well it says **Wiki is healthy!**

**Log** shows every change, so you can see what was added and when. **Graph** lists every page with its type, and how many links join them.

## Plans and AI use

Ingest, Ask and Health Check use AI. They count toward a monthly limit that grows with your plan. The Free plan's limit is small (10 a month), so start with your most useful sources.

## Deleting

To delete a wiki, click the bin icon on its card on the Knowledge Base page. It's deleted straight away, with no "are you sure?" step, so take care.

## Pro tips

- **Ingest after every client briefing.** Paste your notes in while they're fresh.
- **Name sources clearly**, with the client and date, so the Log makes sense later.
- **Ask before you pitch.** A quick question pulls together everything you know about a client.
- **Save good answers as pages**, so you don't pay for the same answer twice.

## Checklist

- [ ] You've created a wiki for one subject
- [ ] You've added and ingested at least two sources
- [ ] You've read the pages the AI made
- [ ] You've asked a question and saved a useful answer as a page
- [ ] You've run a Health Check

## Features covered in this chapter

| # | Feature | Page and tab |
|---|---------|-------|
| 1 | Create and list wikis | Wikis (Knowledge Base) |
| 2 | Read pages and follow links | Wikis → a wiki → Pages |
| 3 | Add and ingest sources | Wikis → a wiki → Sources |
| 4 | Ask questions and save answers | Wikis → a wiki → Chat |
| 5 | Health check | Wikis → a wiki → Chat |
| 6 | Activity log and link graph | Wikis → a wiki → Log, Graph |

## Next chapter

[[01 How-To Documents/recruiter/85-manage-your-billing|Chapter 85 — Manage your billing]]

## References

- [[02-concepts/ai-features]] — How AI helps across Sebenza Hub
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/85-manage-your-billing|Chapter 85 — Manage your billing]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
