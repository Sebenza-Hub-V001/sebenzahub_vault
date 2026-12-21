---
title: "Chapter 64 — Automate WhatsApp and read the results"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, whatsapp, automation, quick-replies, auto-replies, keyword-flows, insights, results]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 64
dashboard-path: /dashboard/recruiter/whatsapp-bot
---

# Chapter 64 — Automate WhatsApp and read the results

Once your number is connected and chats are flowing, two jobs remain: let the simple answers go out by themselves, and check what WhatsApp is really bringing you. This chapter covers the four WhatsApp tabs that do that: **Automation**, **Mind Map**, **Insights** and **Results**.

## Where it lives

Open **WhatsApp** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/whatsapp-bot](https://www.sebenzahub.co.za/dashboard/recruiter/whatsapp-bot). The four tabs sit in the tab strip after **Templates**:

| Tab | What it answers |
|---|---|
| **Automation** | What answers by itself on your number, and is any of it broken? |
| **Mind Map** | Where do candidates go quiet in Linda's path? |
| **Insights** | How many people write, when, in what language, and what it costs |
| **Results** | What did WhatsApp bring you: conversations, then applications |

Each tab opens with a short summary line at the top, so you can see the main point before reading the detail.

## 1. Automation: let the simple answers go out by themselves

**Automation** holds everything that answers on your number without a person typing. There are five kinds:

| Kind | What it does |
|---|---|
| **Quick reply** | A saved message your team sends with one tap in a conversation |
| **Auto-reply** | Answers a message that has certain words, or anyone writing for the first time |
| **Keyword flow** | Starts when the whole message is one word, then asks questions in order |
| **Answer** | Teaches the bot a question and the answer to give |
| **A/B test** | Two versions of one message, saved as a draft |

The list shows your agency's own rows first, then **Sebenza's** rows. Sebenza's run on every number. You can read them, but only Sebenza changes them.

Each row shows its kind, its state and how often it has been used:

- **Running** — on and being used.
- **Quiet** — on, but nothing has used it yet.
- **Cannot fire** — something is wrong, such as an auto-reply with no words to match. The summary at the top names it and offers to switch it off.
- **Draft** and **Off** — not answering.

Use the **Kind** and **State** filters, or the search box, to find a row. **Compact** shows a tighter list.

> [!screenshot] Screenshot needed: WhatsApp Automation tab
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Automation**
> **Show:** The summary line, the Kind and State filters, the buttons (Try it, New quick reply, New auto-reply, New answer, New keyword flow, New A/B test), and a list with your agency's own rows above Sebenza's, showing Running, Quiet and Off chips.
> **Highlight:** The row of New buttons and one state chip.
> **Data:** demo data only

### Add a quick reply

1. Click **New quick reply**.
2. Give it a **Name** ("Interview directions" beats "Reply 3").
3. Write the **Message** and pick a **Group**: General, Jobs, Documents or Follow-up.
4. Click **Add the quick reply**. Your team can now send it from any conversation (Chapter 62).

### Add an auto-reply

1. Click **New auto-reply**.
2. Give it a **Name**.
3. Under **When**, pick **A message has these words** or **Someone writes for the first time**.
4. For words, type them in **Words**, separated by commas, such as `hours, open, closing time`.
5. Set the **Priority**. Higher is checked first.
6. Under **Then**, pick what happens:
   - **A message** — the bot replies with the text you write.
   - **Hand to a recruiter** — the chat goes to your team, with a reason you write.
   - **Tag the chat** — the chat gets a tag you name.
7. Click **Add the auto-reply**. It applies to the next matching message.

Only the first auto-reply that matches acts, so keep your words specific.

> [!screenshot] Screenshot needed: New auto-reply form
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Automation** → **New auto-reply**
> **Show:** The form with Name, When set to "A message has these words", Priority, Words filled with a few demo words, Then set to "A message", and the reply text.
> **Highlight:** The **When** and **Then** fields.
> **Data:** demo data only

### Teach the bot an answer

1. Click **New answer**.
2. Type the **Question**, and other ways people ask it under **Also asked as** (separated by commas).
3. Write the **Answer**.
4. Pick the **Language** (English, isiZulu, isiXhosa, Afrikaans, Sesotho or Setswana) and a **Category** (FAQ, Safety or Jobs).
5. Click **Add the answer**. The bot uses it on the next matching question.

### Start a keyword flow

1. Click **New keyword flow**.
2. Give it a **Name**, and type **The word** that starts it. The whole message must be that word, not a word inside a longer message.
3. Click **Create the draft**.

A new flow is a draft with no steps. It only runs once it has steps and is switched on. Open a flow to see its **Steps**, its **Runs**, and what it sends first.

### Try it before it goes live

Click **Try it** to test your rules safely. Pick who is writing (for example, someone writing for the first time), type what a candidate would write, and click **Try it**. The panel shows what was checked, in order: auto-replies first, then keyword flows, then answers. Nothing is sent.

> [!screenshot] Screenshot needed: Try it panel
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Automation** → **Try it**
> **Show:** The Try it panel with "What a candidate writes" filled with a demo question, and the "What was checked, in order" list showing Auto-replies, Keyword flows and Answers.
> **Highlight:** The "What was checked, in order" list.
> **Data:** demo data only

### Change or remove a row

Each of your own rows has one main button: **Switch on** or **Switch off** for an auto-reply or a keyword flow, and **Edit** for a quick reply or an answer. **Delete** removes it. Messages already sent are not touched.

## 2. Mind Map: where candidates go quiet

**Mind Map** is for agencies whose number is answered by **Linda**, the Sebenza Hub assistant. It reads her path step by step: where candidates go quiet, against your own usual step.

What you see depends on how your number is set up:

- **No number of your own connected** — the tab says there is no path to map, because Linda answers on Sebenza's own number. Click **Open Setup** to connect yours (Chapter 61).
- **Your number is in Inbox mode** — every message waits on your team, so there is no step where Linda loses people. Click **Open Setup** if you want Linda to answer first.
- **Linda answers on your number** — the tab shows two cards: **Linda's path · 7 days** and **Where they drop, by language**. The tab's summary line tells you whether the step-by-step path can be shown for your number yet.

A language with fewer than 20 conversations is not read on its own.

> [!screenshot] Screenshot needed: Mind Map tab
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Mind Map**
> **Show:** The Mind Map summary line for a number in Inbox mode, with the **Open Setup** button.
> **Highlight:** The **Open Setup** button.
> **Data:** demo data only

## 3. Insights: volume, timing, language and cost

**Insights** works everything out from your own conversations only, never other agencies'. Any figure built on fewer than 20 people says **too few to read** instead of guessing.

The cards, in order:

| Card | What it shows |
|---|---|
| **Volume · 30 days** | New conversations per day, a usual day, this week against last week, how many opted out and how many were handed to your team |
| **Delivery · 30 days** | For your broadcasts: sent, accepted by Meta, failed, and why they failed |
| **From a first message to an application · 30 days** | Wrote to you → Wrote more than once → Applied through a link or a chat, and the steepest drop |
| **Send times · when they write · 30 days** | The busiest hour people write in |
| **Who writes, and in what language** | Conversations per language, from the language the person chose |
| **CSAT & NPS · 30 days** | Your surveys: sent, answered, star ratings and NPS, with a link to each answer's conversation |
| **Cost this month** | Template messages in broadcasts this month, campaign sends, and what a message costs on your number |

On the funnel card, **Where they go quiet — Mind Map** takes you to the Mind Map tab.

### Reading the cost card

- A reply inside the 24-hour window is a service message. Your number's first 1 000 a month are free, then they're billed at the utility rate.
- A template is never free. Marketing and utility templates are both billed by Meta.
- The template count includes messages Meta accepted from your broadcasts this month. A template sent one by one from a conversation isn't included.

> [!screenshot] Screenshot needed: Insights tab
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Insights**
> **Show:** The Volume and Delivery cards side by side, then the funnel card (Wrote to you, Wrote more than once, Applied through a link or a chat) with the **Where they go quiet — Mind Map** button.
> **Highlight:** The funnel card.
> **Data:** demo data only

## 4. Results: what WhatsApp brought you

**Results** counts what WhatsApp brought you, one step at a time:

1. **Conversations** — the conversations your agency holds on WhatsApp today.
2. **Applications** — the applications that came through your apply links. Each link records its job.
3. **Interviews**, **Placements** and **Fees** — listed as the next steps, but not counted here yet. An application doesn't record that it came from WhatsApp, so these aren't guessed.

### By link

The **By link** card lists each apply link with **Wrote → applied**, the rate, and how it compares with your own median:

- A link with fewer than 20 people who wrote shows **Too few chats to read**.
- Your median needs 3 links with 20 people who wrote each. Until then, each link shows **No median yet** and only its own rate.
- Once you have a median, a link shows **In line**, or how many points above or below it is.

Use it to spot your strongest apply links and copy what works, such as the language, the job or where you placed the QR code (Chapter 63).

The **Outcomes** card lists how a conversation can end (Booked, Applied, Answered, Not now, Wrong number, Spam or scam), recorded by a person when they close it.

> [!screenshot] Screenshot needed: Results tab
> **Screen:** /dashboard/recruiter/whatsapp-bot → **Results**
> **Show:** The summary line, the numbered steps (Conversations and Applications with figures, then Interviews, Placements and Fees), and the By link table with a few demo apply links.
> **Highlight:** The By link table's "Against your median" column.
> **Data:** demo data only

## Pro tips

- **Start with quick replies.** They save time on day one and never send without a person.
- **Keep auto-reply words narrow.** "Salary" catches more than you expect. Use **Try it** first.
- **Check Automation for "Cannot fire" each week.** A broken rule looks like silence to a candidate.
- **Read Results by link, not in total.** One weak QR code can hide behind a strong one.

## Checklist

- [ ] You've added at least three quick replies for your team
- [ ] You've built one auto-reply and tested it with **Try it**
- [ ] You've taught the bot at least one answer
- [ ] Nothing of yours on Automation shows **Cannot fire**
- [ ] You've checked the Insights cost card this month
- [ ] You've compared your apply links on Results

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Quick replies, auto-replies, answers, keyword flows | WhatsApp → Automation |
| 2 | Try it (a dry run, nothing sent) | WhatsApp → Automation → Try it |
| 3 | Linda's path | WhatsApp → Mind Map |
| 4 | Volume, delivery, funnel, send times, languages, surveys, cost | WhatsApp → Insights |
| 5 | Conversations, applications and apply links compared | WhatsApp → Results |

## Next chapter

[[01 How-To Documents/recruiter/65-set-up-your-chatbot|Chapter 65 — Set up your chatbot]]

## References

- [[02-concepts/whatsapp-integration]] — How WhatsApp works on Sebenza Hub
- [[02-concepts/compliance]] — POPIA consent for messaging
- [[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]]
- [[01 How-To Documents/recruiter/62-chat-and-send-broadcasts-on-whatsapp|Chapter 62 — Chat and send broadcasts on WhatsApp]]
- [[01 How-To Documents/recruiter/63-take-applications-by-whatsapp-and-qr-code|Chapter 63 — Take applications by WhatsApp and QR code]]
- [[01 How-To Documents/recruiter/67-automate-your-daily-tasks|Chapter 67 — Automate your daily tasks]]
