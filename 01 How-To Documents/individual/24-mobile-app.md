---
title: "Chapter 24 — Using the mobile app"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, individual, mobile, mobile-app, notifications]
status: active
user-types: [individual]
---

# Chapter 24 — Using the mobile app

Sebenza Hub has a native mobile app that pairs with the web dashboard. The web dashboard is the primary experience — it has every feature in this manual — but the mobile app exists for the moments when sitting at a laptop isn't an option: swiping through new matches in a queue, replying to a recruiter on the train, recording a video answer from your phone, or running a quick interview rehearsal between meetings.

This chapter is short by design. The app puts the things you do most often from a phone up front; everything else is one or two taps deeper.

## Installing the app

The mobile app installs through the standard channels:

- **iPhone / iPad** — search for *Sebenza Hub* in the App Store and install.
- **Android** — search for *Sebenza Hub* in the Google Play Store and install.

The first time you open the app it takes you to sign in. If you've already created an account on the web (Chapter 2), you sign in with the same email and the same magic link — the platform identifies you across devices. Type your email, tap **Send magic link**, and tap the link in the email (it expires in 15 minutes). If your employer has set up company sign-in, you can tap **Sign in with company SSO** instead. New to Sebenza Hub? Tap **Get started free** at the bottom of the sign-in screen.

> [!screenshot] Screenshot needed: Mobile sign-in
> **Screen:** Mobile app → sign-in screen (/mobile/login)
> **Show:** The "Welcome back" screen with the email box, the Send magic link button, Sign in with company SSO, and the "Get started free" link
> **Highlight:** The Send magic link button
> **Data:** demo data only

The app uses Capacitor under the hood, which means the web dashboard and the mobile shell share a lot of code but the mobile shell is its own native binary. You don't have to think about that — it's relevant only if a future support article tells you to "reinstall the app" rather than "refresh the page."

## What's available in the mobile app

The mobile app has five tabs along the bottom:

| Tab | What's there |
|-----|--------------|
| **Home** | A greeting, your readiness, quick numbers (Applications, Interviews, Offers, Views), a **Jobs for you** row, and a **Continue coaching** row for the AI coach. |
| **Jobs** | Browse and filter listings on the go — Keywords, Location, Job Industry, Employment Type, Salary (R / month) and Sort By. Flip between a list and a swipe deck to move through matches quickly. |
| **Dashboard** | Every job-seeker feature, grouped as Build Profile, Search & Apply, Track Applications, Interview & Offer, Career Development, Learning, Advanced (Optional), Knowledge Base and Account. This is where you'll find CV Review, Interview Simulator, Salary Negotiator, Market Radar, Community, Mentorship, Settings and more. |
| **Inbox** | Your messages with recruiters, with All and Unread views. |
| **You** | Your account: Profile details, Verifications, CV & documents, Billing & plans, Notifications, Language, App settings, Help centre, Privacy Policy, Terms of Use and **Sign out**. |

> [!screenshot] Screenshot needed: Mobile Home and bottom tabs
> **Screen:** Mobile app → Home (/mobile/ind/home)
> **Show:** The Home screen with the greeting, readiness card, stat tiles and Jobs for you row, plus the bottom tab bar (Home, Jobs, Dashboard, Inbox, You)
> **Highlight:** The bottom tab bar
> **Data:** demo data only

The Dashboard tab follows the web menu as it used to be laid out, so a few names differ from the web sidebar you met in Chapter 4 (for example **Interview Vault** and **Mentor Connect** are their own rows on the phone, where the web puts them as tabs on the Community page).

> [!screenshot] Screenshot needed: Mobile Dashboard tab
> **Screen:** Mobile app → Dashboard (/mobile/ind/dashboard)
> **Show:** The feature groups (Build Profile, Search & Apply, Track Applications, Interview & Offer, and so on) with their rows
> **Highlight:** nothing
> **Data:** demo data only

## Settings on your phone

You can change your settings in the app too. Open **Dashboard → Settings**, or tap **Notifications**, **Language** or **App settings** on the **You** tab. The Settings screen has tabs for Privacy, Notifications, Preferences, **Career DNA**, **Matching** (match weights, quick automation, smart rules, Job Market Radar and the Interview AI War Room), **Autopilot**, Appearance, Language and Account. These are the same settings as on the web (Chapters 20 to 22).

> [!screenshot] Screenshot needed: Mobile Settings
> **Screen:** Mobile app → Settings (/mobile/ind/settings)
> **Show:** The Settings tab row (Privacy, Notifications, Preferences, Career DNA, Matching, Autopilot, Appearance, Language, Account) with the Autopilot tab open
> **Highlight:** The Career DNA, Matching and Autopilot tabs
> **Data:** demo data only

## When you're offline

Mobile networks in South Africa are uneven. The app needs a connection to load your data and to do anything — apply, reply, generate a cover letter or run an AI interview session.

If you open the app with no connection, it shows **You're offline — check your connection** with a **Retry** button. Your session is kept, so once you're back online, tap Retry and carry on without signing in again.

## Features that work better on the web

Some features fit a bigger screen better. Every page in the Dashboard tab opens on the phone, but these are easier at a laptop:

- **CV building and editing** — designing a CV with templates and a live preview is easier on the web, even though the app can show your CVs and templates.
- **Application Portal** and **Candidate Hub** deep-dives — lots of panels at once.
- **Full Interview Simulator sessions** — the app has quick practice; long sessions are more comfortable on the web.
- **Salary Negotiator** structured workflow — covered in Chapter 16.
- **Career DNA, Autopilot and Market Radar setup** — they're in the app's Settings, but there are a lot of controls to work through.

## Notifications

The mobile app receives push notifications for:

- Recruiter messages
- Interview invitations
- Application status changes
- Reminders you've set up (Chapter 13)
- Market Radar alerts if you've configured them (Chapter 22)

Tune notifications in the app from **You → Notifications** (it opens the Notifications tab in Settings), or on the web in **Settings → Notifications**. The two share the same underlying preferences.

## When to use the mobile app vs the web dashboard

| Use the mobile app for… | Use the web for… |
|-------------------------|-------------------|
| Quick check-ins between meetings | Building or editing CVs |
| Replying to a recruiter from the train | Running CV Review |
| Swiping through new matches over coffee | Working through Career DNA, Autopilot, Market Radar setup |
| Recording a quick video answer | Full Interview Simulator sessions |
| Checking your Home screen in the morning | Salary Negotiator structured workflow |
| Quick search and apply when something looks right | Application Portal and Candidate Hub deep-dives |

If you mostly use the platform from your phone, that's fine — just keep one weekly session on the web for the bigger setup tasks.

## Checklist

- [ ] Installed the app from the App Store or Play Store
- [ ] Signed in with the magic link
- [ ] Tried the five tabs — Home, Jobs, Dashboard, Inbox, You
- [ ] Tuned notification preferences so the app isn't louder than you want it to be
- [ ] You know which tasks are easier on the web (CV building, deep workflows) and which belong on mobile

## References

- [[01 How-To Documents/individual/02-creating-your-account|Chapter 2]] — Magic-link login (same flow on web and mobile)
- [[01 How-To Documents/individual/04-first-10-minutes|Chapter 4]] — The full web dashboard
- [[01 How-To Documents/individual/13-tracking-applications|Chapter 13]] — The Inbox lives here on the web
