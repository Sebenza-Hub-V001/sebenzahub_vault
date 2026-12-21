---
title: "Chapter 20 — Autopilot and auto-apply"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, individual, autopilot, auto-apply, automation, settings]
status: active
user-types: [individual]
---

# Chapter 20 — Autopilot and auto-apply safeguards

Autopilot is the set of automation switches that let Sebenza Hub act on your behalf — tailoring your CV, writing cover letters, sending follow-ups and researching companies. Smart Auto-Apply goes one step further and sends applications for you. Together they are the most powerful features in this guide and the easiest ones to misuse. Set them up carefully and they save hours a week. Set them up badly and they scale a bad pipeline as fast as a good one.

This chapter walks you through where Autopilot lives, exactly which switches you'll find, and the principles for setting them up safely.

## Where Autopilot lives

Open **Settings** from the **Account** group in the sidebar and switch to the **Autopilot** tab: [https://www.sebenzahub.co.za/dashboard/individual/settings?tab=automation](https://www.sebenzahub.co.za/dashboard/individual/settings?tab=automation). The tab holds five cards, top to bottom:

1. **AI Career Autopilot** (marked **Beta**) — the application-flow automations covered in this chapter.
2. **Smart Rules Engine** — your own IF/THEN rules for applications (covered below).
3. **Job Market Radar** — passive watches on companies, roles and industries (see Chapter 22).
4. **Interview AI War Room** — auto-research, auto-prep questions, an auto thank-you note and a debrief reminder for interviews (see Chapter 14).
5. **Quick Automation** — Smart Auto-Apply, saved search alerts and auto-withdrawing stale applications.

![[i-ch20-autopilot-settings.png]]

> [!screenshot] Screenshot needed: Autopilot tab overview (i-ch20-autopilot-settings.png)
> **Screen:** /dashboard/individual/settings?tab=automation
> **Show:** The Settings tab bar with **Autopilot** selected, and the **AI Career Autopilot** card (Beta badge) with the master switch on, so the switch list below it is visible
> **Highlight:** The Autopilot tab and the master switch reading "Autopilot is ON"
> **Data:** demo data only

This chapter focuses on the first card, the Smart Rules Engine and auto-apply. Chapters 14 and 22 cover the others.

## What Autopilot can do

The AI Career Autopilot card starts with one master switch. It reads **Autopilot is OFF** until you turn it on. Only then do the individual switches appear. Each one is independent — you don't have to turn everything on; you can pick the one or two automations that fit your situation and leave the rest off.

| Switch | What it does |
|--------|--------------|
| **Auto-Tailor CV** | AI rewrites your CV summary and skills to match each job posting. Off by default. |
| **Auto-Write Cover Letters** | Generates a personalised cover letter for each application. When it's on, you pick a **Tone**: Professional, Conversational, Creative or Technical. |
| **Auto Follow-Up** | Sends polite follow-ups when you haven't heard back. When it's on, you set **Follow up after (days)** (3, 5, 7, 10 or 14; default 7) and **Max attempts** (1, 2 or 3; default 2). |
| **Auto Thank-You Notes** | Sends a thank-you email after each interview automatically. (The Interview AI War Room card has its own Auto Thank-You Note with a tone choice — see Chapter 14.) |
| **Auto Company Research** | AI researches every company before you apply or interview. On by default. |

Below the switches is a **Weekly Application Target** slider — the volume Autopilot aims for in a typical week. It runs from 1 to 50 and starts at 10. Lower it to 5–7 if you're employed; raise it to 15–20 if you're between jobs and your matching is well-tuned.

Nothing is stored until you click **Save Autopilot** at the bottom of the card.

![[i-ch20-threshold-sliders.png]]

> [!screenshot] Screenshot needed: Autopilot switches and weekly target (i-ch20-threshold-sliders.png)
> **Screen:** /dashboard/individual/settings?tab=automation → AI Career Autopilot card
> **Show:** Master switch on; Auto-Write Cover Letters on with the Tone chips (Professional, Conversational, Creative, Technical); Auto Follow-Up on with "Follow up after (days)" and "Max attempts" dropdowns; the Weekly Application Target slider showing "10/wk"; the Save Autopilot button
> **Highlight:** The Tone chips, the two follow-up dropdowns and the Weekly Application Target slider
> **Data:** demo data only

## Smart Rules Engine

The second card lets you build your own IF/THEN rules. Click **Add Rule**, give it a name, then pick:

- **IF** — No response for X days, Match score above X%, Match score below X%, Salary below X, Salary above X, Interview is scheduled, Application was viewed, or New job matches profile. The number-based triggers show a **Value** box.
- **THEN** — Send a follow-up message, Automatically apply, Auto-decline, Send me a notification, Research the company, Generate interview prep, Add to favorites, or Withdraw application.

Each rule has its own on/off switch and a delete button. Click **Save Rules** when you're done.

> [!screenshot] Screenshot needed: Smart Rules Engine
> **Screen:** /dashboard/individual/settings?tab=automation → Smart Rules Engine card
> **Show:** One saved rule (for example IF "No response for X days" = 10, THEN "Send me a notification"), its on/off switch, the Add Rule button and Save Rules
> **Highlight:** The IF and THEN dropdowns
> **Data:** demo data only

## Smart Auto-Apply

Autopilot helps you apply. **Smart Auto-Apply** actually sends applications for you when your matches are strong enough. You set it up on the **Auto Match** page ([https://www.sebenzahub.co.za/dashboard/individual/auto-match](https://www.sebenzahub.co.za/dashboard/individual/auto-match)), in the **Smart Auto-Apply** card. Turn on its switch and you get:

- **Minimum Match Score** — a slider from 50% to 100% (default 85%). It only auto-applies when the match score is at or above this number.
- **Max Applications per Run** — 1, 3, 5, 10 or 20 (default 5). This caps how many applications go out each time matching runs.
- **Only remote jobs** — restricts auto-apply to remote positions.
- **Minimum Salary (ZAR)** — skips jobs that advertise a salary below this amount. Leave it empty to ignore salary.
- **Exclude Companies** — type a company name and click **Add** to keep auto-apply away from it.

Auto-apply runs when your Auto Match runs, and it never applies twice to the same job. The **Quick Automation** card in Settings also has a **Smart Auto-Apply** switch with a **Match Threshold** slider.

> [!screenshot] Screenshot needed: Smart Auto-Apply card
> **Screen:** /dashboard/individual/auto-match → Smart Auto-Apply card
> **Show:** The card with its switch on: Minimum Match Score slider (85%, "Strong"), Max Applications per Run dropdown, Only remote jobs switch, Minimum Salary (ZAR) box and Exclude Companies with one demo company added
> **Highlight:** The Minimum Match Score slider and Max Applications per Run
> **Data:** demo data only

## Why you should be careful

The risks specifically:

| Risk | What it looks like |
|------|---------------------|
| Wrong-fit applications | The platform auto-applies to roles that don't actually match your real preferences |
| Off-brand cover letters | The cover letter says something about you you wouldn't have said |
| Burst patterns | Twenty applications in five minutes — recruiters notice this |
| Ghost-job applications | Auto-apply on flagged ghost listings because filters didn't catch them |
| Off-target CV edits | The tailored CV summary leans away from what you actually want to be known for |
| Loss of mental tracking | You stop knowing where you've applied, which makes follow-up impossible |

The reason is structural: the value of an application is not its existence — it's your *attention* to it. A hand-written cover letter referencing a specific JD detail is signal. A generic AI-generated cover letter on a wrong-fit job is noise. Autopilot can scale either, depending on how it's tuned.

## The principles to apply

Whichever automations you turn on, these principles hold up:

1. **Tune Career DNA and the Opportunity Match Algorithm first.** [[01 How-To Documents/individual/21-career-dna|Chapter 21]] sets up the matching logic Autopilot and auto-apply rely on. If matching is bad, Autopilot will scale the bad matches — fix the inputs before you turn on the outputs.
2. **Start with one switch, not all five.** Turn on **Auto Company Research** and **Auto-Write Cover Letters** first — they make manual applications faster without doing anything irreversible. Once you trust the cover letters, then think about turning on follow-ups.
3. **Don't build an Auto-decline or Withdraw rule unless you're sure.** In the Smart Rules Engine, these are the actions that *remove* applications without asking. Leave them out until you've spent weeks watching how match scores line up with your actual interest.
4. **Keep the auto-apply bar high.** Leave Smart Auto-Apply off until manual applications are working. When you do turn it on, keep the Minimum Match Score high and Max Applications per Run low.
5. **Cap the weekly volume.** Even on a serious search, more than 15–20 applications a week through Autopilot starts producing noise. Use the slider.
6. **Review the queue daily.** Whatever Autopilot has done, look at it. Application Tracker (Chapter 13) shows everything in one place. If you wouldn't have sent something it sent, tighten the rule.
7. **Don't run Auto-Write Cover Letters on senior or specialised roles.** These need a human voice. For those, write the cover letter yourself even if the rest of the flow is automated.
8. **Treat Auto Follow-Up cautiously.** Set Follow up after to at least 7 days and Max attempts to 1 or 2. Generic "checking in" messages from your account, in volume, can damage your reputation with recruiters. One follow-up per application, well-spaced, is the maximum acceptable cadence.
9. **Switch Autopilot off when you're not paying attention.** Going on leave? Turn the master switch off and click **Save Autopilot** (and turn off Smart Auto-Apply too). Better than waking up to 40 auto-applications you don't remember.

## When Autopilot makes sense

There are situations where Autopilot fits the search:

- **You're applying to high-volume, standardised roles** where customisation barely matters (entry-level, retail, contact centre)
- **You're searching while employed** and don't have time for daily manual application sessions
- **You've already validated your targeting and CV** in Part 5 and are confident the inputs are good
- **You're in a thin market** where seeing every new listing fast is more valuable than applying with care

## When Autopilot is the wrong tool

- **You're early in your search** and still figuring out what works
- **You're applying to senior, specialised, or rare roles** where each application is a real conversation
- **Your profile or CV needs more work** (Part 2 isn't done)
- **You haven't identified your direction yet** (Chapter 18)
- **You haven't validated any responses on manual applications** — Autopilot will scale a bad pipeline as fast as a good one

## A reasonable starter configuration

If you want a starting point and you're a few weeks into a search that's working manually:

| Setting | Suggested setting |
|--------|-------------------|
| Auto-Tailor CV | Off (keep control of your CV for now) |
| Auto-Write Cover Letters | On, tone: Conversational |
| Auto Follow-Up | On, follow up after: 10 days, max attempts: 2 |
| Auto Thank-You Notes | Off (write these yourself for the first few interviews) |
| Auto Company Research | On |
| Weekly Application Target | 10 |
| Smart Rules Engine | No Auto-decline or Withdraw rules |
| Smart Auto-Apply | Off |

Run this for two weeks. Check the queue daily. If the cover letters are good and the follow-ups are sensible, increase the weekly target. If the cover letters are off-brand, switch the tone or turn the switch off and write them yourself.

## Auditing what Autopilot has done

![[i-ch20-auto-applied-review-queue.png]]

> [!screenshot] Screenshot needed: Auto-Apply log (i-ch20-auto-applied-review-queue.png)
> **Screen:** /dashboard/individual/auto-match → Auto-Apply tab
> **Show:** The Auto-Apply Log card with a few entries, each showing job title, company, a status badge (Applied, Withdrawn or Not applied), the match score and the Withdraw button
> **Highlight:** The status badges and the Withdraw button
> **Data:** demo data only

Open **My Applications** (Chapter 13) at least once a day while Autopilot is running. If Smart Auto-Apply is on, also open the **Auto-Apply** tab on the Auto Match page. It lists every auto-application with its status, and you can **Withdraw** one you don't want. Look for:

- Applications you don't remember submitting — read the cover letter the platform sent
- Applications to companies that look low-quality — tighten your filters or add them to Exclude Companies
- Follow-up messages logged in your Messages — read the message it sent on your behalf
- Match scores below your usual floor — check your Minimum Match Score and your Smart Rules

If anything looks wrong, **switch the offending setting off immediately**, fix the underlying setting (Career DNA, target role, weekly target), and only turn it back on after a week of clean manual applications.

## Checklist

- [ ] You understand that Autopilot is high-risk if misused
- [ ] You've finished Career DNA and the Opportunity Match Algorithm (Chapter 21) before enabling anything
- [ ] You've enabled at most one or two automations to start
- [ ] You've capped Max attempts and Weekly Application Target at sensible numbers
- [ ] You've set up a daily review ritual for actions Autopilot took
- [ ] You know how to switch Autopilot and Smart Auto-Apply off before going on leave

## Features Autopilot leans on

Autopilot itself is a workflow setting on top of features you already met earlier in the manual:

| # | Feature | Covered in |
|---|---------|------------|
| 1 | Application Portal | [[01 How-To Documents/individual/12-applying|Chapter 12]] |
| 2 | Quick Apply | [[01 How-To Documents/individual/12-applying|Chapter 12]] |
| 3 | AI Cover Letter Generator | [[01 How-To Documents/individual/12-applying|Chapter 12]] |
| 4 | AI Company Research | [[01 How-To Documents/individual/11-company-research|Chapter 11]] |

If any of those feel shaky to you in manual use, do not let Autopilot scale them.

## Next chapter

[[01 How-To Documents/individual/21-career-dna|Chapter 21 — Career DNA and Opportunity Weights]]

## References

- [[01 How-To Documents/individual/21-career-dna|Chapter 21]] — Career DNA tunes the matching Autopilot relies on
- [[01 How-To Documents/individual/13-tracking-applications|Chapter 13]] — How to audit what Autopilot has done
- [[01 How-To Documents/individual/12-applying|Chapter 12]] — Application Portal, Quick Apply, AI Cover Letter Generator
