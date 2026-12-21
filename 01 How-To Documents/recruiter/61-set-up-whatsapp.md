---
title: "Chapter 61 — Set up WhatsApp"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, whatsapp, popia, consent, linda, whatsapp-templates]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 61
dashboard-path: /dashboard/recruiter/whatsapp-bot
---

# Chapter 61 — Set up WhatsApp

In South Africa, WhatsApp is where candidates are. Many answer a WhatsApp in minutes and an email in days, if at all. Before you chat or send anything, set WhatsApp up properly. In this chapter you learn the rules, connect your agency's own number, choose who answers it, prepare your message templates, and check your consent records on the **Compliance** tab.

## Where it lives

Open **WhatsApp** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/whatsapp-bot](https://www.sebenzahub.co.za/dashboard/recruiter/whatsapp-bot).

Everything WhatsApp is on this one page. Old links to WhatsApp Apply and WhatsApp Campaigns open the right tab here.

| Tab | What it's for |
|---|---|
| **Today** | What needs you today |
| **Conversations** | Every WhatsApp conversation with your number |
| **Outbound** | Broadcasts and campaigns |
| **Apply & QR** | Apply links and QR codes for your jobs |
| **Templates** | Your WhatsApp templates and drafts |
| **Automation** | Quick replies, auto-replies, keyword flows and answers |
| **Mind Map** | How the bot's answers fit together |
| **Insights** | Cost this month, and what your conversations show |
| **Results** | How people move from greeting to applying |
| **Compliance** | Consent and opt-outs |
| **Setup** | Connect your number and set how the bot answers |

This chapter uses **Setup**, **Templates** and **Compliance**. Chatting and sending are in [[01 How-To Documents/recruiter/62-chat-and-send-broadcasts-on-whatsapp|Chapter 62 — Chat and send broadcasts on WhatsApp]].

A few WhatsApp jobs are still on the older WhatsApp page. A note at the top of this page lists them, with an **Open the old WhatsApp page** link.

![[r-ch24-whatsapp-command-center.png]]

> [!screenshot] Screenshot needed: WhatsApp page and tabs (r-ch24-whatsapp-command-center.png)
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Today**
> **Show:** The WhatsApp page header with **New broadcast** and **Send a message**, the note with the **Open the old WhatsApp page** link, and the full tab strip (Today, Conversations, Outbound, Apply & QR, Templates, Automation, Mind Map, Insights, Results, Compliance, Setup).
> **Highlight:** The tab strip.
> **Data:** demo data only

## Before anything else: the rules

WhatsApp for business is not the same as WhatsApp on your phone. It has rules, and the page follows them:

- **The 24-hour window.** Once someone writes to you, you can reply freely for 24 hours. After that, you can only send an **approved template**.
- **Consent.** You need a person's agreement before you send them marketing messages, such as job alerts. POPIA requires it. When **Linda**, the Sebenza Hub assistant, answers your number, she asks for POPIA consent at the start of a chat (**I Agree** or **No Thanks**). In a conversation you can also send **Ask for consent**, which reads like this: "Hi Thandi, may Acme Recruitment send you job alerts and updates on WhatsApp? Reply YES to agree or STOP to end them."
- **STOP.** Anyone who replies STOP, or whose number is blocked, gets nothing more from you. A number you haven't asked for consent can get a utility template (like an interview reminder) only. Marketing needs an opt-in.
- **Template messages cost money.** **Insights** shows what you've spent this month.

> ⚠️ **The biggest WhatsApp risk is messaging without consent.** An unsolicited "we have a role for you" WhatsApp breaks POPIA and WhatsApp's own rules, and can get your number blocked.

For your wider POPIA duties, see [[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]].

## Step 1 — Connect your number

Until your own number is connected, this page sends nothing and you can't make apply links. The **Your number** card on **Setup** says "No number of your own is connected" until you do.

1. Open the **Setup** tab and click **Connect your number**.
2. Choose **How** to connect:
   - **Embedded Signup** — Meta's own pop-up, so you never handle a token. Start it with the **Connect with Facebook** button on the Setup tab.
   - **Manual credentials** — paste your **Phone number id**, your **WABA id** and a **Permanent token** from Meta, then click **Connect**.
3. When you first connect, choose **Who answers** (see Step 2).
4. Meta then checks the number. The **Your number** card shows whether it's verified. If Meta hasn't verified it yet, click **Verify again** later.

Your token is kept encrypted and never shown again. If your number's access expires, the card asks you to **Reconnect your number** by signing in to Meta again.

To stop using the number, click **Disconnect** and type DISCONNECT to confirm. Messages to that number then go to Sebenza's inbox instead of this page, and this page sends nothing until you connect a number again. Conversations already here stay yours.

> [!screenshot] Screenshot needed: Connect your number
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Setup** → **Connect your number**
> **Show:** The Connect your number form with the **How** choice (Embedded Signup or Manual credentials), the Phone number id, WABA id and Permanent token fields, and the **Who answers** choice (Inbox or Linda).
> **Highlight:** The **Who answers** choice.
> **Data:** demo data only

## Step 2 — Choose who answers

When you first connect, choose **Who answers**:

- **Inbox** (the default) — your team answers every message and Linda stays silent.
- **Linda** — Linda answers first, in six languages, and hands over to your team when a chat escalates.

The **Who answers** card on Setup shows which one is on. Linda's greeting, after-hours message, hours and languages are one Sebenza setting, shown read-only on the **Linda's words** card.

The rest of the Setup tab shows **Number health** (Meta lowers a number's rating when people block or report it, so only message people who opted in), **Your team**, **Opening hours**, **Your notifications** and **Your plan**, which shows what your plan meters for WhatsApp.

> [!screenshot] Screenshot needed: Setup tab cards
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Setup**
> **Show:** The Setup tab with a connected demo number: the **Your number** card (verified), **Number health**, **Who answers** and **Your plan** cards.
> **Highlight:** The **Who answers** card.
> **Data:** demo data only

## Step 3 — Prepare your templates

Outside the 24-hour window, and for every broadcast, you can only send an approved template. Templates belong to your own WhatsApp number, and Meta reviews each one.

Open the **Templates** tab. It lists your number's templates with Meta's status, under **Your templates**, **Sendable now**, **In review** and **Rejected**, and a **Languages** card shows which languages each template exists in. A person who chose a language with no template of that name gets the English one.

To get your words ready, click **New draft**:

1. Give it a **Name** in lowercase with underscores, such as `interview_reminder`.
2. Pick the **Category**: **Utility** for things like interview reminders and application updates, **Marketing** for job alerts and promotions.
3. Pick the **Language** and write the **Words**. Use `{{1}}` where the person's first name goes.
4. Click **Save the draft**.

A draft keeps the words here. It is not a Meta template and sends nothing.

> [!screenshot] Screenshot needed: WhatsApp templates and drafts
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Templates**
> **Show:** The Templates tab with its status segments (Your templates, Sendable now, In review, Rejected), a demo draft in the list, and the **New draft** form with Name, Category, Language and Words.
> **Highlight:** The **New draft** button.
> **Data:** demo data only

## Step 4 — Check your compliance

Open the **Compliance** tab. It shows what an auditor would look for:

- **In place** — your consent rule (free text only inside the 24-hour window, utility templates only for people never asked, marketing only with an opt-in), STOP replies and blocked numbers.
- **Missing** — the parts of a full record that still need work.
- **Who replied STOP, and when** — every person who opted out, with the day they replied. Nothing is sent to them. Click **Open the conversation** to see the chat.
- **Numbers using your name** — a scam watch for numbers pretending to be your agency.
- **Proof of consent** — what each opt-in can show.

Check it every month. Fewer STOP replies is better.

> [!screenshot] Screenshot needed: WhatsApp Compliance
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Compliance**
> **Show:** The Compliance tab with the **In place** and **Missing** groups and the **Who replied STOP, and when** card with a couple of demo entries.
> **Highlight:** The **Who replied STOP, and when** card.
> **Data:** demo data only

## Plans

WhatsApp send is on Starter. WhatsApp campaigns, the WhatsApp chatbot and WhatsApp Apply need Growth or above. See [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]].

## Writing for WhatsApp

### Timing

- **Tuesday to Thursday, 10:00 to 16:00** gets the best replies.
- **Avoid weekends.**
- **Never after 19:00 or before 08:00.**

### Tone

WhatsApp is informal. Don't write "Dear Sir/Madam". Write like this:

> "Hi Thandi, quick one. We've just opened a senior Postgres role at a fintech in Sandton, R900 000 to R1.1m, hybrid. It sounds like a fit for what you mentioned last time. Keen for a 10-minute call this week?"

Not like this:

> "Dear Thandi, we trust this message finds you well. We are pleased to inform you of an exciting career opportunity..."

The first gets replies. The second gets blocked.

### Length

Three or four sentences. If you need more, send the headline and offer a call.

### Make it personal

Mention something specific about the person: where you met, what they said last time, the skill that fits.

## Pro tips

- **Get your key templates approved early.** Approval can take a day or two.
- **Start with utility templates.** An interview reminder or application update can go to someone you haven't asked for consent yet, though never to anyone who replied STOP. Marketing needs an opt-in.
- **Start senior candidates on email or a call.** Move to WhatsApp after first contact.
- **Check consent regularly.** People change their minds.

## Checklist

- [ ] Your agency's WhatsApp number is connected and verified
- [ ] You've chosen Inbox or Linda to answer first
- [ ] You know the 24-hour window rule
- [ ] You never message without consent
- [ ] You've drafted your key templates (interview reminder, application update)
- [ ] You've looked at the Compliance tab
- [ ] You keep messages short and personal

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Connect your number | WhatsApp → Setup |
| 2 | Who answers: Inbox or Linda | WhatsApp → Setup |
| 3 | Number health and plan limits | WhatsApp → Setup |
| 4 | Templates and drafts | WhatsApp → Templates |
| 5 | Consent, STOP and scam watch | WhatsApp → Compliance |

## Next chapter

[[01 How-To Documents/recruiter/62-chat-and-send-broadcasts-on-whatsapp|Chapter 62 — Chat and send broadcasts on WhatsApp]]

## References

- [[02-concepts/whatsapp-integration]] — How WhatsApp works on Sebenza Hub
- [[02-concepts/compliance]] — POPIA consent for messaging
- [[01 How-To Documents/recruiter/58-use-your-inbox|Chapter 58 — Use your inbox]]
- [[01 How-To Documents/recruiter/62-chat-and-send-broadcasts-on-whatsapp|Chapter 62 — Chat and send broadcasts on WhatsApp]]
- [[01 How-To Documents/recruiter/63-take-applications-by-whatsapp-and-qr-code|Chapter 63 — Take applications by WhatsApp and QR code]]
- [[01 How-To Documents/recruiter/64-automate-whatsapp-and-read-the-results|Chapter 64 — Automate WhatsApp and read the results]]
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
