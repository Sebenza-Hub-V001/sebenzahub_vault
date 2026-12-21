---
title: "Chapter 65 — Set up your chatbot"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, chatbot, knowledge-base, chatbot-flows, proactive-triggers, widget, embed]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 65
dashboard-path: /dashboard/recruiter/chatbot
---

# Chapter 65 — Set up your chatbot

Your chatbot answers candidates on your website or career site at any hour: "Is this role remote?", "How long does the process take?", "How do I apply?". In this chapter you fill its knowledge base, shape its paths and triggers, give it your agency's look, and put it on your site.

## Where it lives

Open **Chatbot** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/chatbot](https://www.sebenzahub.co.za/dashboard/recruiter/chatbot). The page is headed **Chatbot Command Center**.

A row of counters sits at the top: Total Chats, Active, Resolved, Closed, Last 24h, Resolution %, KB Articles and Satisfaction. Below it is the tab strip. This chapter uses five of the tabs:

| Tab | What you set up |
|---|---|
| **Knowledge Base** | The questions and answers the chatbot gives |
| **Flows** | Guided paths for common visitor journeys |
| **Triggers** | When the chat opens by itself with a message |
| **Widget Config** | The chatbot's name, words, colour and behaviour |
| **Embed & Deploy** | Where the chatbot appears: your site, a QR code, a link |

Running the chatbot day to day (Live Takeover, Handoff Rules, the Simulator, the Screening Bot and Analytics) is in Chapter 66.

> [!screenshot] Screenshot needed: Chatbot Command Center
> **Screen:** /dashboard/recruiter/chatbot
> **Show:** The Chatbot Command Center header, the row of eight counters, and the full tab strip with Knowledge Base selected.
> **Highlight:** The tab strip.
> **Data:** demo data only

### What the chatbot does well

- **Always on.** Candidates browse at midnight.
- **Common questions at scale.** "Is this remote?" "How long does the process take?"
- **Guiding applications.**
- **Handing over** to a person when the question gets specific.

### What it shouldn't do

- **Sell a specific role.** That's a human conversation.
- **Negotiate offers.** Never.
- **Handle sensitive topics**, such as discrimination or accommodation requests. Hand those to a person straight away.

## Step 1 — Fill the knowledge base

The knowledge base is the heart of the chatbot. On your site, it answers visitors from these entries.

1. Open **Knowledge Base** and click **Add Entry**.
2. Pick a **Category**, such as General, Company Info, Benefits & Culture, Application Process, Salary & Compensation, Interview Process or Remote Work.
3. Type the **Question**, as a candidate would ask it.
4. Under **Alternative Questions (one per line)**, add other ways people ask the same thing.
5. Write the **Answer** the chatbot should give. Keep it short and friendly.
6. Pick the **Language**: English, Afrikaans, isiZulu, isiXhosa, Sesotho or Setswana.
7. Optionally set an **Intent**, a **Priority**, a **Confidence %** and **Tags**.
8. Click **Create Entry**.

Each entry shows how many **hits** it has had, so you can see which questions come up most. Use the pencil to edit an entry and the bin to delete it.

Start with 10 to 15 entries covering the questions your team answers every week.

> [!screenshot] Screenshot needed: Add Knowledge Base Entry
> **Screen:** /dashboard/recruiter/chatbot → **Knowledge Base** → **Add Entry**
> **Show:** The Add Knowledge Base Entry dialog with Category, Question, Alternative Questions, Answer, Language and Tags filled with a demo question about remote work.
> **Highlight:** The **Alternative Questions** box.
> **Data:** demo data only

## Step 2 — Add flows for the main journeys

**Flows** are guided conversation paths for common visitor journeys, such as applying, browsing jobs, checking an application or talking to a recruiter.

The six cards at the top of the tab show the building blocks a flow uses: **Welcome Message**, **Ask Question**, **Condition**, **Action**, **Human Handoff** and **Delay**.

1. Click **Create Flow**.
2. Give it a **Flow Name** (such as "Job Application Helper") and a **Description**.
3. Set what starts it: a **Trigger Keyword** (such as `apply`), a **Trigger Intent** or a **Trigger Page** (such as `/careers/*`).
4. Click **Create Flow**.

Each flow card shows **Active** or **Draft**, its version, its trigger, and how many nodes, uses and completions it has. Use the switch to turn a flow on or off.

> [!screenshot] Screenshot needed: Chatbot Flows tab
> **Screen:** /dashboard/recruiter/chatbot → **Flows**
> **Show:** The Conversation Flows header with **Create Flow**, the six building-block cards, and two demo flow cards (one Active, one Draft) with their trigger keyword and switch.
> **Highlight:** The **Create Flow** button.
> **Data:** demo data only

## Step 3 — Set proactive triggers

**Triggers** open the chat by itself with a message, based on what a visitor does.

1. Open **Triggers** and click **Add Trigger**.
2. Give it a **Trigger Name**, such as "Exit intent on jobs page".
3. Pick the **Trigger Type**: **Time on Page**, **Scroll Depth**, **Exit Intent**, **Page Visit** or **Return Visitor**.
4. Write the **Message to display**, such as "Looking for a job? Let me help you find the right role!"
5. Set the **Priority**, **Max per Visitor** and **Cooldown (min)**, so the same person isn't interrupted again and again.
6. List the **Target Pages** (comma-separated, `*` for all).
7. Click **Create Trigger**.

One or two triggers are enough. Too many feel pushy.

## Step 4 — Give it your agency's look

Open **Widget Config**. The page is headed **Widget Appearance & Configuration**, with a **Widget Preview** on the right.

**General Settings**

- **Widget Title** and **Bot Name** — what visitors see at the top of the chat.
- **Welcome Message** — the first thing the chatbot says.
- **Offline Message** — what it says when you're not available.
- **Bot Personality** — Professional, Friendly & Casual, Formal, Empathetic or Enthusiastic.
- **Default Language** — English, Afrikaans, isiZulu or isiXhosa.

**Appearance**

- **Primary Color** — use your brand colour.
- **Position** — Bottom Right or Bottom Left.

**Behavior**

- **Chatbot Active** — turns the chatbot on or off on your site.
- **Show on Mobile** — shows it on phones too.
- **Require Email Before Chat** — asks for an email first.
- **Auto-Open Delay** — opens the chat after a number of seconds. Leave it empty to turn it off.

Click **Save Configuration** when you're done.

Make it sound like your agency, not a generic help-desk bot.

> [!screenshot] Screenshot needed: Chatbot Widget Config
> **Screen:** /dashboard/recruiter/chatbot → **Widget Config**
> **Show:** The General Settings card with Widget Title, Bot Name, Welcome Message, Offline Message, **Bot Personality** and **Default Language**, the Appearance and Behavior cards, and the Widget Preview, with the full tab strip visible above.
> **Highlight:** The Bot Personality and Default Language fields, and the **Save Configuration** button.
> **Data:** demo data only

## Step 5 — Put it on your site

Open **Embed & Deploy**. Each "channel" is one place the chatbot lives.

1. Click **New Channel**.
2. Give it a **Channel Name**, such as "Career page widget".
3. Pick the **Channel Type**: **Website Widget**, **Job Listing**, **Career Fair QR**, **Social Media Link**, **Email Signature**, **Landing Page** or **iFrame Embed**.
4. Optionally add a **Custom Welcome Message** and a **Campaign Source** (such as `linkedin_campaign_q1`) so you can tell your channels apart.
5. Click **Create Channel**.

On the channel's card:

- **Copy Code** copies the snippet to paste into your website. Your web person adds it once.
- **Copy URL** copies a link to a full-page chat. Use it in a job ad, an email signature, a social post or behind a QR code at a careers fair.

> [!screenshot] Screenshot needed: Embed & Deploy channels
> **Screen:** /dashboard/recruiter/chatbot → **Embed & Deploy**
> **Show:** The Multi-Channel Embed & Deploy header with **New Channel**, and two demo channel cards (a Website Widget and a Career Fair QR) with their **Copy URL** and **Copy Code** buttons and the start of the embed code.
> **Highlight:** The **Copy Code** button.
> **Data:** demo data only

Test the chatbot in the **Simulator** before you share it widely (Chapter 66).

## Plans

The website FAQ chatbot is on Growth and above.

## Pro tips

- **Write answers the way you'd say them.** Short sentences, no jargon.
- **Add the odd ways people ask.** "Wfh?", "work from home" and "remote" are the same question.
- **Check the hits.** An entry with no hits after a month may need better wording, or may not be needed.
- **Keep sensitive topics out of the knowledge base.** Hand those to a person (Chapter 66).

## Checklist

- [ ] Your knowledge base has at least 10 entries, with alternative questions
- [ ] You've created a flow for the main journey (such as applying)
- [ ] You've set no more than one or two proactive triggers
- [ ] Your widget has your bot name, welcome message and brand colour
- [ ] You've saved the configuration and switched **Chatbot Active** on
- [ ] Your chatbot is on your site or shared by link through Embed & Deploy

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Questions and answers | Chatbot → Knowledge Base |
| 2 | Conversation flows | Chatbot → Flows |
| 3 | Proactive triggers | Chatbot → Triggers |
| 4 | Name, words, colour and behaviour | Chatbot → Widget Config |
| 5 | Website snippet, links and QR channels | Chatbot → Embed & Deploy |

## Next chapter

[[01 How-To Documents/recruiter/66-run-and-improve-your-chatbot|Chapter 66 — Run and improve your chatbot]]

## References

- [[02-concepts/ai-features]] — Chatbot and AI drafting
- [[01 How-To Documents/recruiter/66-run-and-improve-your-chatbot|Chapter 66 — Run and improve your chatbot]]
- [[01 How-To Documents/recruiter/81-build-your-career-site|Chapter 81 — Build your career site]]
- [[01 How-To Documents/recruiter/64-automate-whatsapp-and-read-the-results|Chapter 64 — Automate WhatsApp and read the results]]
