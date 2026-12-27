---
title: "Sync log"
type: overview
created: 2026-12-21
updated: 2026-12-27
tags: [sync, maintenance]
status: active
---

# Sync log

One entry per vault sync against the Sebenza Hub app code (`Sebenza_Hub_Claude_V2`). The newest entry is at the top. The **app commit** is the last commit read; the next sync starts from it. Full details of each sync are in the activity log (`log.md`).

> **Branch tracked:** from 2026-12-21 syncs read the app's **GitHub default branch**, `claude/build-sebenza-hub-website-559Nz` (Wes's choice). Earlier entries read `main`.

## 2026-12-27 (new How-To guides): app commit `93beebaa7`

- **Branch read:** `origin/claude/build-sebenza-hub-website-559Nz` at `93beebaa7` (2026-12-27 16:13). Previous sync: `442af88ec`. This sync covers the **recruiter How-To guides** in the app (chapters 1 to 57, updated on 27 December). It is not a check of every app change since the last sync.
- **How it was done:** the notes keep their names, headings and links. Wrong or missing facts were corrected against the guides, and pictures were swapped only where the screen changed. The guides were compared by their changes, their limits lists and the doubtful facts, not read word for word.
- **Recruiter chapters changed (52):** 1 to 26, 28 to 30, 32 to 34, 36 to 46, 48 and 50 to 57. Chapters 27, 31, 35, 47 and 49 did not change.
- **Later chapters that repeated an old fact (5):** 58 and 67 (Slack is set under **Settings → Integrations**), 68 (a client's reviewer needs a login), 85 (only Candidate Credits are for sale) and 86 (the AI Autopilot settings are saved but nothing uses them yet). Chapters 58 to 90 have no guide in the app yet.
- **Also changed:** [[03-workflows/recruiter-journey]], [[03-workflows/business-journey]], [[02-concepts/rbac]], [[02-concepts/multi-tenancy]] (team roles as they are today), [[index]].
- **Biggest corrections:** what the app records but does not send (invoices, offer letters, onboarding messages, client reminders), which settings only an owner or admin can change, import limits, and which AI and automation features act by themselves.
- **Pictures:** 127 in all, 79 replaced and 48 new, all with demo data. No longer used but kept in the folder: `recruiter-22-06-templates-and-rules.webp`, `recruiter-22-07-create-auto-posting-rule.webp`, `recruiter-85-06-credit-packs.webp`.
- **Screenshot placeholders:** none added. The one in chapter 53 is now a real picture.
- **Updated dates:** every note named here carries `updated: 2026-12-27`.

## 2026-12-25 (real screenshots, started): app commit `87e716a85`

- **What this is:** the screenshot placeholders in the three manuals are being replaced by real pictures, taken in a local copy of the app with made-up demo data. There were 739 placeholders at the start.
- **Recruiter chapter 5** ([[01 How-To Documents/recruiter/05-build-your-agency-profile]]): 5 placeholders replaced by 13 pictures. "Clients Only" removed from the note, because the app no longer offers it.
- **Recruiter chapters 2 to 4 and 6 to 14:** 62 placeholders replaced by 91 pictures. Text fixes: chapter 6 no longer lists "Clients Only"; in chapter 3 the **Create a job posting** window no longer asks for the title, client and town, so those are now filled in on the create pane. The Desk Agent answer in chapter 3 is a sample answer on demo data.
- **Recruiter chapters 15 to 23:** 51 placeholders replaced by 67 pictures. Sample AI results on demo data: the description and the graded advert in chapter 17, the screening criteria and scores in chapter 20.
- **Recruiter chapters 24 to 33:** 51 placeholders replaced by 59 pictures. Text fixes: the button in chapter 25 is **Merge**; in chapter 28 the email sheet has no Template or Language picker, and its send button shows the number of people. Sample AI results on demo data: the ranking and the company estimate in chapter 29, the verdict check and the prediction in chapter 32.
- **Recruiter chapters 34 to 43:** 48 placeholders replaced by 62 pictures. Text fix: in chapter 36 the lowest integrity level reads **Clean**. Sample results on demo data: the test scores in chapter 36, the check results in chapters 37 and 38, the reference summary in chapter 39, and the two finished CV packs and the client link in chapter 41.
- **Recruiter chapters 44 to 53:** 51 placeholders replaced by 53 pictures. One is left: the Benchmarking **Compare** tab in chapter 53, because the page does not open once a benchmark is saved. Text fixes: in chapter 48, **Consensus Reached** and **Split Decision** show under **View Responses**; in chapter 51 the effect line sits at the bottom left of the **Edit the band** slip. Sample AI results on demo data: the questions in chapter 44, the video analysis, sentiment chart and fairness audit in chapter 47, and the prediction in chapter 53.
- **Recruiter chapters 54 to 63:** 51 placeholders replaced by 61 pictures. Text fixes: in chapter 58 the button is **New Label**; in chapter 63 the button reads **Make another link** once you have links. Made-up results on demo data, because email and WhatsApp are not connected in the local copy: the messages in chapter 58, the A/B test in chapter 59, the execution log in chapter 60, and the WhatsApp number, chats, sends and link counts in chapters 61 to 63.
- **Recruiter chapters 64 to 73:** 53 placeholders replaced by 55 pictures. Six placeholders stay, because the app cannot show those screens yet: the chatbot embed channels in chapter 65, three Rapid Workflow steps in chapter 68, Analytics AI Insights in chapter 69 and Predictive Analytics in chapter 71. Made-up results on demo data: the WhatsApp rule counts in chapter 64, the chatbot chats and ratings in chapters 65 and 66, the automation runs in chapter 67, the stage history and figures in chapters 69 and 70, the candidate feedback and coaching report in chapter 71, and all AI answers and batch runs in chapters 72 and 73.
- **Recruiter chapters 74 to 83:** 61 placeholders replaced by 68 pictures. Made-up results on demo data: the POPIA records in chapters 74 to 76, the Employment Equity figures in chapters 77 and 78, the B-BBEE scores and diversity result in chapter 79, the drawn gallery pictures in chapters 80 and 81, and the campaign, advocacy, Autopilot and Brand Health figures in chapters 82 and 83. In chapter 81 the job towns were typed in by hand, because the app shows raw code there at the moment. Text fixed: two button names in chapter 75, and the job and boards you pick for a Job Board campaign in chapter 82.
- **Recruiter chapters 84 to 90:** 39 placeholders replaced by 41 pictures. The phone app pictures come from the app's own phone screens, run in the demo copy at phone size. Made-up results on demo data: wiki pages and the AI answer (84), invoices, card, credits and expenses (85), API key, webhook and domain records (86), app messages (87), all figures and AI results (88 to 90). Text fixed: chapter 89 now names the **Over SLA** and **Waiting on me** numbers on the Pipeline, which are what filter the board.
- **Individual chapters 3 to 11:** 44 placeholders replaced by 47 pictures, all with made-up demo people. Chapter 5 now says **Download** and **Print** (the app has no Export menu). Chapter 7 now describes the credential gap screen as it is today: Role Coverage, You and This Role, and How to Close the Gap.
- **Individual chapters 12 to 18:** 43 placeholders replaced by 46 pictures, all with made-up demo people. The AI and salary results in them are made up. One placeholder stays: the AI Interview Prep Kit in chapter 14, because the page shows an error in the app.
- **Individual chapters 19 to 24:** 38 placeholders replaced with 42 real pictures. The individual manual is finished, with 1 placeholder kept in chapter 14. Small wording fixes: click Explore to see Skills to Acquire, the hint is printed under the question (there is no Hint button), Share Experience, Send message.
- **Corporate chapters 1 to 8:** 54 placeholders replaced with 60 real pictures, from a demo company called Demo Mining Group. Small wording fixes: the upgrade pop-up says Upgrade to continue, the Pipeline questions open from Ask, Find a time reads only your own calendar for now, and the buttons are Generate Questions and Save as Set.
- **Corporate chapters 9 to 13:** 43 of 45 placeholders replaced with 51 real screenshots. Two stay (chapter 13, Performance records and Contract Workers register), because those pages show no saved records in the current app.
- **Corporate chapters 14 to 19:** 33 placeholders replaced with 42 real pictures. Two stay: Predictive Analytics (the page stays empty in the current app) and Linda on WhatsApp (needs a phone with a live WhatsApp number). This finishes the first pass of the whole manual.

## 2026-12-21 (third sync, full chapter review) — branch `claude/build-sebenza-hub-website-559Nz`, app commit `442af88ec`

- **Branch read:** `origin/claude/build-sebenza-hub-website-559Nz` at `442af88ec` (merge of PR #8594, 2026-12-21 04:52). Previous sync: `9df6bcf0f`. This was a **full chapter review**: every chapter note in all three manuals was checked screen by screen against the code, not only the changes since the last sync.
- **Recruiter manual rebuilt to the 90-chapter plan (Wes's choice):** one note per plan chapter, in 13 parts. 34 old notes were renamed to their plan number and title (history kept), 2 were folded in and removed (03 Agency onboarding, 03.5 Quick start), 43 chapters were split out of the broad old notes, and 13 chapters were written new from the code (8, 9, 13, 25, 41, 49, 57, 64, 72, 83, 84, 86, 87). Every chapter has `title: "Chapter N — …"`, `part:` and `updated: 2026-12-21`. [[01 How-To Documents/recruiter/index]] is rebuilt by part.
- **Individual manual:** all 25 chapters reviewed and changed (1 to 24 plus 3.5), plus [[01 How-To Documents/individual/index]].
- **Corporate manual:** all 21 chapters reviewed and changed (1 to 19 plus 3.5 and 4.5), plus [[01 How-To Documents/corporate/index]].
- **Also changed:** [[01 How-To Documents/index]] (chapter counts, plan names), [[index]], [[02-concepts/public-help-pages]], [[03-workflows/recruiter-journey]], [[08-questions/subscription-plans]], [[08-questions/trust-tier-calculation]], [[17. Features/In-App Activation Checklist]] (links to the renamed recruiter chapters).
- **Screenshot placeholders now in the manuals:** recruiter 466, individual 119, corporate 136 (721 in all), each with Screen, Show, Highlight and Data lines. Individual chapters 6 to 9 also carry 10 "Retake" callouts for old screenshots that show real names or companies.
- **Old recruiter notes → plan chapters (36 old notes):** the first chapter named is the main home (the renamed file, history kept, or for 03 and 03.5 the chapter that absorbed it); the others took sections.
  - `01-what-sebenza-hub-is-for-recruiters` → [[01 How-To Documents/recruiter/01-what-sebenza-hub-does-for-recruiters|Ch 1]]
  - `02-creating-your-account` → [[01 How-To Documents/recruiter/02-create-your-account-and-name-your-agency|Ch 2]]
  - `03-agency-onboarding` → [[01 How-To Documents/recruiter/02-create-your-account-and-name-your-agency|Ch 2]] (sections also went to Ch 3) (note removed; text folded in)
  - `03.5-quick-start` → [[01 How-To Documents/recruiter/03-find-your-way-around|Ch 3]] (note removed; text folded in)
  - `04-the-recruiter-dashboard` → [[01 How-To Documents/recruiter/03-find-your-way-around|Ch 3]] (sections also went to Ch 4, Ch 8)
  - `04.5-how-we-charge` → [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Ch 4]] (sections also went to Ch 85)
  - `05-agency-profile` → [[01 How-To Documents/recruiter/05-build-your-agency-profile|Ch 5]] (sections also went to Ch 6)
  - `06-ai-profile-assets` → [[01 How-To Documents/recruiter/06-complete-your-own-profile-and-get-verified|Ch 6]] (sections also went to Ch 80)
  - `07-team-setup` → [[01 How-To Documents/recruiter/07-invite-your-team|Ch 7]] (sections also went to Ch 21)
  - `08-adding-clients` → [[01 How-To Documents/recruiter/10-add-and-import-clients|Ch 10]] (sections also went to Ch 11, Ch 12)
  - `09-engagement-terms` → [[01 How-To Documents/recruiter/12-record-agreements-fees-and-documents|Ch 12]] (sections also went to Ch 55)
  - `10-managing-client-relationships` → [[01 How-To Documents/recruiter/14-win-new-clients-with-the-board|Ch 14]] (sections also went to Ch 11, Ch 13, Ch 15)
  - `11-posting-a-job` → [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Ch 18]] (sections also went to Ch 17, Ch 19, Ch 22)
  - `12-talent-pools-crm` → [[01 How-To Documents/recruiter/27-build-a-talent-pool|Ch 27]] (sections also went to Ch 23, Ch 24, Ch 28, Ch 34)
  - `13-linkedin-leads-rediscovery` → [[01 How-To Documents/recruiter/26-rediscover-past-candidates|Ch 26]] (sections also went to Ch 28, Ch 29)
  - `14-sourcing-channels` → [[01 How-To Documents/recruiter/29-find-new-talent|Ch 29]] (sections also went to Ch 30)
  - `15-screening-config` → [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Ch 20]] (sections also went to Ch 35)
  - `16-the-pipeline` → [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Ch 33]] (sections also went to Ch 34)
  - `17-screening-tools` → [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Ch 31]] (sections also went to Ch 32, Ch 35, Ch 36, Ch 37, Ch 38, Ch 40, Ch 66)
  - `18-interview-scheduling` → [[01 How-To Documents/recruiter/43-schedule-interviews|Ch 43]] (sections also went to Ch 16, Ch 44, Ch 45, Ch 48)
  - `19-video-interviews` → [[01 How-To Documents/recruiter/46-run-video-interviews|Ch 46]] (sections also went to Ch 47)
  - `20-making-an-offer` → [[01 How-To Documents/recruiter/50-create-and-send-an-offer|Ch 50]] (sections also went to Ch 51, Ch 52, Ch 53)
  - `21-recording-a-placement` → [[01 How-To Documents/recruiter/54-record-a-placement-and-track-your-fee|Ch 54]] (sections also went to Ch 37, Ch 42, Ch 55, Ch 56)
  - `22-unified-inbox` → [[01 How-To Documents/recruiter/58-use-your-inbox|Ch 58]]
  - `23-templates-sequences-chatbot` → [[01 How-To Documents/recruiter/59-create-email-templates|Ch 59]] (sections also went to Ch 60, Ch 65, Ch 66, Ch 67)
  - `24-whatsapp-at-scale` → [[01 How-To Documents/recruiter/61-set-up-whatsapp|Ch 61]] (sections also went to Ch 62, Ch 63)
  - `25-reading-your-analytics` → [[01 How-To Documents/recruiter/69-read-your-analytics|Ch 69]] (sections also went to Ch 70, Ch 71, Ch 73)
  - `26-diversity-panel-ai` → [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Ch 73]] (sections also went to Ch 72, Ch 79)
  - `27-popia-in-practice` → [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Ch 74]] (sections also went to Ch 75, Ch 76)
  - `28-bbbee-ee-audit-trail` → [[01 How-To Documents/recruiter/77-set-up-employment-equity|Ch 77]] (sections also went to Ch 21, Ch 76, Ch 78, Ch 79)
  - `29-career-site-brand` → [[01 How-To Documents/recruiter/80-build-your-employer-brand-page|Ch 80]] (sections also went to Ch 22, Ch 73, Ch 81)
  - `30-marketing-referrals-nps` → [[01 How-To Documents/recruiter/82-run-marketing-campaigns|Ch 82]] (sections also went to Ch 30, Ch 39, Ch 71)
  - `31-fill-rate-dropping` → [[01 How-To Documents/recruiter/88-fix-a-falling-fill-rate|Ch 88]]
  - `32-candidates-ghosting` → [[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Ch 89]]
  - `33-client-unhappy-calibre` → [[01 How-To Documents/recruiter/90-win-back-an-unhappy-client|Ch 90]]
  - `34-advanced-and-platinum` → [[01 How-To Documents/recruiter/68-fill-a-job-fast-with-rapid-workflow|Ch 68]] (sections also went to Ch 6, Ch 16, Ch 67, Ch 71)
- **Public manual URLs that changed (36), old → new, for redirects in the app later.** Base: `https://publish.obsidian.md/sebenzahub-manual/01+How-To+Documents/recruiter/`
  - `01-what-sebenza-hub-is-for-recruiters` → `01-what-sebenza-hub-does-for-recruiters`
  - `02-creating-your-account` → `02-create-your-account-and-name-your-agency`
  - `03-agency-onboarding` → `02-create-your-account-and-name-your-agency`
  - `03.5-quick-start` → `03-find-your-way-around`
  - `04-the-recruiter-dashboard` → `03-find-your-way-around`
  - `04.5-how-we-charge` → `04-understand-plans-seats-and-credits`
  - `05-agency-profile` → `05-build-your-agency-profile`
  - `06-ai-profile-assets` → `06-complete-your-own-profile-and-get-verified`
  - `07-team-setup` → `07-invite-your-team`
  - `08-adding-clients` → `10-add-and-import-clients`
  - `09-engagement-terms` → `12-record-agreements-fees-and-documents`
  - `10-managing-client-relationships` → `14-win-new-clients-with-the-board`
  - `11-posting-a-job` → `18-create-and-publish-a-job`
  - `12-talent-pools-crm` → `27-build-a-talent-pool`
  - `13-linkedin-leads-rediscovery` → `26-rediscover-past-candidates`
  - `14-sourcing-channels` → `29-find-new-talent`
  - `15-screening-config` → `20-set-up-screening-for-a-job`
  - `16-the-pipeline` → `33-move-candidates-through-the-pipeline`
  - `17-screening-tools` → `31-work-your-applications-inbox`
  - `18-interview-scheduling` → `43-schedule-interviews`
  - `19-video-interviews` → `46-run-video-interviews`
  - `20-making-an-offer` → `50-create-and-send-an-offer`
  - `21-recording-a-placement` → `54-record-a-placement-and-track-your-fee`
  - `22-unified-inbox` → `58-use-your-inbox`
  - `23-templates-sequences-chatbot` → `59-create-email-templates`
  - `24-whatsapp-at-scale` → `61-set-up-whatsapp`
  - `25-reading-your-analytics` → `69-read-your-analytics`
  - `26-diversity-panel-ai` → `73-use-the-advanced-ai-tools`
  - `27-popia-in-practice` → `74-manage-consent-data-requests-and-retention`
  - `28-bbbee-ee-audit-trail` → `77-set-up-employment-equity`
  - `29-career-site-brand` → `80-build-your-employer-brand-page`
  - `30-marketing-referrals-nps` → `82-run-marketing-campaigns`
  - `31-fill-rate-dropping` → `88-fix-a-falling-fill-rate`
  - `32-candidates-ghosting` → `89-stop-candidates-from-going-quiet`
  - `33-client-unhappy-calibre` → `90-win-back-an-unhappy-client`
  - `34-advanced-and-platinum` → `68-fill-a-job-fast-with-rapid-workflow`
- **Biggest screen changes:** new accounts start on Free (no 30-day Premium trial); plans are Free, Starter, Growth, Pro, Enterprise; individual sign-up has POPIA consent and a 3-card role pick; account deletion is 90 days, not 30; Find Talent searches only people you hold; scheduling makes you the only interviewer and Sebenza Hub sends nothing; only 6 of 18 automation actions run; many WhatsApp, onboarding, marketing and background-check buttons save a record but send nothing.
- **Open questions** (kept out of the notes; full list in [[08-questions/how-to-full-review-2026-12-21]]): seat limits differ between the plan cards and what the app enforces; several saved settings are never read (AI Autopilot, Security tab, Candidate XP except SLA timers, Branding except primary colour, Interview tab, ATS/HRIS/Video choices); WhatsApp agency templates are never read, so New broadcast cannot finish; Manager Portal outside clients probably cannot submit reviews; several money fields are typed in cents; some tools need raw IDs typed in; legal stance on the 72-hour breach rule.
- **App links to fix:** the app's "How-To Guide" links (`DashboardLayout.tsx`, `Header.tsx`, `InteractiveDemo.tsx`) still point to the old recruiter chapter 1 URL `01-what-sebenza-hub-is-for-recruiters`.
- **Checks:** cross-site lint clean on both layers; no broken note links in the manuals (only screenshots not yet taken); Next chapter chain 1 to 90 in order; no real client data in note text.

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
