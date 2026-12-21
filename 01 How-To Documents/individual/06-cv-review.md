---
title: "Chapter 6 — Running CV Review"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, individual, cv, ai, cv-review, ats, bullet-transformer, recruiter-lens, action-plan]
status: active
user-types: [individual]
---

# Chapter 6 — Running CV Review

You have a CV in the system. Before you start applying to jobs, run it through CV Review. This is the first AI feature you should use, and it's also one of the highest-value: most CVs get rejected in seconds because of fixable problems, and CV Review surfaces those problems before a recruiter ever sees them.

Plan on about 30 minutes the first time — most of that spent acting on the feedback, which is the point.

![[i-ch06-cv-review-nav.png]]

> [!screenshot] Retake i-ch06-cv-review-nav.png
> **Screen:** /dashboard/individual/cv-review
> **Show:** The sidebar with the Home & Profile group open (Profile, CVs & Letters, CV Templates, CV Review, Cover Letter, Skills & Credentials) and CV Review selected, next to the "AI CV Review & Intelligence" header and the Review Configuration card
> **Highlight:** CV Review in the sidebar
> **Data:** demo data only

## What CV Review actually is

CV Review (the page is headed **AI CV Review & Intelligence**) is not a single AI run. It's a **dashboard of fourteen analyses** that each look at your CV through a different lens — recruiter, ATS scanner, hiring manager, bias detector, interview coach. One **Full Analysis** click runs most of them at once; you can also run any single tab on its own. The results sit in tabs on the same page.

The fourteen lenses are:

| # | Tab | What it does |
|---|-----|-------------|
| 1 | **Overview** | Section-by-section scoring (summary, experience, education, skills) with quick-win suggestions and a single overall score |
| 2 | **ATS Scanner** | Simulates an Applicant Tracking System parse — flags formatting that breaks parsers, missing sections, keyword density |
| 3 | **Keywords** | Compares your CV against role keywords for your target role; ranks each as Critical, Important, or Nice to Have |
| 4 | **Achievements** | Identifies vague responsibility-statements and rewrites them as quantified impact bullets, with example metrics |
| 5 | **Red Flags** | Surfaces what a sceptical recruiter notices: employment gaps, inconsistencies, length issues, common mistakes |
| 6 | **Readability** | Scores how easily a recruiter can absorb the CV in a 6–15 second scan |
| 7 | **Benchmark** | Compares your CV against industry averages and top performers for your target role and industry; gives a salary impact estimate |
| 8 | **Before/After** | Shows weak passages from your current CV next to AI-generated rewrites you can paste straight in |
| 9 | **Recruiter Lens** | The six-second pile decision — would a recruiter put this CV on the yes, maybe, or no pile, and why |
| 10 | **JD Match** | Paste a real job description; see exactly which JD keywords your CV does and doesn't hit |
| 11 | **Action Plan** | A phased plan of fixes, each phase with tasks and time estimates, plus a week-by-week schedule |
| 12 | **Narrative** | Scores the *story* the CV tells about your career path — does it look intentional or scattered? |
| 13 | **Bias Shield** | Detects content that might trigger unconscious bias (age, gender, language) and suggests neutral phrasings |
| 14 | **Interview Prep** | Predicts the tough questions a recruiter will ask based on what's on your CV; flags weak spots before the interview |

A **History** tab keeps **Saved Reports** (snapshots you save, with a score trend chart across them) and a **This Session** log, so you can see your score climb over time and confirm that yesterday's rewrites actually moved the needle.

> **How reviews are counted.** One **Full Analysis** click counts as one review, however many tabs it fills in. Running a single tab on its own also counts as one review. Opening a tab that already has results does not run it again.

## Step 1 — Open the dashboard and pick the CV

### AI CV Review — _Tier: see Pricing_

**What this feature is.** AI CV Review is the multi-lens scoring suite above. **Full Analysis** runs the core analyses in one go; JD Match and Action Plan run from their own tabs. Each run produces structured feedback you can act on directly inside the page.

**Why it matters.** Most candidates rewrite their CV before every senior application, and the metering matches that cadence. A focused rewrite cycle is usually a Full Analysis plus a few single-tab re-runs — paid tiers give you a monthly allowance that covers full rewrite passes, with the higher tiers sized for people who tailor a fresh CV per application. See Pricing for the current per-month limits.

**How to use it.**

1. Open **CV Review**: [https://www.sebenzahub.co.za/dashboard/individual/cv-review](https://www.sebenzahub.co.za/dashboard/individual/cv-review)
2. In the **Review Configuration** card, pick the CV you want reviewed from **Select CV** (your default CV is marked with a star). If you have more than one CV from Chapter 5, start with your default.

![[i-ch06-cv-review-select-dialog.png]]

> [!screenshot] Retake i-ch06-cv-review-select-dialog.png
> **Screen:** /dashboard/individual/cv-review → Review Configuration
> **Show:** The Review Configuration card with a demo CV picked in Select CV, Target Role and Target Industry filled in, and the Full Analysis button
> **Highlight:** Select CV and the Full Analysis button
> **Data:** demo data only

3. Fill in **Target Role** (e.g. *Senior Product Manager*) and **Target Industry** (e.g. *FinTech*). Keywords needs a target role and Benchmark needs both, so start with them filled in. If you're reviewing for one specific job, open **Paste a job description for targeted analysis (optional)** and paste it in.
4. Click **Full Analysis**. It runs the Overview and the other core analyses together (Keywords and Benchmark join in when role and industry are filled in). Each takes about 30 seconds to a minute; a counter shows how many analyses are complete. The overall score ring and the score bars appear above the tabs.
5. From there, click into any tab to read its results. **JD Match** and **Action Plan** are not part of Full Analysis — run them from their own tabs when you need them.

On the Free plan you get one review to try it out. Paid plans get a monthly allowance (see Pricing).

## Step 2 — Read the Overview properly

The instinct most people have when they see AI feedback is to skim, feel mildly attacked, and close the tab. Don't do that. Read the feedback the way you'd read notes from a friend in HR who already gets paid to do this: assume the criticism is right unless you have a specific reason to disagree.

![[i-ch06-cv-review-score-card.png]]

> [!screenshot] Retake i-ch06-cv-review-score-card.png
> **Screen:** /dashboard/individual/cv-review → Overview tab (after Full Analysis)
> **Show:** The overall score ring with "N of M analyses complete", the score bars (Content Quality, ATS Compatibility, Keyword Optimization, Achievement Impact, Safety Score, Readability, Industry Match, Career Narrative, Bias Protection, Interview Readiness), the tab row, and the Quick Wins card
> **Highlight:** The overall score ring and Quick Wins
> **Data:** demo data only

The Overview tab leads with **Quick Wins — Instant Improvements** — a small list of changes you can make in 30 seconds that move the score immediately. Do those first. Then work through the per-section scores. For each piece of feedback, ask:

1. **Is the criticism accurate?** Re-read the bullet point or section it's flagging. Does the problem actually exist?
2. **Is the suggested fix the right fix?** Sometimes the AI proposes a specific rewrite. Sometimes you'll have a better one. Use whichever is stronger.
3. **Can I act on it now?** Most fixes are 30 seconds of editing. Do them while the feedback is in front of you.

## Step 3 — Run the lenses that matter for your situation

You don't need to run all fourteen tabs every time. Pick the ones that match what you're trying to fix:

| Situation | Tabs to prioritise |
|-----------|-------------------|
| Your CV is being rejected silently and you suspect ATS issues | **ATS Scanner**, **Keywords**, **Readability** |
| You have the experience but the bullets read flat | **Achievements**, **Before/After**, **Narrative** |
| You're applying to a specific job and want to tailor | **JD Match**, **Keywords**, **Recruiter Lens** |
| You're at a senior level and worried about how the CV reads at a glance | **Recruiter Lens**, **Narrative**, **Benchmark** |
| You suspect you're being filtered out at first glance | **Recruiter Lens**, **Bias Shield**, **Red Flags** |
| You have interviews coming up | **Interview Prep**, **Red Flags**, **Achievements** |
| You don't know where to start | **Overview** → **Action Plan** (it tells you what to do for the next three weeks) |

The **Action Plan** tab is the one to bookmark. Click **Generate Action Plan** and it turns your overview results into a phased plan — each phase with tasks, priorities and time estimates — plus a week-by-week schedule. It's the closest thing to a coach the platform has for CV work.

## Step 4 — Make the changes

Open My CVs in another tab (or the CV Templates page if you want the live preview). Edit the CV directly. Common changes you'll make:

- **Tighten the summary.** The AI will almost always tell you your summary is generic. It probably is. Rewrite it to say *what role you want* and *one specific reason you're a good fit*.
- **Quantify bullet points.** Where you wrote "Managed customer support team," add the team size, the volume of tickets, or the metric you owned. If you don't remember the exact number, use a defensible estimate.
- **Add missing keywords.** If the Keywords tab says your CV is missing terms a recruiter would search for, work them in *naturally* — don't keyword-stuff. One mention each, in context.
- **Fix the ATS-breaking formatting.** Tables, text boxes, headers/footers, columns, and fancy fonts can confuse ATS parsers. The ATS Scanner tab will tell you exactly which to remove. Switching to a simpler Standard design on the CV Templates page (Chapter 5) often fixes a cluster of issues at once.
- **Neutralise bias triggers.** If Bias Shield flags age-disclosing language ("over 20 years' experience"), school-elite signals, or gendered phrasings, swap to the suggested neutral version.

The bullet-quantification step is the one most people fumble. There's a separate tool for that.

### Bullet Transformer — _Tier: see Pricing_

**What this feature is.** Bullet Transformer (the **Resume Bullet Transformer**) rewrites vague experience bullets — "Managed social media" — into impact bullets — "Grew LinkedIn followers 340% in 6 months, driving 42 qualified inbound leads" — using your actual details. You feed it your weak bullets plus an optional target role and industry, and it returns tighter, results-led versions.

**Why it matters.** The difference between a CV that gets interviews and one that doesn't is the bullets — specifically whether they show impact in numbers. Most candidates know their bullets are weak but freeze when asked to rewrite them. This tool unsticks that, transforming average CVs into ones that actually generate interviews.

**How to use it.**

1. The fastest path is the **Before/After** tab in CV Review — it pre-loads the bullets it identified as weak and proposes rewrites side-by-side. Pick the rewrites you like, copy them out.
2. For one-off bullets, open **Coaching**: [https://www.sebenzahub.co.za/dashboard/individual/coaching](https://www.sebenzahub.co.za/dashboard/individual/coaching) — and pick **Bullet Transformer** from the **Documents & Profile** group of tools. Paste your bullets into **Resume Bullets** (one per line), and add a **Target Role** and **Industry** if you have them (both optional). Put the real details in the bullets themselves (the actual numbers, the team size, the specific outcome). The more truth you give it, the better the rewrite.
3. Read the before/after pairs and the overall improvement. Use a rewrite as-is or as a starting point and edit. Paste the final version into your CV in My CVs.
4. Repeat for every weak bullet in the same review pass — don't switch contexts back and forth.

![[i-ch06-bullet-writer-before-after.png]]

> [!screenshot] Retake i-ch06-bullet-writer-before-after.png
> **Screen:** /dashboard/individual/cv-review → Before/After tab
> **Show:** One Before/After card with a weak demo passage on the left and the AI rewrite on the right, with the copy button
> **Highlight:** The After panel
> **Data:** demo data only

> [!screenshot] Screenshot needed: Bullet Transformer in Coaching
> **Screen:** /dashboard/individual/coaching → Documents & Profile → Bullet Transformer
> **Show:** The Resume Bullet Transformer with two demo bullets in Resume Bullets, a Target Role filled in, and the results showing Overall Improvement and before/after pairs
> **Highlight:** The Resume Bullets box
> **Data:** demo data only

## Step 5 — Re-run the review

After you've made changes, run **Full Analysis** again on the same CV (or re-run just the tabs you worked on). Two reasons:

1. To confirm the issues you fixed are actually gone
2. To catch any new issues introduced by your edits (it happens — a rewritten summary can introduce new problems)

Click **Save snapshot** after each round. The **History** tab's Saved Reports chart then shows your score trend across snapshots, so you can confirm your score actually went from 62 → 78 → 88 across three rewrites and not just feel like it did.

You're done when the review either shows no major issues or only flags things you've made a deliberate decision to leave as they are.

## How often to re-run CV Review

- **Always** after a major rewrite
- **Always** before tailoring a CV for a specific application — pair the JD Match tab with a duplicate of your default CV (Chapter 12)
- **Periodically** as your experience grows — every few months, or after you've added a new role
- **Once before any interview** — Interview Prep is most valuable when the recruiter call is in two days, not two months

You don't need to run every tab every week. Once your CV is in good shape, leave it alone until something material changes.

## What CV Review *doesn't* do

Be aware of the limits:

- It doesn't know your industry's nuances at the level a senior practitioner would. A great CV in academia looks different from a great CV in advertising. Take its formatting advice with that in mind, and treat the Benchmark tab as a guide, not gospel.
- It doesn't know which of your bullet points are most impressive *for the role you want*. That's your judgement call.
- It doesn't replace a human reviewer. If you have someone in your network who hires for the kind of role you're going after, ask them to look at the CV too. AI feedback plus a human eye is much better than either alone.
- It can't fix a thin CV. If you genuinely don't have enough experience or relevant skills, the issue isn't your CV — it's your underlying profile. Skip ahead to Chapter 17 ("I'm not getting responses") and Chapter 19 ("I need to level up") for that conversation.

## Troubleshooting

| Problem | What to do |
|---------|------------|
| Review didn't pick up changes I made | Re-save the CV in My CVs first, then run Full Analysis again |
| Review keeps suggesting the same thing I already addressed | Re-read your edit — the AI may be right that the underlying problem isn't fully fixed |
| Review feels generic / unhelpful | Make sure target role and target industry are filled in — most tabs are noticeably better with them |
| Review flags ATS issues I don't know how to fix | Switch to a simpler Standard design on the CV Templates page (Chapter 5) |
| I'm out of monthly reviews | Use Full Analysis (one review for the whole set) instead of running tabs one by one, wait for next month, or upgrade to Growth for 50/month |
| Keywords / Benchmark / JD Match show empty results | These tabs need a target role (Keywords), a target role and industry (Benchmark), or a pasted job description (JD Match) before they have anything to analyse |

## Checklist

- [ ] Ran Full Analysis on at least one CV
- [ ] Read the feedback properly, end to end
- [ ] Ran at least three of the specialised tabs (ATS, Keywords, Achievements, Recruiter Lens, etc.)
- [ ] Made at least three substantive edits based on the feedback
- [ ] Used Bullet Transformer (or the Before/After tab) to rewrite at least two weak bullets
- [ ] Re-ran the review and confirmed the score moved
- [ ] Looked at the Action Plan tab to plan the next round of changes
- [ ] You feel comfortable that your CV would survive a 15-second recruiter scan

## Features covered in this chapter

| # | Feature |
|---|---------|
| 1 | AI CV Review |
| 2 | Bullet Transformer |

## Next chapter

[[01 How-To Documents/individual/07-skills-credentials-video|Chapter 7 — Adding skills, credentials, and a video intro]]

## References

- [[02-concepts/ai-features]] — AI capabilities
- [[01 How-To Documents/individual/05-uploading-a-cv|Chapter 5]] — Where your CV came from
