---
title: "Chapter 4 — Trial and billing lifecycle"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, billing, trial, plans, upgrade]
status: active
user-types: [business]
---

# Chapter 4 — Trial and billing lifecycle

Every new Business account starts on the **Free** plan, then lives on whichever paid plan you upgrade to. Some accounts also get a time-limited **trial** of a paid plan, switched on by Sebenza Hub. This chapter walks through the lifecycle end-to-end so finance, the account owner, and the TA leader all share the same picture of what happens when. The Billing page lives at [https://www.sebenzahub.co.za/dashboard/business/billing](https://www.sebenzahub.co.za/dashboard/business/billing) in the **Account** sidebar group at the bottom of the dashboard.

## Day 0 — signup

You complete onboarding with a Business account (Chapter 2) and the platform automatically puts your organisation on the **Free** plan.

You do not enter card details. You do not pick a plan. Free has no end date — you can stay on it as long as you like.

While you're on Free, a banner at the top of the dashboard says **"You're on the Free plan"**, with a short line about the Free limits and a **View plans** button that opens the public Pricing page. You can close the banner with the **X**; it comes back after 7 days.

## If your account has a trial

Sebenza Hub can switch on a trial of the **Growth** plan for your account — for example as part of a sales conversation. You can't start one yourself from the dashboard. During a trial the account behaves like a Growth customer. Standout markers:

- **The trial banner.** A banner across the top of the dashboard says "You're on a free trial — N days left of full access", with an **Upgrade** button. It's there so the trial end is never a surprise.
- **In the last 7 days**, the banner turns amber: "Only N days left in your free trial", then "ends tomorrow" and "ends today", with a **Choose a plan** button.

![[c-ch04-trial-banner.png]]

> [!screenshot] Screenshot needed: Trial banner (c-ch04-trial-banner.png)
> **Screen:** /dashboard/business/home with an active trial
> **Show:** The trial banner across the top of the dashboard reading "You're on a free trial — N days left of full access" with the Upgrade button. If possible, a second crop of the amber last-week version ("Only N days left in your free trial" with Choose a plan)
> **Highlight:** The days-left count
> **Data:** demo data only

- **Caps on some features.** Sebenza Hub can cap how often a trial account uses features that cost real money per use. When you hit a cap, or try a feature your plan doesn't include, an upgrade dialog opens saying the feature "isn't on your plan", with the way to upgrade.

![[c-ch04-upgrade-dialog.png]]

> [!screenshot] Screenshot needed: Upgrade dialog (c-ch04-upgrade-dialog.png)
> **Screen:** Any dashboard page, after opening a feature that isn't on the current plan
> **Show:** The upgrade dialog with its "<feature> isn't on your plan" title and the upgrade option
> **Highlight:** The dialog title
> **Data:** demo data only

Use the trial for a real evaluation. Stand up your team, post real requisitions, run a real pipeline, run the integrations you actually plan to use. Buyers who treat the trial as a real pilot get a real signal; buyers who poke at the dashboard for an hour on the last day don't.

### 7 days before the end — reminder email

A reminder email lands in your inbox about a week before the trial ends. It's only sent once. Use it as the trigger to:

- Get the procurement decision in motion if it isn't already.
- Confirm the plan you'll upgrade to (see the plan table below).
- Make sure the person who pays (set under **Who pays for this account** on the Team page) has a saved card.

### 1 day before the end — reminder email

A second reminder lands the day before the trial ends. By this point the decision should be made.

### End of trial

Two paths:

- **You upgraded.** The paid plan becomes your active plan and there's no break for your team — paid features stay on, the trial banner disappears, and the Billing page shows the new plan.
- **You did nothing.** The trial expires automatically and your account falls back to the **Free** plan. A red banner says **"Your free trial has ended"** with an **Upgrade now** button, and you get an email saying the trial has ended. You **do not lose data** — every requisition, candidate, application, comment, audit trail entry, and integration setting remains intact. What changes is what you can do with them.

If you let it expire and want a paid plan later, you can upgrade at any time. An account can't have a new trial within 6 months of its last one, so don't expect to bounce in and out.

## Upgrading: how it actually happens

Upgrading is done from the **Billing** page ([https://www.sebenzahub.co.za/dashboard/business/billing](https://www.sebenzahub.co.za/dashboard/business/billing)). The page is called **Billing & Plans**.

1. Open the page. The **Current Plan** card at the top shows your plan, its status, and (on a paid plan) the next billing date.

![[c-ch04-billing-page-trial.png]]

> [!screenshot] Screenshot needed: Billing & Plans page (c-ch04-billing-page-trial.png)
> **Screen:** /dashboard/business/billing
> **Show:** The Billing & Plans header ("Manage your corporate subscription and billing"), the Current Plan card, and the Plans and Invoices tabs
> **Highlight:** The Current Plan card
> **Data:** demo data only

2. On the **Plans** tab, pick **Monthly** or **Annual** with the switch (annual shows a **Save 20%** badge). Each plan card shows its price and what it includes; your own plan is marked **Current Plan**, and Starter is marked **Most Popular**. Click **Upgrade** on the plan you want.

![[c-ch04-plan-comparison-checkout.png]]

> [!screenshot] Screenshot needed: Plan cards on the Plans tab (c-ch04-plan-comparison-checkout.png)
> **Screen:** /dashboard/business/billing?tab=plans
> **Show:** The Monthly / Annual switch with the Save 20% badge and the corporate plan cards (Free, Starter, Growth, Pro, Enterprise) with their Current Plan, Most Popular and Upgrade buttons
> **Highlight:** The Upgrade button on the Growth card
> **Data:** demo data only

3. You're taken to a secure payment page to enter card details and pay. When you're done, you come back to Sebenza Hub. There's no separate "activate" step.

![[c-ch04-billing-page-active-paid.png]]

> [!screenshot] Screenshot needed: Billing page on a paid plan (c-ch04-billing-page-active-paid.png)
> **Screen:** /dashboard/business/billing
> **Show:** The Current Plan card on a paid plan with the active status badge, the Next billing date and the Cancel button, and the Invoices tab listing a paid invoice
> **Highlight:** The Next billing date
> **Data:** demo data only

After payment, the platform:

- Activates the paid plan for your organisation.
- Removes the Free-plan or trial banner.
- Stops sending trial reminder emails.
- Lists the payment on the **Invoices** tab.

Only the person who manages the organisation's plan can upgrade. Other team members see "Managed by … owner" on the Billing page and a note to ask the owner to upgrade.

## Cancelling or resuming

On a paid plan, the **Current Plan** card has a **Cancel** button. The **Cancel Subscription** dialog explains that access continues until the end of the current period, you won't be charged again, and paid features stop after that date. Click **Confirm Cancel** to go ahead, or **Keep My Plan** to back out. If a plan is paused or set to cancel, a **Resume** button shows in the same place. The Free plan has no Cancel button.

## Plan tiers, in one table

The corporate plans, as the plan cards on the Billing page describe them:

| Tier | Who it's for | Headline features (from the plan card) | Notes |
|------|-------------|-------------------|-------|
| **Free** | Getting your hiring team started | 5 active job posts + 3 team members · Basic ATS + POPIA consent tracking | Free forever, no card required |
| **Starter** | Growing teams | 75 jobs/month + 15 team seats + custom branding · Full ATS, analytics dashboard, scheduling · POPIA + EE reporting, internal job board | Marked **Most Popular** |
| **Growth** | Enterprise-grade hiring | Unlimited jobs + unlimited team members · HRIS (BambooHR), SSO, white-label, read-only API · Full POPIA, B-BBEE, EE, LRA compliance + workforce planning | The plan a Sebenza Hub trial unlocks |
| **Pro** | Scaling employers | 15 team seats with role-based access control · 6,000 monthly AI credits · Advanced analytics and custom reporting | Includes everything in Growth |
| **Enterprise** | Large organisations | Unlimited seats and posts (fair use) · White-label hiring portal under your domain · SSO, custom integrations, and dedicated CSM | Contact sales |

Click **Expand all** on a card to see its full feature list.

## What to do before you upgrade

- **Confirm the seat count.** Check how many people need their own login, and compare it with the seats on each plan card.
- **Identify your blocking features.** SSO for Azure AD or Okta, HRIS integration, white-labelling, workforce planning and API access appear from Growth up on the plan cards. If you need any of them, plan for Growth or higher regardless of the seat count.
- **Plan the timing.** If you're on a trial, upgrade before it ends. There's a real cost to letting the account drop to Free for even a day — paid features stop, your team notices, and the rebuild of trust costs more than the time saved.

## Checklist

- [ ] You know which plan your organisation is on (Billing → Current Plan)
- [ ] If you have a trial, the account owner has noted the end date shown in the trial banner
- [ ] The person under **Who pays for this account** on the Team page has a saved card
- [ ] The plan you'll upgrade to has been agreed based on actual feature and seat needs
- [ ] If you had a trial, you upgraded before it ended rather than letting the account drop to Free

## Next chapter

[[01 How-To Documents/corporate/04.5-the-corporate-dashboard|Chapter 4.5 — The corporate dashboard]]

## References

- [[01 How-To Documents/corporate/02-creating-your-account|Chapter 2 — Creating your account]]
- [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your organisation]]
- [[02-concepts/billing-system]] — Plan tiers and metering model
