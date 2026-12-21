---
title: "Chapter 2 — Creating your account"
type: concept
created: 2026-04-20
updated: 2026-12-21
tags: [how-to, corporate, signup, authentication, onboarding]
status: active
user-types: [business]
---

# Chapter 2 — Creating your account

This chapter walks you through creating a Corporate (Business) account. Signup itself is short — under five minutes. The decisions you make here matter for longer than that, so read the warnings before you click.

## Before you start

You need:

- A **work email address you control**. Use a real corporate domain (you@company.co.za), not a personal Gmail. Your organisation identity will be tied to this email. When colleagues later ask to join your team, the owner sees whether their email domain matches yours.
- About five minutes for signup itself, plus another fifteen for organisation setup covered in Chapter 3.
- The name of your company, exactly as you want your team to see it. This is the one thing signup asks you for after your role.
- Confirmation from IT that **SSO can be configured later** if your security policy requires it. SSO is set up after the first account exists — see [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3]].

## Step 1 — Go to the signup page

Open the sign-up page directly: [https://www.sebenzahub.co.za/get-started-live](https://www.sebenzahub.co.za/get-started-live)

(The older address [https://www.sebenzahub.co.za/get-started](https://www.sebenzahub.co.za/get-started) takes you to the same page. If you type a new email on the **Log In** page at [https://www.sebenzahub.co.za/login](https://www.sebenzahub.co.za/login), it sends you to this sign-up page with your email already filled in.)

> [!screenshot] Screenshot needed: Sign-up form
> **Screen:** /get-started-live
> **Show:** The sign-up form: First Name, Surname, "Enter your email address", the POPIA consent checkbox, and the **Get Started Free** button
> **Highlight:** The POPIA consent checkbox and the Get Started Free button
> **Data:** demo data only

Fill in:

1. **First Name** and **Surname**.
2. Your work email address.
3. Tick the **POPIA consent** box. The **Get Started Free** button stays greyed out until you tick it.
4. Click **Get Started Free**.

You'll see a green message: "Magic link sent to … Check your inbox to get started." There's no password — Sebenza Hub uses magic-link login, where you click a link in your email instead of typing one. This is more secure than a password (no password to leak, no password to forget) and faster after the first time. See [[02-concepts/authentication]] for how the auth model works.

## Step 2 — Click the magic link

Check your inbox. You should see an email from Sebenza Hub within a minute or two. If you don't, check spam and any quarantine — corporate mail systems frequently filter automated mail.

![[ch02-magic-link-email.png]]

Click **Sign In to Sebenza Hub** in the email. It opens in your browser and logs you in.

> **Note:** The magic link expires after **15 minutes**. If you take too long to click it, request a new one from the Log In page.

## Step 3 — Choose your role

The first time you log in, Sebenza Hub doesn't know whether you're a job seeker, a recruitment agency, or an in-house corporate hiring team. You'll land on the role picker: "Choose your path and we'll personalize everything for you."

Choose **Business / Corporate** and click **Get Started** on that card.

![[c-ch02-role-selection-business.png]]

> [!screenshot] Screenshot needed: Role picker with Business / Corporate (c-ch02-role-selection-business.png)
> **Screen:** /onboarding
> **Show:** The three role cards: Job Seeker, Recruiter / Agency, Business / Corporate ("Scale your team effortlessly", with Enterprise-grade security, Hiring analytics dashboard, Team collaboration tools, Role & department management)
> **Highlight:** The Business / Corporate card and its Get Started button
> **Data:** demo data only

> Warning. **This is the most important click in the guide.** If you pick Business by mistake, you can undo it on the next screen: click **Back to choose your path**. That only works until you set up a company, join one, or ask to join one. After that your role is **locked** to this account, and you cannot switch this login to a Recruiter account or an Individual account.

If you also need to:

- **Test the candidate experience** as a job seeker, create a separate Individual account on a different email.
- **Engage external recruitment agencies**, they sign up themselves on the Recruiter product. You manage them from inside your Corporate account in Chapter 10 — you don't create their accounts.

These are not the same account, and they cannot share a login.

## Step 4 — Name your organisation

After you select Business / Corporate, the next screen asks: **"What is the name of your corporate organisation?"** This is the account everything hangs off: your team members sit under it, and it is what gets billed, not you personally.

> [!screenshot] Screenshot needed: Name your organisation
> **Screen:** /onboarding → organisation step
> **Show:** The "What is the name of your corporate organisation?" question, the **Back to choose your path** link above it, the name box (placeholder "e.g. Ubuntu Holdings") and the **Continue** button
> **Highlight:** The Back to choose your path link
> **Data:** demo data only

1. Type your company name and click **Continue**.
2. If someone at your company already invited your email, a card says **You have been invited to join** your company. Click the **Join** button on that card instead of setting up a second organisation.
3. If an organisation with that name already exists, you'll see **Is this your team?** with the matches. Pick **Join this team** or **Ask to join this team** if it's yours, or **No — mine is a different company** if it isn't.
4. If you asked to join, you'll wait on **Waiting for approval** until an owner of that team approves you. You can click **Cancel and set up my own instead** if you'd rather not wait.

The person who creates the organisation becomes its **owner**. Choose carefully who runs through Chapters 2 and 3 — typically the Head of Talent Acquisition or the HRIS owner. Other team members are invited from inside the dashboard once setup is done. The rest of your company details (industry, size, address, registration number, B-BBEE level) are filled in later under **Settings → Organization**, covered in [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3]].

## What happens after signup: the Free plan

Every new Business account starts on the **Free** plan automatically. You don't enter card details and you don't pick a plan to get going.

**What that means in practice:**

- **A Free-plan banner.** Once you log in, a banner at the top of the dashboard says "You're on the Free plan" with a **View plans** button. You can dismiss it.
- **Free-plan limits.** The Free plan has a cap on how many jobs can be live at the same time and on team seats. The **Plans** tab on the **Billing** page shows what each plan includes.
- **Upgrading.** When you need more, upgrade from the **Billing** page (covered in [[01 How-To Documents/corporate/04-trial-and-billing-lifecycle|Chapter 4]]). Your data, team and jobs stay where they are.
- **Trials.** Sebenza Hub can switch on a time-limited trial of a paid plan for your account. If yours has one, a trial banner shows how many days are left. Chapter 4 explains how trials work.

## What to do if signup fails

- **No magic link arrived after five minutes** — check spam and quarantine, then request a new link. If still nothing, your corporate mail server is likely blocking it. Talk to IT to whitelist the Sebenza Hub sender domain.
- **The link says "expired"** — request a new one. Links last 15 minutes by design.
- **The link works but takes you to the wrong place** — clear your browser cookies for the Sebenza Hub domain and try again. You may have a stale session from a previous visit.
- **You picked the wrong role** — if you haven't set up, joined or asked to join a company yet, click **Back to choose your path** on the company name screen. After that the role is locked, and the fix is a fresh email address.
- **You need SSO before the first login** — not possible. SSO is configured from inside the dashboard, which needs an account first. Create the first account with a magic link, then set up SSO in Chapter 3.

## Checklist

- [ ] You used a real corporate work email (not a personal one)
- [ ] You ticked the POPIA consent box and clicked **Get Started Free**
- [ ] You clicked the magic link and logged in
- [ ] You selected **Business / Corporate** as your role
- [ ] You named your organisation (or joined the one your company already has)
- [ ] You understand the role locks to this account once your company is set up
- [ ] The person who completed signup is the right long-term owner of the organisation record

## Next chapter

[[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your organisation]]

## References

- [[02-concepts/authentication]] — How magic-link and SSO authentication work
- [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your organisation]]
- [[01 How-To Documents/corporate/04-trial-and-billing-lifecycle|Chapter 4 — Trial and billing lifecycle]]
