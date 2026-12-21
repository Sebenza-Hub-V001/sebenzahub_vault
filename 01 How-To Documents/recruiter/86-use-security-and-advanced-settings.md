---
title: "Chapter 86 — Use security and advanced settings"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, settings, security, popia, api-keys, webhooks, ai-autopilot, candidate-experience, white-label]
status: active
user-types: [recruiter]
part: "Part 13 — Account and help"
plan-chapter: 86
dashboard-path: /dashboard/recruiter/settings
---

# Chapter 86 — Use security and advanced settings

Most of **Settings** is a one-time job: your organisation details, branding, notifications and pipeline. This chapter covers the five tabs that go further: **Security**, **Developer**, **AI Autopilot**, **Candidate XP** and **White Label**. You'll use them to record your POPIA basics, connect other systems to Sebenza Hub, tune how AI behaves for your firm, shape what candidates experience, and send email under your own brand.

You don't need all five on day one. Read the section you need, set it, and come back when your agency grows.

## Where it lives

Open **Settings** in the side menu (Account): [https://www.sebenzahub.co.za/dashboard/recruiter/settings](https://www.sebenzahub.co.za/dashboard/recruiter/settings).

The tabs run along the top. The five in this chapter each have their own link:

| Tab | Link |
|-----|------|
| **Security** | [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=security](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=security) |
| **Developer** | [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=developer](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=developer) |
| **AI Autopilot** | [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=ai-autopilot](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=ai-autopilot) |
| **Candidate XP** | [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=candidate-exp](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=candidate-exp) |
| **White Label** | [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=white-label](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=white-label) |

Security, AI Autopilot, Candidate XP and White Label each end with a big **Save** button. Nothing you change on those tabs is kept until you click it. On the Developer tab, each key, webhook and signature saves when you finish its own form.

> [!screenshot] Screenshot needed: Settings tab strip
> **Screen:** /dashboard/recruiter/settings
> **Show:** The Settings header and the full tab strip (Organization, Branding, Team & Roles, Notifications, Integrations, Interview, Pipeline, Job Form, Approvals, Security, Developer, AI Autopilot, Candidate XP, Automations, White Label, Performance).
> **Highlight:** The Security, Developer, AI Autopilot, Candidate XP and White Label tabs.
> **Data:** demo data only

The other tabs have their own chapters: Organization, Branding, Notifications, Interview, Pipeline and Job Form in [[01 How-To Documents/recruiter/08-set-your-firms-defaults|Chapter 8 — Set your firm's defaults]], Integrations in [[01 How-To Documents/recruiter/09-connect-your-calendar-and-tools|Chapter 9 — Connect your calendar and tools]], Team & Roles in [[01 How-To Documents/recruiter/07-invite-your-team|Chapter 7 — Invite your team]], and Approvals in [[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]].

## 1. Security — your POPIA basics

The **Security** tab has two cards.

### POPIA Compliance

At the top is your **Compliance Score**, shown as a percentage and a bar. Each of the four items below adds 25%:

1. **POPIA Compliant** — a switch to declare your organisation as POPIA-compliant. Only turn it on once you really are.
2. **Employment Equity Data Capture** — a switch to collect EE data from candidates (race, gender, disability) with their consent.
3. **Data Retention Period** — choose **90 days**, **180 days**, **1 year**, **2 years**, **3 years** or **5 years**. The screen notes that candidate data older than this is flagged for deletion.
4. **Consent Text** — the consent wording shown to candidates when they apply. It must meet section 18 of POPIA, so write it in plain language and say what you collect, why, and who sees it.

Click **Save Security Settings** when you're done.

> [!screenshot] Screenshot needed: Security tab
> **Screen:** /dashboard/recruiter/settings?tab=security
> **Show:** The POPIA Compliance card with the Compliance Score bar, the POPIA Compliant and Employment Equity Data Capture switches, the Data Retention Period picker and the Consent Text box filled in, then the Data Export card with the Team Activity row and its CSV and JSON buttons.
> **Highlight:** The Compliance Score.
> **Data:** demo data only

### Data Export

The **Data Export** card downloads your **Team Activity** log: what each team member did on the platform, which serves as your POPIA record of processing. Click **CSV** or **JSON**.

Only an owner or admin can download it, because it lists every member's name, email, IP address and device. Everyone else sees "Only an owner or admin can download this. Ask an owner." This card only downloads the team activity log. For your everyday POPIA tasks (consent, data requests and retention), see [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]. For the full audit trail, see [[01 How-To Documents/recruiter/76-keep-your-popia-records|Chapter 76 — Keep your POPIA records]].

## 2. Developer — API keys, webhooks and email signatures

The **Developer** tab is where you link Sebenza Hub to your own systems, such as a CRM or a reporting tool. It has four cards.

### API Keys

An API key lets another system read your data. Only an owner or admin sees this card.

1. Click **Create Key**.
2. Type a **Key Name**, for example "Reporting sync".
3. Tick the **Scopes** the key needs: **read:jobs** and **read:applications**. Tick only what the other system really needs.
4. Click **Create Key**.
5. A yellow box shows the full key: "Copy your API key now - it won't be shown again!" Click the copy button and store the key somewhere safe, then click **Dismiss**.

> [!screenshot] Screenshot needed: Create API key
> **Screen:** /dashboard/recruiter/settings?tab=developer → **Create Key**
> **Show:** The Create API Key dialog with a Key Name typed in and the read:jobs and read:applications scopes ticked, and the Cancel and Create Key buttons.
> **Highlight:** The Scopes.
> **Data:** demo data only

Each key in the list shows its name, the first few characters, when it was last used (or "Never used") and whether it is active. The bin icon revokes a key **straight away**, with no second check, so only click it when you mean it.

### Webhooks

A webhook sends a message to your own server the moment something happens, so your other systems stay up to date without anyone copying data across. Everyone on the team can see the list; only an owner or admin can add or delete one.

1. Click **Add Webhook**.
2. Type a **Name** and the **Endpoint URL** your developer gives you.
3. Tick the **Events** to send. You can choose from: application.created, application.updated, application.stage_changed, candidate.created, candidate.updated, interview.scheduled, interview.completed, offer.created, offer.accepted, offer.declined, job.published and job.closed.
4. Click **Create Webhook**.
5. Copy the **signing secret** from the yellow box. It is shown once only. Your server uses it to check the X-Sebenza-Signature header, so it knows the message really came from Sebenza Hub.

Each webhook in the list shows its address, its events, whether the last delivery worked, whether it is active or paused, and a count of delivery failures if there were any. A rising failure count usually means the receiving server is down or the address has changed.

> [!screenshot] Screenshot needed: Add webhook
> **Screen:** /dashboard/recruiter/settings?tab=developer → **Add Webhook**
> **Show:** The Add Webhook dialog with a Name, an Endpoint URL on an example domain, and three events ticked (application.stage_changed, offer.accepted, job.published).
> **Highlight:** The Events list.
> **Data:** demo data only

### Email Signatures

Anyone on the team can add a signature for candidate emails.

1. Click **Add Signature**.
2. Type a **Signature Name** and the **Signature Content**. Use {name}, {title}, {company}, {phone} and {website}; they fill in for whoever sends the email.
3. Turn on **Set as default signature** if this should be the one your team uses.
4. Click **Create Signature**.

### Quick Start Guide

The last card shows two ready-made examples your developer can copy: one lists your jobs, the other lists the applications for one job. It also shows the limit: 1,000 requests an hour for each key.

## 3. AI Autopilot — how AI works for your firm

The **AI Autopilot** tab is where you set your firm's preferences for AI: how much it may do on its own, how it weighs candidates, and how it talks to people.

> [!screenshot] Screenshot needed: AI Autopilot tab
> **Screen:** /dashboard/recruiter/settings?tab=ai-autopilot
> **Show:** The AI Recruitment Autopilot card with the Autopilot Engine switch on and the three mode cards (Suggest Only selected), then the Candidate Scoring Engine card with its eight sliders and the "Current total: 100/100" note.
> **Highlight:** The mode cards and the current total.
> **Data:** demo data only

### Step 1 — Choose a mode

Turn on **Autopilot Engine**, the master switch for all AI automation. Three modes then appear:

| Mode | What the screen says |
|------|----------------------|
| **Suggest Only** | AI recommends actions, you approve |
| **Semi-Automatic** | AI acts on low-risk items, asks for high-risk |
| **Full Automatic** | AI handles everything within rules |

### Step 2 — Weigh what matters

The **Candidate Scoring Engine** has eight sliders, from 0 to 50 each: **Skills Match**, **Experience**, **Education**, **Location**, **Salary Fit**, **Culture Fit**, **Industry** and **Recency**. The weights should add up to about 100. The **Current total** next to the card description tells you where you are.

### Step 3 — Set the thresholds

**Auto-Screening Thresholds** has three switches. When you turn one on, a score box appears:

- **Auto-Shortlist** — move high-scoring candidates to the shortlist. Set the **Min score** (85% to start with).
- **Auto-Screen** — run AI screening on candidates above the threshold. Set the **Min score** (70% to start with).
- **Auto-Reject** — reject candidates below the threshold. Set the **Max score** (30% to start with).

A coloured bar underneath shows the bands: **Reject**, **Review**, **Screen** and **Shortlist**.

### Step 4 — Add knock-outs and skills

- **Knockout Criteria** are must-meet rules. Pick a field (Work Authorization, Years Experience, Education Level, Location, Language, Certification, Security Clearance, Driver's License or Notice Period), an operator (equals, not equal, greater than, less than) and a **Required value**, then click **Add**.
- **Must-Have Skills** and **Nice-to-Have Skills** take one skill at a time. Type it and press Enter, or click the plus button.

### Step 5 — Set the voice and fairness options

Under **AI Communication & Sourcing**, choose the **AI Tone** (Professional, Friendly & Warm, Casual, or Formal / Corporate) and the **AI Language** (English, Afrikaans, isiZulu or isiXhosa). Then set the switches: **Auto-respond to applications**, **Auto follow-up on stale candidates**, **AI-Powered Sourcing**, **Diversity-Focused Sourcing**, **Blind Screening Mode**, **Remove Photos**, **Anonymize Names** and **Hide Age Indicators**.

Click **Save AI Autopilot Configuration**.

The screening rules for one job are set on the job itself; see [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]. Rules that move cards on a job's board are in [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]], and hiding details during review is in [[01 How-To Documents/recruiter/40-use-blind-hiring|Chapter 40 — Use blind hiring]].

## 4. Candidate XP — what candidates experience

**Candidate XP** (candidate experience) controls what candidates see when they apply and how long they should wait at each stage.

### Application Form Design

Three switches: **Require Cover Letter**, **Require Video Introduction** and **Auto-acknowledge Applications** (send an immediate confirmation email). Auto-acknowledge is on by default. Every extra requirement costs you some applicants, so only ask for what you'll really read.

### Custom Application Questions

Add your own questions to the application form:

1. Type the question.
2. Pick a type: **Short Text**, **Long Text**, **Single Select**, **Multi Select**, **Yes / No**, **Number** or **File Upload**. For the two select types, type the options separated by commas.
3. Tick **Required** if every applicant must answer.
4. Click **Add Question**.

### Stage SLA Timers

These timers set the most days a candidate should sit in each stage. The days you choose here decide when a card counts as **over the SLA** on the Pipeline (the quick filter **Which cards are over the SLA?**) and in your applications inbox.

1. Leave **Enable SLA Warnings** on.
2. To have breaches sent to someone, turn on **Auto-Escalate SLA Breaches** and type the manager's email address.
3. Next to each pipeline stage, choose **No SLA**, **1 day**, **3 days**, **5 days**, **1 week**, **2 weeks** or **30 days**.

If you see "Configure pipeline stages first in the Pipeline tab", set up your stages first ([[01 How-To Documents/recruiter/08-set-your-firms-defaults|Chapter 8 — Set your firm's defaults]]).

> [!screenshot] Screenshot needed: Stage SLA timers
> **Screen:** /dashboard/recruiter/settings?tab=candidate-exp
> **Show:** The Stage SLA Timers card with Enable SLA Warnings on, Auto-Escalate SLA Breaches on with a demo manager email, and each pipeline stage with its coloured dot and a chosen number of days.
> **Highlight:** The days picker next to one stage.
> **Data:** demo data only

### Communication Templates

Four default messages: **Application Received**, **Rejection Message**, **Interview Invitation** and **Auto-Rejection (below threshold)**. Use {candidate_name}, {job_title} and {company_name}; they fill in for each candidate. For your full template library, see [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]].

### Candidate Portal & NPS

Six switches: **Enable Candidate Portal**, **Show Application Timeline**, **Show Estimated Timeline**, **Allow Application Withdrawal**, **Allow Interview Rescheduling** and **Enable NPS Surveys**.

Click **Save Candidate Experience Settings**.

## 5. White Label — your brand on the platform

**White Label** lets candidates and clients see your brand instead of Sebenza Hub's.

> [!screenshot] Screenshot needed: White Label tab
> **Screen:** /dashboard/recruiter/settings?tab=white-label
> **Show:** The White Label Configuration card with Enable White Labelling on, the Brand Identity card with a demo brand name, logo address and two colours, the Brand Preview strip, and the Email Branding card with a From Name and From Email and the preview line under them.
> **Highlight:** The Brand Preview and the email preview line.
> **Data:** demo data only

### Step 1 — Turn it on and set your brand

1. Turn on **Enable White Labelling**.
2. Under **Brand Identity**, type your **Brand Name** and the web address of your logo (**Logo URL**), and pick a **Primary Color** and **Secondary Color**. A **Brand Preview** strip appears once the switch is on and the name is filled in.

### Step 2 — Use your own domain (optional)

Under **Custom Domain**, type the domain you want, such as a careers address on your own website. Then ask whoever manages your domain to add a CNAME record pointing to cname.sebenzahub.co.za. The card shows the exact record to add.

### Step 3 — Set your email sender

Under **Email Branding**, type a **From Name** (for example "Talent Team at your agency") and a **From Email**. The line underneath shows how your emails will look. Until you fill these in, it shows "Sebenza Hub" and noreply@sebenzahub.co.za. Your From Name is the agency name candidates see on email from your team.

### Step 4 — Send from your own domain

The **Send From Your Own Domain** card makes candidate email come from your From Email, signed for your domain, instead of a sebenzahub.co.za address. This is available on the Growth plan and up. If your plan doesn't include it, the card says so and your other white-label settings keep working.

1. Type just the domain under **Your sending domain**, such as yourcompany.co.za (no http://, no email address).
2. Click **Add domain**.
3. A table lists the DNS records to add at your domain host, with **Purpose**, **Type**, **Name** and **Value**. Use the copy buttons so nothing is mistyped.
4. Once they're added, click **Re-check now**. DNS changes can take up to an hour to show.

The status shows **Waiting for DNS**, **Verified** or **Verification failed** (with the reason). Once verified, candidate email sends from your From address. Your **From Email** must be on exactly the domain you verified, or email keeps coming from the Sebenza Hub address. To stop, click **Remove**; sending falls back to the Sebenza Hub address.

> [!screenshot] Screenshot needed: Sending domain DNS records
> **Screen:** /dashboard/recruiter/settings?tab=white-label → **Send From Your Own Domain**
> **Show:** A demo domain with the amber **Waiting for DNS** chip, the table of DNS records (Purpose, Type, Name, Value, with copy buttons), and the Re-check now and Remove buttons. Below it, the reply-capture switch with its on text.
> **Highlight:** The copy buttons and **Re-check now**.
> **Data:** demo data only

### Step 5 — Choose where candidate replies go

Under the domain card is the switch **Capture candidate replies in the Unified Inbox**. It saves as soon as you flip it.

- **On:** a candidate's reply to your email shows in your Unified Inbox, and a copy still goes to your From Email or to the recruiter who wrote.
- **Off:** replies go straight to your From Email or the recruiter who wrote, and don't show in the Unified Inbox.

If replies aren't switched on for your organisation yet, the card tells you; your choice is kept and applies once it is. For working replies in the inbox, see [[01 How-To Documents/recruiter/58-use-your-inbox|Chapter 58 — Use your inbox]].

### Step 6 — Custom CSS (for your web person)

**Custom CSS** lets a designer restyle your candidate-facing pages. It only affects those pages. Leave it empty if you don't have a designer.

Click **Save White Label Settings**. (The sending domain and the reply switch save on their own, as described above.)

## Pro tips

- **Copy keys and secrets the moment you see them.** API keys and webhook signing secrets are shown once. If you lose one, revoke it and make a new one.
- **Give each system its own key**, named after that system. Then you can revoke one without breaking the others.
- **Start AI Autopilot on Suggest Only.** Move up only once you trust the results, and keep Auto-Reject off until you've checked a few weeks of scores by hand.
- **Set Stage SLA Timers before you rely on the Pipeline's SLA filter.** Short timers on early stages catch candidates before they go quiet.
- **Verify your sending domain before a big campaign.** Email from your own domain looks familiar to candidates and is less likely to be junked.

## Checklist

- [ ] You've set the four POPIA items on Security and saved them
- [ ] An owner or admin knows how to download the Team Activity log
- [ ] Any API key you made is named, has only the scopes it needs, and is stored safely
- [ ] Any webhook's signing secret is with your developer
- [ ] Your team has a default email signature
- [ ] You've chosen an AI Autopilot mode and saved your scoring weights
- [ ] Each pipeline stage has a Stage SLA Timer
- [ ] Your From Name and From Email are set, and your sending domain is verified (Growth plan and up)
- [ ] You've chosen whether candidate replies land in the Unified Inbox

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | POPIA Compliance (score, switches, retention, consent text) | Settings → Security |
| 2 | Team Activity export | Settings → Security → Data Export |
| 3 | API Keys | Settings → Developer |
| 4 | Webhooks | Settings → Developer |
| 5 | Email Signatures | Settings → Developer |
| 6 | Autopilot mode, scoring weights, thresholds, knock-outs, skills, tone | Settings → AI Autopilot |
| 7 | Application form, custom questions, communication templates, portal and NPS | Settings → Candidate XP |
| 8 | Stage SLA Timers | Settings → Candidate XP |
| 9 | Brand identity, custom domain, email branding, custom CSS | Settings → White Label |
| 10 | Send from your own domain, reply capture | Settings → White Label → Send From Your Own Domain |

## Next chapter

[[01 How-To Documents/recruiter/87-use-sebenza-hub-on-your-phone|Chapter 87 — Use Sebenza Hub on your phone]]

## References

- [[01 How-To Documents/recruiter/07-invite-your-team|Chapter 7 — Invite your team]]
- [[01 How-To Documents/recruiter/08-set-your-firms-defaults|Chapter 8 — Set your firm's defaults]]
- [[01 How-To Documents/recruiter/09-connect-your-calendar-and-tools|Chapter 9 — Connect your calendar and tools]]
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/21-set-up-and-run-approvals|Chapter 21 — Set up and run approvals]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/40-use-blind-hiring|Chapter 40 — Use blind hiring]]
- [[01 How-To Documents/recruiter/58-use-your-inbox|Chapter 58 — Use your inbox]]
- [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]]
- [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]
- [[01 How-To Documents/recruiter/76-keep-your-popia-records|Chapter 76 — Keep your POPIA records]]
- [[01 How-To Documents/recruiter/85-manage-your-billing|Chapter 85 — Manage your billing]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
