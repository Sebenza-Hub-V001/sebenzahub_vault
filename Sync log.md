---
title: "Sync log"
type: overview
created: 2026-12-21
updated: 2026-12-21
tags: [sync, maintenance]
status: active
---

# Sync log

One entry per vault sync against the Sebenza Hub app code (`Sebenza_Hub_Claude_V2`). The newest entry is at the top. The **app commit** is the last commit read; the next sync starts from it. Full details of each sync are in the activity log (`log.md`).

> **Branch tracked:** from 2026-12-21 syncs read the app's **GitHub default branch**, `claude/build-sebenza-hub-website-559Nz` (Wes's choice). Earlier entries read `main`.

## 2026-12-21 (second sync) — branch `claude/build-sebenza-hub-website-559Nz`, app commit `9df6bcf0f`

- **Branch read:** `origin/claude/build-sebenza-hub-website-559Nz` (confirmed as the GitHub default branch), merge of PR #8581 (2026-12-21 04:29). Previous sync: `fbb163f3c` on `main`, whose tree matches this branch at `13baf48fe`, so the delta is 97 commits.
- **Notes added:** none
- **Notes changed (12):**
  - [[01 How-To Documents/recruiter/04.5-how-we-charge]] — usage rows, Free "Up to 5 at a time", Tax Hub tax year
  - [[01 How-To Documents/recruiter/05-agency-profile]] — one agency size list; social links on the agency page
  - [[01 How-To Documents/recruiter/06-ai-profile-assets]] — agency page shows social links
  - [[01 How-To Documents/recruiter/08-adding-clients]] — client import checks links
  - [[01 How-To Documents/recruiter/17-screening-tools]] — reference requests and reminders are emailed
  - [[01 How-To Documents/recruiter/18-interview-scheduling]] — scorecards from the candidate card count; draft finish date
  - [[01 How-To Documents/recruiter/21-recording-a-placement]] — online applicants' offers; own currency
  - [[01 How-To Documents/recruiter/23-templates-sequences-chatbot]] — only three live triggers; Coming soon / Never runs; negative delay refused
  - [[01 How-To Documents/recruiter/27-popia-in-practice]] — footer for people with no account; Find Talent unsubscribe; no placeholder Information Officer
  - [[01 How-To Documents/recruiter/30-marketing-referrals-nps]] — Request Feedback emails the survey
  - [[index]] and `log.md`
- Also changed: [[02-concepts/public-help-pages]] (screenshot placeholders); `log.md` got frontmatter with `updated`.
- **Screenshot placeholders added (12):**
  - Ch 3 — Bring your book: which list is this?
  - Ch 4 — Home: stored read
  - Ch 4.5 — Billing Overview: Feature Usage on Free
  - Ch 5 — Profile: Credentials
  - Ch 6 — Public card as clients see it
  - Ch 20 — Accepted offer: Create the placement
  - Ch 21 — Record slip filled from an offer; Void a placement recorded in error
  - Ch 23 — Automation trigger picker
  - Ch 27 — Appoint Information Officer
  - public-help-pages — Watch Videos with the portal picker; Knowledge Base Articles list
- **Notes removed:** none
- **Not written up:** new API keys and webhook signing secrets are shown once after create (no page covers them); integration cards no longer show internal setting names and only call WhatsApp connected when Meta accepts it; the EE Setup tab opens again; the client revenue report reads placements; approvals decide one step at a time with an audit entry; the funnel counts only your firm; the Offers tabs draw again; Most Popular badge only on Starter; script links refused; admin bulk verify; chatbot simulator scoping; email plain-text copy.

## 2026-12-21 — branch `main`, app commit `fbb163f3c`


- **Branch read:** `origin/main`, merge of PR #8437 (2026-12-20 14:05). Previous sync: `46123adf6` (2026-12-18).
- **Range:** 201 commits, about 70 merged PRs. User-facing changes only; test, CI and dependency changes were skipped.
- **Notes added (2):**
  - [[02-concepts/public-help-pages]] — Watch Videos portal picker and the new Knowledge Base Articles page
  - [[Sync log]] — this note
- **Notes changed (16):**
  - [[01 How-To Documents/recruiter/index]] — status date
  - [[01 How-To Documents/recruiter/03-agency-onboarding]] — what Bring your book really imports
  - [[01 How-To Documents/recruiter/04-the-recruiter-dashboard]] — read stamp, stored read, Refresh, per-user storage
  - [[01 How-To Documents/recruiter/05-agency-profile]] — working hours removed; what the card prints; contact opt-in; POPIA text; link rules
  - [[01 How-To Documents/recruiter/06-ai-profile-assets]] — card does not print badges, tier, capacity, testimonials or POPIA
  - [[01 How-To Documents/recruiter/08-adding-clients]] — format checks on website, LinkedIn, VAT and registration number
  - [[01 How-To Documents/recruiter/11-posting-a-job]] — OFO titles tagged to sub-industries
  - [[01 How-To Documents/recruiter/16-the-pipeline]] — scorecards filed in Scheduling count
  - [[01 How-To Documents/recruiter/20-making-an-offer]] — Create the placement opens a prefilled slip
  - [[01 How-To Documents/recruiter/21-recording-a-placement]] — void a placement recorded in error
  - [[01 How-To Documents/recruiter/27-popia-in-practice]] — email footer reason, book-import deletions, "not confirmed yet" reasons
  - [[01 How-To Documents/recruiter/29-career-site-brand]] — accents folded in links
  - [[02-concepts/authentication]] — sign-out clears per-user Home data
  - [[02-concepts/seo-strategy]] — link to the new public help pages note
  - [[03-workflows/recruiter-journey]] — card contents, offer hand-off, void
  - [[index]] and `log.md`
- **Notes removed:** none
- **Not written up:** the manager portal leave-day timezone fix (no page covers leave days in that detail), the slip picker layering fix, the AI pitch prompt reading saved hours, and internal test, CI and boot changes.
