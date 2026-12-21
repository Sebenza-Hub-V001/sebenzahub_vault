---
title: "Chapter 66 — Run and improve your chatbot"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, chatbot, live-takeover, handoff-rules, simulator, screening-bot, chatbot-analytics]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 66
dashboard-path: /dashboard/recruiter/chatbot
---

# Chapter 66 — Run and improve your chatbot

Chapter 65 set the chatbot up. This chapter is about living with it: testing it before visitors do, stepping into a chat when a person is needed, setting the rules for handing over, reading how it's doing, and using the **Screening Bot** to screen candidates in a short conversation.

## Where it lives

Open **Chatbot** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/chatbot](https://www.sebenzahub.co.za/dashboard/recruiter/chatbot). The page is headed **Chatbot Command Center**.

| Tab | What you do there |
|---|---|
| **Simulator** | Test the chatbot as different kinds of visitor |
| **Conversations** | Read every chat from your site |
| **Live Takeover** | Step into an active chat |
| **Canned Responses** | Saved replies for when you take over |
| **Handoff Rules** | When the chat should go to a person |
| **AI Training** | Review and correct the chatbot's answers |
| **Analytics** | How many chats, how many resolved, how satisfied |
| **Screening Bot** | Screen candidates in a short conversation |

## Step 1 — Test it in the Simulator

Always test before you share the chatbot. The Simulator answers the same way the chatbot on your site does, and no real visitors are affected.

1. Open **Simulator**.
2. Under **Choose a test persona**, pick a visitor: **General Visitor**, **Frustrated Candidate**, **Eager Applicant**, **Culture Researcher**, **Salary Seeker** or **Tech Candidate**.
3. Click **Start Simulation**.
4. Type as the visitor, or click one of the **Quick Test Messages**.
5. Watch the **Session Analysis**: Messages, KB Matches, Flows Triggered and Issues Found.
6. Use **Rate This Session** to note how it went, then click **End Session**.

If a question gets no good answer, add it to the **Knowledge Base** (Chapter 65) and test again.

> [!screenshot] Screenshot needed: Chatbot Simulator
> **Screen:** /dashboard/recruiter/chatbot → **Simulator**
> **Show:** A running simulation with the Salary Seeker persona, a short demo exchange, and the Session Analysis panel (Messages, KB Matches, Flows Triggered, Issues Found) with Rate This Session.
> **Highlight:** The Session Analysis panel.
> **Data:** demo data only

## Step 2 — Read your conversations

**Conversations** lists every chat from your career site chatbot. Search visitors by name or email, and filter by **Active**, **Resolved** or **Closed**. Click a chat to read it.

## Step 3 — Step in with Live Takeover

Some chats need a person. **Live Takeover** shows them.

1. Open **Live Takeover**. The counters show who is **Waiting for Agent**, your **Active Takeovers** and **Suggested Replies Ready**.
2. Pick a chat from the **Active Queue**.
3. Click **Take Over**.
4. Click **Suggest** to get suggested replies, matched from your knowledge base and canned responses. Click one to put it in the reply box, then make it personal.

> [!screenshot] Screenshot needed: Live Takeover
> **Screen:** /dashboard/recruiter/chatbot → **Live Takeover**
> **Show:** The Live Chat Takeover header with the three counters, the Active Queue with one demo chat selected, its messages, the **Take Over** button and suggested replies under the chat.
> **Highlight:** The **Take Over** button.
> **Data:** demo data only

### Set up canned responses

Canned responses are your saved replies for takeovers.

1. Open **Canned Responses** and click **Add Response**.
2. Give it a **Title**, a **Shortcut** (such as `greeting`, used as `/greeting`) and a **Category**.
3. Write the **Response Content**. You can use variables such as `{{name}}`, `{{job_title}}` and `{{company}}`, listed under **Variables**.
4. Tick **Available to all team members** to share it with your team.

## Step 4 — Set handoff rules

**Handoff Rules** decide when the chatbot should pass a chat to a person.

1. Open **Handoff Rules** and click **Add Rule**.
2. Give it a **Rule Name**, such as "Escalate frustrated visitors".
3. Pick the **Condition**: **Negative Sentiment**, **Repeated Question**, **Keyword Match**, **No Resolution** or **User Request**. Add a **Condition Value** if it needs one, such as the keywords.
4. Pick the **Assignment Strategy**: **Round Robin**, **Least Busy**, **Specific User** or **By Department**.
5. Set the **Department**, the **Notification Channels** and the **Priority**.
6. Click **Create Rule**.

Always have a rule for **User Request**, so anyone who asks for a person gets one. Add a **Keyword Match** rule for sensitive words, such as "discrimination", "disability" or "complaint".

> [!screenshot] Screenshot needed: Create Handoff Rule
> **Screen:** /dashboard/recruiter/chatbot → **Handoff Rules** → **Add Rule**
> **Show:** The Create Handoff Rule dialog with Rule Name, Condition set to Keyword Match, a demo Condition Value, and Assignment Strategy set to Round Robin.
> **Highlight:** The **Condition** field.
> **Data:** demo data only

## Step 5 — Correct its answers with AI Training

**AI Training** (headed **AI Training & Corrections**) is where corrections and feedback from conversations wait for review. The counters at the top show **Pending Review**, **Corrections**, **Approvals** and **New Intents**, and each entry carries its status: Pending, Reviewed, Applied or Rejected.

Open an entry to see the **Original Question** and the **Bot Response**. Write the **Corrected Response** and the **Correct Intent** if needed, add **Review Notes**, then click **Mark Reviewed** or **Reject**.

## Step 6 — Read the analytics

Open **Analytics** (the **Chatbot Analytics Dashboard**):

- **Total Conversations**, **Resolution Rate**, **Avg Satisfaction** and **KB Articles** at the top.
- **Daily Conversation Volume (30 days)**.
- **Quick Insights**: last 24 hours, last 7 days, survey resolution and active knowledge base entries.
- **Conversation Status Breakdown**: Active, Resolved and Closed.

Check it once a week. A falling resolution rate usually means visitors are asking something your knowledge base doesn't cover yet.

> [!screenshot] Screenshot needed: Chatbot Analytics
> **Screen:** /dashboard/recruiter/chatbot → **Analytics**
> **Show:** The four headline cards, the Daily Conversation Volume chart, Quick Insights and the Conversation Status Breakdown.
> **Highlight:** The **Resolution Rate** card.
> **Data:** demo data only

### More ways to improve

- **Intelligence** (the **Conversation Intelligence Engine**) scores the chatbot on resolution, speed, satisfaction, accuracy and engagement, with recommendations, and shows the health of your knowledge base, training, satisfaction and handoff rules.
- **A/B Testing** compares two versions of something, such as the welcome message. Click **New Experiment**, fill in **Variant A (Control)** and **Variant B (Challenger)**, set the **Traffic Split**, then **Start**.
- **Lead Scoring** gives visitors points for signals, such as job page views or a CV upload, and sorts them into Hot, Warm and Cold leads.

## Step 7 — Screen candidates with the Screening Bot

Open **Chatbot → Screening Bot**: [https://www.sebenzahub.co.za/dashboard/recruiter/chatbot?tab=screening](https://www.sebenzahub.co.za/dashboard/recruiter/chatbot?tab=screening). It opens the **AI Screening Bot**. If you're asked for **AI Processing Consent**, give it first; the Screening Bot uses AI.

The screening bot holds a short conversation with a candidate, captures their answers and analyses them. Its tabs are **Dashboard**, **Sessions**, **Campaigns**, **Leaderboard**, **Playbooks**, **Templates**, **Questions**, **Insights** and **AI Scripts**.

1. Click **New Screening**. Fill in the **Job Title** and the **Candidate Name**, and add the **Qualifying Criteria** the bot should assess against (or **Load from Template**).
2. Click **Begin Screening** for a bot conversation, or **Start Live Assist** to get suggestions while you talk to the candidate yourself.
3. Read the results on **Sessions**. **Compare** sets two or more completed screenings side by side.
4. To let candidates screen themselves, open **Campaigns** and click **Self-Service Link**. Give the **Job Title**, the **Qualifying Criteria**, and optionally **Max Uses** and **Expires In (days)**. Share the link by email, WhatsApp or in a job post. Your links show under **Active Self-Service Links**.
5. To invite many candidates at once, click **New Campaign** on the same tab and paste their emails.

Good screening questions are open-ended:

- "Tell me about your most relevant project in the last 12 months, and your role in it."
- "What would you want to learn in the next 6 months in this kind of role?"

Keep yes/no questions for knock-outs (Chapter 20).

**Skip the screening bot** for senior and executive roles, where a human conversation is expected, and for low-volume roles where you'll read every application anyway.

![[r-ch17-screening-chatbot-conversation.png]]

> [!screenshot] Screenshot needed: Screening bot campaigns and self-service links (r-ch17-screening-chatbot-conversation.png)
> **Screen:** /dashboard/recruiter/chatbot?tab=screening → **Campaigns**
> **Show:** The AI Screening Bot with its tab strip, the **Campaigns** tab open, the **Self-Service Link** and **New Campaign** buttons, and the Active Self-Service Links card with one demo link.
> **Highlight:** The **Self-Service Link** button.
> **Data:** demo data only

## Plans

The website FAQ chatbot is on Growth and above. The screening bot is basic on Starter, with custom flows on Growth and above.

## Pro tips

- **Test after every change.** Five minutes in the Simulator saves an awkward chat with a real candidate.
- **Hand over early.** A candidate who asks for a person and doesn't get one rarely comes back.
- **Review AI Training weekly.** Each correction makes the next answer better.
- **Never let a bot decide.** The screening bot gathers answers; a person makes the call.

## Checklist

- [ ] You've tested the chatbot with at least three personas in the Simulator
- [ ] You know how to take over a chat
- [ ] You have a few canned responses saved
- [ ] You have handoff rules for **User Request** and sensitive keywords
- [ ] You check Analytics and AI Training weekly
- [ ] You've made a self-service screening link for a high-volume role

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Test personas and session analysis | Chatbot → Simulator |
| 2 | Chat history | Chatbot → Conversations |
| 3 | Take over a chat, suggested replies | Chatbot → Live Takeover |
| 4 | Saved replies | Chatbot → Canned Responses |
| 5 | Handoff rules | Chatbot → Handoff Rules |
| 6 | Corrections | Chatbot → AI Training |
| 7 | Chatbot analytics | Chatbot → Analytics |
| 8 | Intelligence, A/B tests, lead scoring | Chatbot → Intelligence, A/B Testing, Lead Scoring |
| 9 | Screening conversations and self-service links | Chatbot → Screening Bot |

## Next chapter

[[01 How-To Documents/recruiter/67-automate-your-daily-tasks|Chapter 67 — Automate your daily tasks]]

## References

- [[02-concepts/ai-features]] — Chatbot and AI screening
- [[01 How-To Documents/recruiter/65-set-up-your-chatbot|Chapter 65 — Set up your chatbot]]
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Chapter 31 — Work your applications inbox]]
