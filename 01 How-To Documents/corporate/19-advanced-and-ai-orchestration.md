---
title: "Chapter 19 — Advanced and AI orchestration"
type: concept
created: 2026-04-28
updated: 2026-12-21
tags: [how-to, corporate, advanced, predictive-hiring, workforce-planning, hiring-manager, auto-pilot, automation, linda, whatsapp, ai]
status: active
user-types: [business]
---

# Chapter 19 — Advanced and AI orchestration

You've made it through 18 chapters. You know how to set up the org, post requisitions, receive applications, screen, interview, offer, manage vendors and the Talent CRM, automate communication, stay compliant, run workforce reporting, and analyse the funnel. This final chapter is about the surface that separates a TA function running well from a TA function running at the top of what the platform makes possible: **Predictive Hiring** for forecasting, bringing **hiring managers** into the loop, **Pipeline Auto-Pilot** as the operational fabric, and **Linda**, the AI assistant that answers candidates on WhatsApp.

These are not features you need on day one. They're features you grow into once your basic hiring engine is humming. Most corporate TA teams reach for them in months 3–6 of paid usage, not in week 1.

## 1. Predictive Hiring as a forecasting layer

Predictive Hiring was introduced in [[01 How-To Documents/corporate/09-making-offers|Chapter 9]] for per-candidate predictions such as offer acceptance. It also has a **Workforce** tab that helps you think ahead about what your hiring needs are going to look like before the requisitions are formally raised.

### Where it lives

[https://www.sebenzahub.co.za/dashboard/business/predictive-hiring](https://www.sebenzahub.co.za/dashboard/business/predictive-hiring), in the **Make Offer** sidebar group. Open the **Workforce** tab. For a forecast built from your real hiring numbers, pair it with **Analytics → Reports → Hiring-Demand Forecast** ([https://www.sebenzahub.co.za/dashboard/business/reports/planning?tab=demand](https://www.sebenzahub.co.za/dashboard/business/reports/planning?tab=demand), see [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14]]).

### What the forecasting view shows

The **Workforce Planning Predictor** works one department at a time, from details you type in:

- **Team Size** and **Department** (both required)
- **Avg Tenure**, **Growth Rate**, and **Funding Stage**
- **Recent Hires (6mo)** and **Recent Departures (6mo)**

Click **Predict Workforce Needs**. The AI returns a **Team Health Score**, **Predicted Hiring Needs** (each role with an urgency, from immediate to 12 months, and a confidence percentage), an **Attrition Forecast**, **Growth Scenarios**, a **Budget Forecast**, and **Strategic Recommendations**.

These are AI estimates from the numbers you enter. The predictor does not read your HRIS or past requisitions by itself, so the better your inputs, the better the forecast.

The **Hiring-Demand Forecast** report is the data-driven side. It uses your actual hire rate over the last 90 days to show **Open requisitions**, **Per recruiter**, **Hires (90 days)** and **Months to clear** your open requisitions at the current pace.

### Why this matters

The TA functions that win don't wait for hiring managers to send a brief. They walk into the workforce-planning conversation with: "Based on what we're seeing, Engineering will likely need 2 senior developers and a DevOps lead in the next quarter. We're already pre-sourcing the senior dev profiles." That's not magic — that's a forecast plus disciplined relationship management with the function leaders.

When the hiring manager confirms the need, you're already 4 weeks ahead of where reactive TA functions would be.

### How to use it

1. Run the Workforce Planning Predictor for each key department as part of quarterly workforce planning, and check the Hiring-Demand Forecast report weekly.

![[c-ch19-predictive-hiring-department-forecast.png]]

> [!screenshot] Screenshot needed: Workforce Planning Predictor results (c-ch19-predictive-hiring-department-forecast.png)
> **Screen:** /dashboard/business/predictive-hiring → Workforce tab
> **Show:** The Workforce Planning Predictor form filled in for a demo Engineering department, with the Team Health Score and the Predicted Hiring Needs list (roles with urgency badges and confidence percentages) below it
> **Highlight:** The Predicted Hiring Needs list
> **Data:** demo data only

2. Pick the highest-confidence predicted needs and start pre-sourcing — build a Talent CRM tag of candidates worth keeping warm against the predicted brief.
3. Send the function leader a "thinking ahead" note: "We've been watching engineering growth signals and started lining up some senior dev profiles in case the team grows over the next quarter — happy to share the shortlist whenever you're ready."

This message is the killer move. Even if the prediction is wrong, you've signalled that TA is proactive and embedded enough to anticipate. Even when wrong, the gesture earns trust.

### The honest limits

Predictive Hiring is a forecasting tool, not a crystal ball. The forecasts are AI estimates — sometimes they're wrong. Use them as a planning aid, not a guarantee. Don't over-invest in pre-sourcing for a forecast that hasn't been confirmed; do invest enough that you're not starting cold when the brief lands.

## 2. Getting hiring managers in the loop

### Hiring managers on your team — _Tier: Standard_

**Where it lives.** **Team** in the sidebar ([https://www.sebenzahub.co.za/dashboard/business/team](https://www.sebenzahub.co.za/dashboard/business/team)). You invite each hiring manager yourself; nobody from Sebenza needs to set it up.

**What this is.** Hiring managers join your company account as team members with the **Hiring Manager** role. They sign in to the same Sebenza Hub workspace as your recruiters, see the candidates for your requisitions, vote on them, and fill in scorecards.

**Why it matters.** Hiring managers who are kept outside the system ghost the process, and your requisitions stall waiting for feedback that never arrives. Bringing them into the platform, with a clear small job to do, means they actually engage. That compresses time-to-fill by days per role and shows up in the **Bottleneck Detection** card on Recruitment Analytics.

**How to use it.**

1. Open **Team** and click the invite button. In **Invite Team Member**, type the hiring manager's email address, pick **Hiring Manager** under **Role**, and click **Send Invite**. If you've used all the seats on your plan, the box tells you and offers **Upgrade plan**.
2. The hiring manager gets an invite email, accepts it, and signs in.

![[c-ch19-hiring-manager-portal-landing.png]]

> [!screenshot] Screenshot needed: Invite a hiring manager (c-ch19-hiring-manager-portal-landing.png)
> **Screen:** /dashboard/business/team → Invite Team Member
> **Show:** The Invite Team Member dialog with a demo email address typed in and "Hiring Manager" chosen in the Role dropdown; the team list behind it
> **Highlight:** The Role dropdown set to Hiring Manager
> **Data:** demo data only

3. On a requisition's **Pipeline**, the **Team votes** tab lets each person on the hiring team vote once per candidate. Ask hiring managers to vote there and fill in their scorecard (Ch.7), instead of sending feedback by email.

![[c-ch19-hiring-manager-candidate-review.png]]

> [!screenshot] Screenshot needed: Pipeline Team votes tab (c-ch19-hiring-manager-candidate-review.png)
> **Screen:** /dashboard/business/pipeline → Team votes tab
> **Show:** The Team votes tab for one demo requisition, with several candidates and the votes from two or three team members, including a hiring manager
> **Highlight:** The hiring manager's votes
> **Data:** demo data only

4. Keep an eye on the **Feedback due** count in the Pipeline's **Needs attention** panel. A hiring manager with feedback always due is a stalled-requisition risk to raise at the next workforce-planning check-in.

**Pro tip.** Don't invite every hiring manager at once. Start with the 3–5 managers who are your highest-volume hirers and your hardest-to-engage ones. Get their buy-in, show them how little you need from them (a vote and a scorecard), then expand. A failed rollout (low adoption, lots of TA chasing) damages trust in the platform — better to have 5 highly-engaged HMs than 50 ghosting ones.

## 3. Pipeline Auto-Pilot as operational fabric

Communication automation was introduced in [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11]]. At the advanced level, the rules engine on each requisition's Pipeline becomes the operational fabric that runs the function with consistency at scale.

### Pipeline Auto-Pilot

**Where it lives.** Open a requisition's **Pipeline** and click the **Auto-Pilot** tab. Rules belong to one requisition, so set them up on each requisition that needs them. You build them yourself.

**What this feature is.** Auto-Pilot holds "rules that act on this requisition when a card enters a stage, sits too long, or gets scored." Each rule has one trigger and one or more actions.

- **Triggers:** **Stage Entry**, **Time in Stage** (a number of days), **Score Threshold** (the candidate's AI score), or **Manual**.
- **Actions:** **Move to Stage**, **Send Email**, **Send WhatsApp**, **Send WA Interactive**, **WA Screening Chat**, **WA Assessment**, **Add Tag**, **Notify Team**, **Add to Talent Pool**, and **Reject**.

**Why it matters.** Every TA team has 10 admin patterns they repeat daily. Automating those reclaims hours per week per recruiter — time you can redeploy onto sourcing or relationship-building — and removes the consistency drift that creeps in when humans do the same task at different times of day.

### Common advanced rule sets

Beyond the basic touches in Ch.11, the rules that pay off most for corporate functions:

| When | Do |
|---|---|
| A candidate **enters the Interview stage** | Send WhatsApp with interview prep details (a ready-made template) |
| A candidate **sits in any stage for more than 14 days** | Notify the team (the "Stale Candidate Alert" template) |
| A candidate **sits for 3 days in the stage where the hiring manager reviews** | Notify the team, so someone chases the hiring manager |
| A candidate's **AI score is above 80% in New** | Move them to Screening (the "Fast-Track Top Talent" template) |
| A candidate's **AI score is below 20%** | Reject and add to a talent pool for future roles |
| A candidate **enters the Offer stage** | Add a tag and notify the team, so the offer approval starts on time |

### The right amount of automation

There's a temptation to automate everything. Resist. Over-automation creates a feeling of impersonality that candidates and hiring managers can sense. The right balance:

- **Automate the predictable** — confirmations, reminders, status changes, routine touches
- **Don't automate the personal** — first outreach to a senior candidate, offer negotiations, sensitive conversations, anything that needs judgment
- **Be careful with automatic rejections** — check a score-based Reject rule against real candidates before you switch it on
- **Audit your automation monthly** — switch off rules that aren't earning their keep
- **Templates first, then automation.** Don't set up Send Email rules before you have good Email Templates — the result is automated bad messages, which is worse than no automation.

### Setup path

1. **Document the manual patterns** your TA team is currently doing — what triggers what, who notifies whom.
2. **Pick the 3 highest-frequency patterns.** On the Auto-Pilot tab, click **Templates** to start from a ready-made rule, or **New Rule** to build your own in the **Create Automation Rule** box (Details, then Trigger, then Actions).
3. **Run them for 2 weeks**, check for unexpected behaviour, refine. A rule you save switched off does nothing until you activate it.
4. **Add 2–3 more rules** at a time. Don't try to automate everything in one go.
5. **Quarterly review** of all active rules — switch off anything that's producing weird results.

![[c-ch19-workflow-automation-rule-builder.png]]

> [!screenshot] Screenshot needed: Auto-Pilot rule builder (c-ch19-workflow-automation-rule-builder.png)
> **Screen:** /dashboard/business/pipeline → Auto-Pilot tab → New Rule
> **Show:** The Create Automation Rule dialog on the Trigger step with "Time in Stage" chosen and a day count set, and the list of existing rules with their on/off switches behind it
> **Highlight:** The Time in Stage trigger
> **Data:** demo data only

## 4. Linda — the WhatsApp assistant

Linda was introduced briefly in [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11]]. She's Sebenza Hub's AI recruitment assistant on WhatsApp: when candidates message the Sebenza Hub WhatsApp number, Linda answers them.

### What Linda does

Linda holds a real conversation rather than walking a fixed menu. She can:

- **Hold context across turns** in the WhatsApp conversation
- **Search open jobs** for the candidate
- **Check the status of an application** the candidate has made
- **Answer common questions** from the platform's FAQ
- **Hand off to a person** when the candidate asks to speak to a real recruiter

### Where Linda shows up

You don't configure Linda directly — Sebenza runs her on the platform's WhatsApp number. Your own WhatsApp touches (Auto-Pilot WhatsApp actions, WhatsApp screening chats, messages from the Unified Inbox) are separate from Linda, and so are the other AI features in this manual, such as AI screening, candidate summaries and Content Repurpose.

### Why this matters for governance

Linda handles the routine "what jobs do you have" and "where is my application" questions, so your team spends its time on the conversations that need judgment. The consequential calls — who to shortlist, who gets an offer — stay with people.

Keep that line clear. When you review an AI-assisted decision later (which you will, when an EE audit or a candidate complaint or a regulator asks), you want a human decision on record: scorecards, Team votes, and offer approvals. The Audit Trail ([[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]]) records the activity of the people on your account; it does not show the inside of Linda's conversations.

This is increasingly material as AI features take on more of the operational load. The TA functions that get this right — that have AI doing the volume work, with humans making the consequential calls on the record — are the ones that scale without compounding regulatory risk.

![[c-ch19-linda-tool-call-audit-detail.png]]

> [!screenshot] Screenshot needed: Linda on WhatsApp (c-ch19-linda-tool-call-audit-detail.png)
> **Screen:** A phone showing a WhatsApp chat with the Sebenza Hub number
> **Show:** A demo candidate asking for open jobs, Linda replying with two matching jobs, then the candidate asking about an application and Linda giving its status
> **Highlight:** Linda's job search reply
> **Data:** demo data only

## A final word on running the function

Twenty years in TA leadership will teach you a few things. The most important ones aren't features:

1. **The candidates and hiring managers you treat best in the worst moments are the ones who become your moat.** Great TA service when things are smooth is table stakes; great service when things are hard is what builds lasting credibility with the business.

2. **Track everything, but act on the few things that matter.** The platform gives you a lot of dashboards. A handful of the reports in Ch.14 are the ones you actually need weekly. The rest is for specific moments.

3. **Compounding beats heroics.** A TA team that hires 4 strong people a quarter for 5 years has hired 80 strong people. A TA team that hires 8 a quarter for 6 months and burns out has hired 16. Sustainable rhythms win.

4. **Honesty is the cheapest competitive advantage.** Telling a candidate the truth about a role, telling a hiring manager the truth about their unrealistic brief, telling yourself the truth about your numbers — none of these cost anything, and they all compound into trust.

5. **The platform is a tool, not a strategy.** Sebenza Hub is the most capable corporate hiring platform built for South Africa. But the TA functions that win on it are the ones whose strategy was right *before* they used the platform. The platform amplifies what you bring; it doesn't substitute.

You now have everything you need to use the platform properly. The rest is execution. Good luck.

## Features covered in this chapter

| # | Feature | Tier |
|---|---------|------|
| 1 | Predictive Hiring — Workforce tab (forecasting) | Premium |
| 2 | Hiring-Demand Forecast report | — |
| 3 | Hiring managers on your team (Team invite, Team votes) | Standard |
| 4 | Pipeline Auto-Pilot | — |
| 5 | Linda (WhatsApp assistant) | _run by Sebenza on the platform WhatsApp number_ |

## Checklist

- [ ] You understand what the Workforce Planning Predictor and the Hiring-Demand Forecast show, and use them as workforce-planning inputs
- [ ] Your highest-volume / highest-friction hiring managers are invited with the Hiring Manager role and vote in Team votes
- [ ] Your busiest requisitions have Auto-Pilot rules, and you review them every quarter
- [ ] You know what Linda does on WhatsApp, and you keep consequential decisions with people, on the record
- [ ] You've internalised the principle that the platform amplifies discipline, doesn't replace it

## End of guide

You've reached the end. Use [[01 How-To Documents/corporate/index|the manual index]] to jump back to any chapter.

## References

- [[01 How-To Documents/corporate/index|Manual index]]
- [[01 How-To Documents/corporate/09-making-offers|Chapter 9 — Predictive Hiring (per-candidate)]]
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications (Pipeline)]]
- [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11 — Communication and automation, Linda intro]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
- [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[03-workflows/business-journey]] — The full journey doc this guide is built on
