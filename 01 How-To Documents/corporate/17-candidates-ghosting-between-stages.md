---
title: "Chapter 17 — \"Candidates are ghosting between stages\""
type: concept
created: 2026-04-28
updated: 2026-12-21
tags: [how-to, corporate, troubleshooting, scenario, ghosting, engagement, unified-inbox, pipeline, auto-pilot, re-engagement]
status: active
user-types: [business]
---

# Chapter 17 — "Candidates are ghosting between stages"

You sourced them. You screened them. They were enthusiastic in the first call. Then — silence. They stopped opening emails, stopped replying to WhatsApp, stopped showing up. Ghosting is the most demoralising failure mode in corporate hiring because it feels personal even when it isn't. This chapter is about the diagnostic, the prevention, and the recovery.

## What ghosting actually looks like

Open the Pipeline ([[01 How-To Documents/corporate/06-receiving-applications|Chapter 6]]) for a requisition and click the **Stages** tab. It shows how many candidates sit in each stage and the average days they've sat there. Back on the **Board**, the **Needs attention** panel counts the cards that are waiting on you or have feedback due. Look at each stuck card. The candidates you can identify as "ghosting" usually share these patterns:

- They were responsive at the start, then progressively slower
- Their last message was non-committal ("Let me think about it")
- Their conversation in the Unified Inbox shows a **low engagement** level or a **negative** sentiment trend
- They've stopped replying to emails and WhatsApp
- Calls go to voicemail; messages go unread

![[c-ch17-stage-age-stuck-cards.png]]

> [!screenshot] Screenshot needed: Pipeline Stages tab with stuck candidates (c-ch17-stage-age-stuck-cards.png)
> **Screen:** /dashboard/business/pipeline → Stages tab
> **Show:** One requisition's Stages tab with the count of candidates and the average days in each stage, and the Needs attention panel on the side showing "Waiting on us" and "Feedback due" counts
> **Highlight:** The stage with the highest average days
> **Data:** demo data only

If 5+ candidates show this pattern in a week, it's not random — it's a systemic issue.

## Why candidates ghost

Six common causes, in rough order of frequency:

### 1. They got a competing offer

The most common cause. They didn't tell you because they felt bad about the time you'd invested. They simply went silent.

**Detection:** Predictive Hiring's **Offer** tab (Ch.9) returned a low acceptance probability. Or the candidate was strong and senior — those are the ones with multiple options.

**Prevention:** Move faster. Reduce time-to-offer. Be the first credible offer they receive. Corporate processes can't always match a startup's speed, but 2 weeks faster is achievable for most teams just by removing one redundant interview round.

### 2. The process is too slow

Long gaps between stages signal indifference to the candidate. After 2 weeks of silence between screening and interview, even motivated candidates lose interest.

**Detection:** Days in stage on the Pipeline's **Stages** tab. Anything sitting at 7+ days at one stage is at high risk.

**Prevention:** The 30-second response rule. Even when you don't have an update, send a "still in review, expect news by [date]" message. Silence kills. Hiring-manager engagement is the most common bottleneck in corporate hiring; chase it actively.

### 3. The role didn't match what they expected

What you described in the first call doesn't match what they're seeing in the JD or the interview process. They're not interested in the actual role.

**Detection:** Their engagement was high until they read the JD or had the first interview, then dropped. Specific moment, specific cause.

**Prevention:** Be honest in the first call. Don't oversell to keep them interested. The candidate who walks away after an honest first call is better than the candidate who ghosts after stage 4 (and tells five friends about a bad experience).

### 4. Salary expectations are misaligned

You didn't ask, or they hedged, or the salary in the JD isn't what you discussed. They've decided it's not worth their time but won't tell you.

**Detection:** They went quiet after seeing the salary or the offer band signal. They were active until then.

**Prevention:** Ask the salary question early. First call, no later. "What's your minimum acceptable total compensation for a move?" Don't take "depends" as an answer. For corporate hiring, also flag the salary band early in the recruiter screen so the candidate self-selects out if there's a mismatch.

### 5. They got a counter-offer from their current employer

They told their boss they were leaving. Their boss matched or exceeded the move. They decided to stay. Embarrassed, they ghost you.

**Detection:** Senior candidates who were close to offer, then suddenly went silent in week 4–6 of the process.

**Prevention:** Address the counter-offer risk explicitly during the offer conversation. "What will you do if your current employer offers you a counter?" The honest answer tells you whether to bother proceeding. Predictive Hiring's **Counter-Offer** tab helps you prepare that conversation.

### 6. Personal life intervened

Family issue, health issue, sudden change in circumstances. Recruitment isn't their priority anymore. They didn't tell you because it's personal.

**Detection:** Hard to detect upfront. Often comes with a brief explanatory message later.

**Prevention:** None — but soft re-engagement after 30 days often re-activates them when life settles down. Keep them in the Talent CRM with a "do not contact for 30 days" note rather than deleting them.

## The detection signals to watch

The platform has three signals that help you spot ghosting before it happens:

### Ghost risk (Analytics and Predictive Hiring)

On **Analytics → Recruitment** ([https://www.sebenzahub.co.za/dashboard/business/analytics](https://www.sebenzahub.co.za/dashboard/business/analytics)), the **Overview** tab's **Talent Pool & Risk** card shows a **Ghost Risk** split: how many candidates are high, medium and low risk. A rising "High" count is your early warning.

**Action:** When the count rises, find the candidates behind it and intervene. A phone call from the hiring manager beats another email from the recruiter.

**Try: Predictive Hiring — Ghosting tab _(Premium)_.** Why this helps in this scenario: the **Candidate Ghosting Predictor** takes one candidate's current stage, days in pipeline, days since last contact, responsiveness and interviews completed, and gives a stage-by-stage risk, a communication playbook and a re-engagement sequence. Open it at [https://www.sebenzahub.co.za/dashboard/business/predictive-hiring](https://www.sebenzahub.co.za/dashboard/business/predictive-hiring), fill in the job and candidate on the **Predict** tab first, then click **Predict Ghosting Risk**.

> [!screenshot] Screenshot needed: Ghost Risk card and Ghosting Predictor
> **Screen:** /dashboard/business/analytics → Overview tab, and /dashboard/business/predictive-hiring → Ghosting tab
> **Show:** The Talent Pool & Risk card with the Ghost Risk donut (High, Medium, Low counts); then the Candidate Ghosting Predictor form filled in for one demo candidate with the Stage-by-Stage Risk result below it
> **Highlight:** The "High" ghost risk count and the Predict Ghosting Risk button
> **Data:** demo data only

### Sentiment and engagement (in the Unified Inbox)

Open a conversation in the **Unified Inbox** (Ch.11). The banner at the top of the thread shows a **Health** score, the **sentiment trend** (positive, neutral or negative), the **engagement level** (high, medium or low) and any risk flags. A candidate whose sentiment has shifted from positive to neutral is on the path. The inbox's **Needs Attention** and **SLA Tracker** views, and the **Unanswered Inbound** and **Stale > 3 Days** smart filters, show who is waiting on you.

**Action:** Read the latest messages in that thread. Often it's a small concern you can address before it festers — sometimes it's something a hiring manager said in an interview that the candidate is now stewing on.

![[c-ch17-sentiment-flag-inbox.png]]

> [!screenshot] Screenshot needed: Unified Inbox conversation banner (c-ch17-sentiment-flag-inbox.png)
> **Screen:** /dashboard/business/unified-inbox → an open thread
> **Show:** One candidate conversation with the banner at the top showing the Health score, a "negative" sentiment badge, a "low engagement" badge and a risk flag; the Inbox, Needs Attention and SLA Tracker view buttons above
> **Highlight:** The sentiment and engagement badges
> **Data:** demo data only

### Stage age in the Pipeline

Days stuck at one stage. Beyond 5–7 days at any stage, the risk of ghosting climbs sharply.

**Action:** Daily Pipeline triage. Turn on the **Waiting on me** quick filter on the board — cards where the next action is yours, including interview feedback you owe. That's your morning starting view (Ch.6). The **Over SLA** filter shows cards past the day target for their stage, where a target has been set.

## Stage-specific ghosting patterns

Different stages produce different ghosting causes:

| Stage | Common cause |
|---|---|
| **Sourced → first response** | They never had real interest; cold outreach didn't land |
| **First call → screened** | Salary surprise, role surprise, scheduling friction with hiring manager |
| **Screened → interviewed** | Process is too slow; they got a competing offer; hiring manager is dragging on the shortlist review |
| **Interview → second interview** | Bad first interview experience (interviewer was rude, late, unprepared) |
| **Interview → offer** | Salary insecurity; they suspect the offer will be too low |
| **Offer sent → response** | Better offer elsewhere; counter-offer from current employer |
| **Offer accepted → start date** | "Buyer's remorse" — they're regretting the move |

![[c-ch17-dropoff-funnel-stages.png]]

> [!screenshot] Screenshot needed: Stage Drop-off Waterfall (c-ch17-dropoff-funnel-stages.png)
> **Screen:** /dashboard/business/analytics → Command Center tab
> **Show:** The Stage Drop-off Waterfall chart (Retained and Dropped bars per stage) with the "% lost" figures between each pair of stages underneath
> **Highlight:** The stage pair with the biggest "% lost"
> **Data:** demo data only

The cause changes by stage, so the fix changes too. Ghosting at the final stage is a different problem than ghosting at first response.

## The prevention rituals

Three habits prevent 80% of ghosting:

### 1. The 30-second response rule

Every inbound candidate message gets a response within 30 seconds, even if the response is "Got your message, will reply properly by EOD." Silence is the #1 cause of disengagement. For corporate teams with multiple recruiters, the Unified Inbox (Ch.11) makes this achievable as long as someone owns the inbox during business hours.

### 2. Status updates between stages

After every interaction, send a "what happens next and when" message. "I'll be in touch by Wednesday with the next step" — and then deliver on Wednesday or apologise for the delay. Save your common updates as **Email Templates** (Ch.11), and use **Schedule Send** in the Unified Inbox to line up the Wednesday message now.

**Try: Pipeline Auto-Pilot.** Why this helps in this scenario: on a requisition's Pipeline, the **Auto-Pilot** tab holds rules that act when a card enters a stage, sits too long, or gets scored. A **Stage Entry** rule with a **Send Email** action (a saved template or your own message) sends the "what happens next" note every time, so silence stops being your default state. Click **New Rule** to build one, or **Templates** to start from a ready-made rule.

![[c-ch17-recovery-sequence-day1-day8.png]]

> [!screenshot] Screenshot needed: Auto-Pilot rule and re-engagement sequence (c-ch17-recovery-sequence-day1-day8.png)
> **Screen:** /dashboard/business/pipeline → Auto-Pilot tab → New Rule; and /dashboard/business/predictive-hiring → Ghosting tab
> **Show:** The "Create Automation Rule" dialog on the Trigger step with "Stage Entry" chosen, then the Actions step with a Send Email action; and the Ghosting tab's Re-Engagement Sequence card for one demo candidate
> **Highlight:** The Stage Entry trigger and the Send Email action
> **Data:** demo data only

### 3. Fast follow-ups

Schedule a follow-up the moment you finish a conversation. Not "I'll remember to follow up" — put it in the platform. Manual memory fails; system memory doesn't. For corporate teams, this is also where Auto-Pilot earns its keep — a **Time in Stage** rule with a **Notify Team** action warns the team when a card has sat in a stage for the number of days you set.

## The recovery playbook

Sometimes a candidate has already gone silent. The recovery sequence:

### Day 1 — light touch

Send a single, low-pressure message. "Hi [name], haven't heard from you in a few days — everything OK on your side? No pressure either way, just want to make sure you're not stuck waiting on me for something."

### Day 4 — direct check-in

If no response, one more message. Be more direct. "Hi [name], following up — I want to make sure I'm not assuming you're still interested in the [role title] role. If your circumstances have changed, totally fine — just let me know either way so I can plan next steps."

### Day 8 — final touch (optional channel switch)

Last attempt, ideally on a different channel. If you've been emailing, try WhatsApp (with consent) or LinkedIn. Keep it brief. "Last note from me on this one — if I don't hear back, I'll assume timing isn't right and put your profile on pause. All the best whatever you decide."

### After Day 8 — let go

Move the candidate to the Talent CRM with a re-engagement tag (Ch.10). Don't keep messaging. Pursuing harder makes you look desperate. Let them come back to you when they're ready.

The fact that you handled the ghost gracefully — without pressure, without guilt, without final-attempt drama — is what makes them reachable in three months when their situation changes. For corporate hiring, where you'll often have multiple roles open at the same skill level over a year, this matters more than it does for one-off agency placements.

## What NOT to do

- **Don't send guilt messages.** "After all the time I invested in you" is the fastest way to ensure you never hear from them again — and ensure the story they tell about your employer brand is "they were pushy when I went quiet".
- **Don't escalate to their current employer.** Ever. Career-ending move for the candidate, brand-ending move for you.
- **Don't blast them with automated messages.** Daily emails for two weeks is harassment, not persistence.
- **Don't take it personally.** Most ghosting is about the candidate's situation, not your value. Your reaction matters more than the ghost itself.

## Pro tips

- **Ghost risk and the inbox signals are your early warning.** Watch them. Act on declines before they become ghosts.
- **The 30-second response rule prevents more ghosting than any other tactic.** It's that simple.
- **Honesty in the first call is the best ghost insurance.** Honest descriptions filter out the people who'd ghost; oversold descriptions attract them.
- **Document why each ghost happened** in their record. Patterns emerge — you may discover that your ghost rate is concentrated at one stage or one hiring manager, which points to a fixable cause.
- **A graceful let-go preserves the future relationship.** Pursue too hard and you lose them forever; let go cleanly and they often come back.
- **Hiring-manager dragging is the silent ghost-cause.** When candidates ghost between Screened and Interviewed, the cause is more often a hiring manager who took 9 days to look at the shortlist than the candidate themselves losing interest. Check the **Feedback due** count in the Pipeline's **Needs attention** panel as part of your weekly review.

## Features referenced in this chapter

| # | Feature | Tier | Used at step |
|---|---------|------|--------------|
| 1 | Predictive Hiring — Ghosting tab | Premium | Detection — per-candidate ghosting risk |
| 2 | Unified Inbox conversation intelligence | — | Detection — sentiment and engagement |
| 3 | Pipeline Auto-Pilot | — | Prevention — status updates and follow-up alerts |

## Checklist

- [ ] You check Ghost Risk and the inbox's sentiment and engagement signals as leading indicators
- [ ] You're applying the 30-second response rule across the TA team
- [ ] Recruiters send status updates between stages, not just when they have news
- [ ] You have a recovery sequence ready (Day 1 / Day 4 / Day 8)
- [ ] You move ghosted candidates to the Talent CRM with a re-engagement tag, not delete them
- [ ] You don't send guilt messages or pursue past Day 8
- [ ] Hiring-manager responsiveness (feedback due) is tracked as part of TA leadership reporting

## Next chapter

[[01 How-To Documents/corporate/18-hiring-managers-unhappy-with-calibre|Chapter 18 — "Hiring managers are unhappy with the calibre"]]

## References

- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications (Pipeline)]]
- [[01 How-To Documents/corporate/09-making-offers|Chapter 9 — Making offers (Predictive Hiring)]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing (Talent CRM)]]
- [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11 — Communication and automation (Unified Inbox, Email Templates)]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[01 How-To Documents/corporate/16-time-to-fill-creeping-up|Chapter 16 — Time-to-fill creeping up]]
- [[01 How-To Documents/corporate/18-hiring-managers-unhappy-with-calibre|Chapter 18 — Hiring managers unhappy with calibre]]
