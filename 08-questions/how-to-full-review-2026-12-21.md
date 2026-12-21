---
title: "Open questions from the full How-To review (2026-12-21)"
type: question
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, individual, business, plans, popia, maintenance]
sources: [app commit 442af88ec]
status: active
confidence: medium
---

# Open questions from the full How-To review (2026-12-21)

On 2026-12-21 every chapter in the three manuals was checked against the app at commit `442af88ec` (branch `claude/build-sebenza-hub-website-559Nz`). The manuals describe what the code does today. Anything the code did not settle was kept out of the chapters and listed here. See [[Sync log]] for what changed.

Status: open. Items already filed as GitHub issues show the number.

## Plans and limits

- **Seat limits disagree.** The app enforces Free 3, Starter 5, Growth and up unlimited (`server/seed-feature-entitlements.ts:419`). The plan cards say Free one seat, Starter 3, Growth 10 (`client/src/data/plans.ts`). The business FreeTierBanner says 2. Filed as #8617.
- **Feature plan gates disagree** between `plans.ts` and the entitlement seed: career site, background checks, references, video analysis, workflow automation, Auto-Pilot, Rapid Workflow, AI Autopilot. Some pages (background checks, blind hiring, SSO, white label) check no plan at all.
- **Most business pages check no plan at all.** HRIS, Workforce Planning, Performance, Succession, Predictive and Recruitment Analytics, Email Templates, Comparison, Bulk import and export, Unified Inbox match a plan in the seed and on the cards, but a lower plan can still open them. Vendor Management, Contract Workers, Internal Job Board, Custom Reports and Automation Rules are sold as "Basic" on Starter while the seed says Growth. Is the Hiring Manager team role the "Hiring manager portal" sold from Starter?
- **Entitlements never checked:** `soft-skills-detection`, `job-search-advanced`.
- **Old plan names still in the app:** Pricing table header Free / Standard / Premium; "Upgrade to Premium" on the team seat cap dialog (#8231); `IndividualBilling.tsx:345` tests `tier === "premium"`.
- **Free plan limits:** FreeTierBanner says 10 applications and 20 credits; `plans.ts` says unlimited.
- **Custom reports** are promised on Starter and Growth (`plans.ts`) but there is no report builder; business Custom Reports "Generate" is disabled.
- Is the admin-granted 14-day Growth trial per firm or per user?

## Saved but never used

The screen saves these, but nothing in the server reads them, so they change nothing:

- Recruiter Settings: AI Autopilot; Security tab (retention flag, consent text, POPIA switch); Candidate XP (everything except Stage SLA Timers); Branding (everything except the primary colour); Interview tab; ATS, HRIS and Video provider choices; White Label brand fields for recruiters.
- Job seeker settings: autopilotConfig, marketRadarConfig, interviewAiConfig, applicationRules, careerDna, opportunityWeights. Only Smart Auto-Apply on Auto Match is wired; the Settings Smart Auto-Apply switch probably does nothing.
- Automation: schedules never run; builder Conditions are ignored; only 6 of 18 actions run and the other 12 are logged as "success".
- Chatbot: the live site widget ignores personality, language, widget title, show on mobile, require email, auto-open delay, triggers, flows and handoff rules.

## Buttons that do nothing or are "not connected"

- Job seeker Settings: Export My Data, Export Profile, Import from LinkedIn (#8619).
- WhatsApp hub: agency Meta templates are never read (R25), so New broadcast cannot finish on the new page; Submit to Meta, Who answers change (R28), Print a poster (R52), Assign, Block, WhatsApp A/B start are not connected.
- Live chatbot takeover replies are never sent ("Reply sent (simulation)").
- Talent pools: Start sequence, Invite to a job, Ask availability send nothing; Client digest not built. Referrals: only Decline works.
- Submissions: send, chase and consent only record the step. "Put a candidate forward" is not connected.
- Scheduling: Chase feedback, Chase every scorecard owed, Add an interviewer, Hold them. Find a time reads only your own calendar.
- Interview kits: Run and Debrief evaluations are lost on reload; a kit is not linked to a booked interview (S9).
- Rapid Workflow: Submit and Schedule call endpoints that answer 501; Auto-Shortlist is behind `FEATURE_RAPID_WORKFLOW_BETA` (off); Quick Screen decisions are not saved.
- Onboarding: check-ins can never be completed from the app; surveys, pulse, buddies messages, reminders and many card buttons do nothing.
- Marketing: social posts are never published; campaign figures stay at zero; Nurture sends nothing; event counts never change; Add Advocate sends no email.
- Background checks: the platform sends the candidate no consent request; Settings switches do nothing; Documents has no upload or download; no pre-adverse notice step.
- Tests: grading is manual only; Culture fit has no questionnaire builder; invites by email only; four question types greyed out.
- Billing: Tax Hub Export Report and the Download PDF button inside Invoice Details do nothing.
- EE: Export EEA2 PDF and Export CSV only show a toast; Submit to DoEL sends nothing; training Complete saves a fixed 85%.
- Manager Portal: no role picker on "Ask a client to review"; a first-time client reviewer cannot be chosen; outside clients probably cannot submit a review at all (`server/hiring-manager-routes.ts:50`).
- Saved-search Instant alerts are never sent (daily and weekly only). Manual Search "Apply Now" is dead.

## Wording and screen problems

- Verdict check sheets show an API path, a flag and a migration number (#8615). Background check copy shows "once S5 lands" and "(S29)".
- Score bands disagree: Match tab "Excellent" from 90%, Pipeline filter "Excellent (80%+)".
- Recommendation wording differs across Scorecards, Video Interviews, Interview Kits and Scheduling.
- Money typed in cents: KPI revenue targets, job board budget, expenses.
- Tools that need a raw ID typed in: AI Workbench Match, Cluster and Tests; Scorecards Evaluate and Benchmark; Approvals delegation.
- Two different team role lists (Team page vs Settings).
- `StartFromSheet.tsx:396` still says "Create Job from JD". Batch Jobs empty state names a "Batch Match" button that does not exist. Background check Packages empty state promises presets that do not exist.
- Business Home shows the recruiter onboarding checklist (`role="recruiter"`); Predictive Quick Access tiles are not clickable and point to recruiter routes.
- Benchmarking Insights is labelled AI but is fixed text with hard-coded numbers.
- The salary Predictor asks for current salary, which the Negotiations tab's own rule says never to ask (EE Act s6(4)).

## Privacy and security

- Any firm member can change the Slack webhook and integration choices (#8616).
- CV wizard placeholders show a real person's name, email and phone (#8618).
- DSAR access requests have no data export.
- AI Intelligence summaries, Location Intel reports and email snippets are kept only in the browser.
- Wikis (Knowledge Base) are private to the person who made them, though the plan calls it a team knowledge base.
- Confirm the legal stance on breaches: the app says "as soon as reasonably possible" (POPIA s22); the old manual said 72 hours.

## Manual links

- The app's How-To Guide links still point to the old recruiter chapter 1 page (#8614).
- Plan chapters do not cover: Settings Automations and Performance tabs; Marketing A/B Tests, Analytics, Competitor Intel, Talent Heatmap; Onboarding Resources, RACI, Culture, Automation; Chatbot Intelligence, A/B Testing, Lead Scoring.

## Screenshots to retake (real data)

- `ch02-magic-link-email.png` (owner's name and a live-looking sign-in link), `ch03-role-selection.png` (a person's name).
- `i-ch06-*` (real CV details), `i-ch09-*` and the Saved Searches shot in chapter 10 (real company names).
- Each has a "Retake" or "Screenshot needed" callout in its chapter.

## References

- [[Sync log]]
- [[01 How-To Documents/recruiter/index]]
- [[01 How-To Documents/individual/index]]
- [[01 How-To Documents/corporate/index]]
- [[08-questions/subscription-plans]]
