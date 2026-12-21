---
title: "Public help pages: Watch Videos and Knowledge Base Articles"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, public-site, help, video, knowledge-base, recruiter, individual, business]
sources: [Sebenza_Hub_Claude_V2 @ fbb163f3c]
status: active
confidence: high
user-types: [individual, recruiter, business]
---

# Public help pages: Watch Videos and Knowledge Base Articles

Sebenza Hub's public website has two help pages that anyone can open without signing in. Both are reached from the top menu of the public site.

## Watch Videos (`/watch-videos`)

A **Watch Videos** link sits in the public site's top menu.

- Each topic has a **landscape** and a **portrait** video. The format toggle reads **Landscape Videos** / **Portrait Videos**.
- A **portal picker** filters the list: **All**, **Recruiters**, **Individuals** or **Businesses**. The choice is kept in the address (`?portal=`), so a filtered list can be shared as a link. A portal with no videos says so.
- Topics today (app commit `fbb163f3c`, 2026-12-20):

| Topic | Portal |
|---|---|
| What is Sebenza Hub? | All |
| Compare Candidates | Recruiters |
| Adding Clients | Recruiters |
| Set Up Your Profile as an Individual | Individuals |

There are no Business videos yet, so the **Businesses** choice shows the empty message.

> [!screenshot] Screenshot needed: Watch Videos with the portal picker
> **Screen:** /watch-videos?portal=recruiters
> **Show:** The Watch Videos page with the portal picker set to **Recruiters**, the **Landscape Videos** / **Portrait Videos** toggle, and the Recruiter topics (Compare Candidates, Adding Clients).
> **Highlight:** The portal picker and the format toggle.
> **Data:** demo data only

## Knowledge Base Articles (`/knowledge-base`)

The top menu's **How-To Guide** dropdown (desktop and mobile) has four options: **How-To Guide - Job Seeker**, **How-To Guide - Recruiter**, **How-To Guide - Corporate** (these three open the public how-to manual site) and **Knowledge Base Articles**, which opens a page on the app itself.

- The page lists every article with a **search** box, an audience filter (**Choose who the guides are for**) and a part filter (**Choose a part**). Articles are grouped by part, such as "Part 1: …", with **Show more** paging. If nothing matches, it says **No guides match your search**.
- Each article opens at `/knowledge-base/<audience>/<slug>`, with its screenshots, an **On this page** list and links to the previous and next chapter.
- The article page stays white in dark mode, and long links wrap on phones.
- Articles are static HTML files kept in the app. First content (2026-12-20): two Recruiter chapters, **Create your account and name your agency** and **Find your way around**, both in Part 1.

> [!screenshot] Screenshot needed: Knowledge Base Articles list
> **Screen:** /knowledge-base (desktop, header **How-To Guide** menu open)
> **Show:** The Knowledge Base page with the search box, the **Choose who the guides are for** and **Choose a part** filters, and the two Recruiter articles grouped under Part 1. In a second shot, the header's How-To Guide dropdown open with its four options, including **Knowledge Base Articles**.
> **Highlight:** The search box and the Knowledge Base Articles menu item.
> **Data:** demo data only

## Key Points

- Both pages are public. They need no account.
- Watch Videos is for short screen recordings. Knowledge Base Articles is for written step-by-step guides with screenshots.
- New Knowledge Base articles come from the same How-To chapters as the recruiter manual, starting with [[01 How-To Documents/recruiter/02-create-your-account-and-name-your-agency|Chapter 2]] and [[01 How-To Documents/recruiter/03-find-your-way-around|Chapter 3]].

## Open Questions

- Which further How-To chapters will be added to Knowledge Base Articles, and in what order?
- Business videos for Watch Videos are not made yet.

## References

- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
- [[02-concepts/seo-strategy]] — the public pages are part of the public site's search footprint
- [[03-workflows/recruiter-journey]]
