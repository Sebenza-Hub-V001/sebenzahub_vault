---
title: "Chapter 15 — Knowledge base"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, knowledge-base, wiki, documentation, ai]
status: active
user-types: [business]
---

# Chapter 15 — Knowledge base

Most corporate hiring teams have a quiet documentation problem: hiring managers ask the same five questions every quarter, the answer lives in a half-remembered email or a Confluence page nobody can find, and the recruiter retypes the answer one more time. The Knowledge Base inside Sebenza Hub is where you write those answers down once, link them together, and keep them in the same platform as the candidates the questions are about.

This chapter covers the three Knowledge Base screens — the **Knowledge Base** list (where you see and create wikis), the **wiki viewer** (where you add sources, browse pages, ask questions and run a health check), and the **page screen** (where you read and edit one page).

### Knowledge Base — _Tier: Standard_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/wiki](https://www.sebenzahub.co.za/dashboard/business/wiki). In the sidebar, open the **Knowledge Base** group and click **My Wikis**.

## What it's for

The page describes itself as "AI-powered wikis for workforce planning, policies, vendors, and company operations." Use it for internal documentation that belongs near the hiring system rather than in a separate intranet:

- **Departments** — what each team does, how they hire, the seniority bands they use.
- **Policies** — the EE plan, the leave policy, the disciplinary process, the WFH stance.
- **Workforce plans** — the long-form context around the numbers in Workforce Planning (Chapter 13).
- **Vendors** — who each agency is, what they're good at, who their primary contact is, what to watch out for.
- **Onboarding processes** — the role-by-role version of onboarding for each role family.
- **Compliance frameworks** — the long-form context around POPIA, B-BBEE, and EE that doesn't fit on the dedicated compliance pages.

**How pages get made.** You don't type pages from scratch. You paste in a **source** (a policy, a vendor contract summary, meeting notes) and click **Ingest**. The AI reads it, writes a summary page, creates or adds pages for the key topics it finds, links them with `[[Page Title]]` links, and updates the wiki's **Index** page. You can then edit any page by hand.

**Page types.** Every page carries a colour-coded type tag. A business wiki uses these types: summary, entity, concept, comparison, synthesis, department, policy, process, vendor, and custom, plus the **Index** page every wiki starts with. The AI picks the type when it creates a page: source summaries are `summary` pages, and answers you save from the Chat tab are `synthesis` pages. You can't change a page's type yourself.

**What a page can contain.** Pages are written in simple markdown: headings (`#`, `##`, `###`), **bold**, _italic_, `inline code`, lists that start with `- `, and **wiki-links** in `[[Page Title]]` format.

## Create a wiki

1. Open **Knowledge Base → My Wikis** from the sidebar.
2. Click **Create Wiki** (or **Create Your First Wiki** if you have none yet).
3. In the **Create a New Wiki** box, type a **Name** (e.g. "Vendor Intel", "Company Policies", "Workforce Plan FY25") and an optional **Description**, then click **Create Wiki**.
4. You'll see "Wiki created" and land straight inside the new wiki. It starts with one page: **Index**.

> [!screenshot] Screenshot needed: Create a New Wiki dialog
> **Screen:** /dashboard/business/wiki → Create Wiki
> **Show:** The Knowledge Base page with two or three wiki cards (name, description, page and source counts, "Updated" date) behind the open "Create a New Wiki" dialog with Name and Description filled in
> **Highlight:** The Create Wiki button in the dialog
> **Data:** demo data only

You can have as many wikis as you like. Splitting by topic (one for vendors, one for policies, one for the workforce plan) keeps each wiki small enough to actually browse. Lumping everything into one wiki makes search worse over time.

Each wiki card shows its page count, source count and when it was last updated. The bin icon on a card **deletes the wiki straight away, with no "are you sure" step**, so click it with care.

## Add sources and build pages

Inside a wiki, the left panel has five icon tabs: **Pages**, **Sources**, **Chat**, **Log** and **Graph**. Hover an icon to see its name.

1. Open the **Sources** tab (the upload icon) and click **Add Source**.
2. Give it a title (e.g. "HR Policy", "Vendor Contract", "Meeting Notes").
3. Pick a type: **Text**, **Markdown**, or **URL / Article**. For a URL or article, paste the article's text: the wiki does not fetch web pages for you.
4. Paste the content into the big box and click **Add Source**. The source appears in the list as **pending**.
5. Click **Ingest** on the source. When it finishes, you'll see "Source ingested" with a short summary, and the source moves to **ingested**. If something goes wrong it shows **error** with the reason, and the button changes to **Retry**.

> [!screenshot] Screenshot needed: Add Source dialog
> **Screen:** /dashboard/business/wiki/:id → Sources tab → Add Source
> **Show:** The Add Source dialog with a title, the type dropdown on Text, and pasted policy text; behind it the Sources list with one ingested and one pending source
> **Highlight:** The Ingest button on the pending source
> **Data:** demo data only

Ingest, Ask and Health Check use AI, so each run counts toward your plan's AI usage. A source you no longer need can be removed with its bin icon.

## Browse and link

The **Pages** tab lists every page, grouped by type. A small number next to a page title is how many other pages link to it. Click a page to read it on the right. Under the page you'll see **Referenced by:** (pages that link here) and **Links to:** (pages this one links to). Click any of them, or any `[[link]]` in the text, to jump to that page.

> [!screenshot] Screenshot needed: Wiki viewer with a page open
> **Screen:** /dashboard/business/wiki/:id → Pages tab
> **Show:** The wiki name with page and source count badges at the top, the Pages list grouped by type on the left, and a policy page open on the right with its type tag, "Updated" time, and the Referenced by / Links to badges underneath
> **Highlight:** The Referenced by and Links to badges
> **Data:** demo data only

Wiki-links match a page in the same wiki by its title. A link to a page that doesn't exist yet still shows as a link, but opens "Page not found." The wiki doesn't create empty stub pages for you.

The **Graph** tab lists every page with its type tag and shows how many pages ("nodes") and links ("edges") the wiki has. Use it with the link counts on the Pages tab to find orphaned pages (nothing links to them, probably forgotten) and central pages (lots of links, worth keeping current).

The **Log** tab is the wiki's activity history: each wiki created, source added, ingest, question and health check, with the time it happened.

## Ask questions and check health

Open the **Chat** tab (the brain icon):

- Type a question (e.g. "What is our notice period for senior staff?") and click **Ask**. The answer appears on the right as **AI Answer**, built only from your wiki's pages, with **Citations** you can click to open the pages it used.
- Click the save icon next to **Ask** to ask the question and **save the answer as a new page** in the wiki.
- Click **Health Check** to have the AI review the wiki. It lists issues such as orphan pages, contradictions, stale content, missing pages, missing links and gaps in coverage, or tells you "Wiki is healthy!"

> [!screenshot] Screenshot needed: Wiki Chat answer and Health Check
> **Screen:** /dashboard/business/wiki/:id → Chat tab
> **Show:** A question in the Chat box, the AI Answer card with two Citations badges, and the Health Check card below it listing two issues with their type badges
> **Highlight:** The save icon next to Ask, and the Health Check button
> **Data:** demo data only

## Edit a page

The wiki viewer shows pages read-only: there's no Edit button there. Each page also has its own screen, at the wiki's address followed by `/page/` and the page's short name (for example `/dashboard/business/wiki/<wiki>/page/leave-policy`). That screen shows a **Knowledge Base / Wiki / page title** trail at the top and an **Edit** button.

1. Click **Edit**.
2. Change the page title or the markdown text.
3. Click **Save**. You'll see "Page updated". Changes go live as soon as you save; there's no draft mode. **Cancel** throws away your changes.

When you save, the page's links are worked out again, so new `[[links]]` you add show up under **Links to** straight away. A **Metadata** box under the page shows extra details the AI stored, such as which source a summary came from.

> [!screenshot] Screenshot needed: Wiki page in edit mode
> **Screen:** /dashboard/business/wiki/:id/page/:slug → Edit
> **Show:** The Knowledge Base / Wiki / page title trail, the page type tag, the title box and markdown text box in edit mode, and the Save and Cancel buttons
> **Highlight:** The Save button
> **Data:** demo data only

## How to organise it

A few patterns that work in practice for corporate operations:

- **One wiki per durable topic.** Vendors, policies, workforce plan, onboarding by role family. Resist the temptation to make a single "Company Wiki" that contains everything — it becomes unfindable within a quarter.
- **Feed it clean sources.** The AI chooses page types and links from what you paste in. A tidy, well-titled source gives you tidy, well-typed pages.
- **Link aggressively.** A vendor page that mentions a department should link to that department's page. When you edit a page, add the `[[links]]` the AI missed. The wiki becomes more useful as the links thicken.
- **Set a quarterly review cadence.** Run **Health Check**, then fix what it finds. Pages that haven't been touched in six months are probably stale. Pages that disagree with each other are worse than no pages. Schedule a 30-minute quarterly walkthrough with the operations owner.

## Honest scope

The Knowledge Base is **internal**. There is no public-facing publishing surface — these are pages for you, not pages your candidates will see. If you want a candidate-facing FAQ, that lives on your career page (covered in branding setup, Chapter 3) and is separate.

Each wiki belongs to the person who created it. It shows in their **My Wikis** list only, so a colleague who signs in with their own login won't see it.

It also is not the place for documents that need to be filed, signed, or have a legal lifecycle of their own — contracts, signed offer letters, EE submissions. Those live where they belong (Offer Letters in Chapter 9, EE submissions in Chapter 12). The Knowledge Base is for the running prose around them.

## Checklist

- [ ] You've created at least one wiki for a durable topic — vendors, policies, or onboarding playbooks
- [ ] You've added and ingested at least one source, and checked the pages it created
- [ ] Wiki-links are used between related pages so the Graph and link counts are useful
- [ ] You've tried **Ask** on the Chat tab and saved a useful answer as a page
- [ ] A quarterly **Health Check** is scheduled to retire stale pages and reconcile contradictions
- [ ] You know the Knowledge Base is internal and tied to your own login — candidate-facing content goes on the career page instead

## Features covered in this chapter

| # | Feature | Tier | Route |
|---|---------|------|-------|
| 1 | Knowledge Base (My Wikis) | Standard | [https://www.sebenzahub.co.za/dashboard/business/wiki](https://www.sebenzahub.co.za/dashboard/business/wiki) |
| 2 | Wiki viewer (Pages, Sources, Chat, Log, Graph) | Standard | `/dashboard/business/wiki/:id` (per-wiki URL) |
| 3 | Wiki page screen (read and edit) | Standard | `/dashboard/business/wiki/:id/page/:slug` (per-page URL) |

## References

- [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your organisation]]
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
- [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]
