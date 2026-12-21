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

## 2026-12-21 — app commit `fbb163f3c` (main)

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
