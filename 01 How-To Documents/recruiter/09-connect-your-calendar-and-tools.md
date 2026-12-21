---
title: "Chapter 9 — Connect your calendar and tools"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, settings, integrations, calendar, scheduling, linkedin, slack, whatsapp]
status: active
user-types: [recruiter]
part: "Part 2 — Set up your agency"
plan-chapter: 9
dashboard-path: /dashboard/recruiter/settings
---

# Chapter 9 — Connect your calendar and tools

Sebenza Hub works best when it talks to the tools you already use. Connect your calendar and interviews land in it by themselves. Choose where interviews can take place and Scheduling offers only those places. Add a Slack channel and your team hears about new applications without opening Sebenza Hub. This chapter walks through the **Integrations** tab in Settings, from top to bottom.

## Where it lives

Open **Settings** in the side menu (Account), then the **Integrations** tab: [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=integrations](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=integrations).

The tab is a column of cards. From top to bottom:

| Card | What it does | Who it's for |
|---|---|---|
| **Where an interview takes place** | The places Scheduling can book an interview on | The whole firm |
| **LinkedIn** | Your own LinkedIn account | You |
| **Slack** | Hiring notifications in a Slack channel | The whole firm |
| **WhatsApp Business** | Your agency's own WhatsApp number | The whole firm |
| **ATS Integration** | Your old applicant tracking system | The whole firm |
| **Calendar** | Your own Google or Microsoft calendar | You |
| **Video Conferencing** | Your usual video tool | The whole firm |
| **Job Boards** | A link to the Job Boards page | The whole firm |
| **HRIS / Payroll** | Your HR or payroll system | The whole firm |

> [!screenshot] Screenshot needed: Settings: Integrations
> **Screen:** /dashboard/recruiter/settings?tab=integrations
> **Show:** The top of the Integrations tab: the **Where an interview takes place** block with its place cards, then the **LinkedIn** and **Slack** cards below it.
> **Highlight:** The Integrations tab in the tab strip.
> **Data:** demo data only

## Step 1 — Connect your calendar

Start here. A connected calendar puts every interview you book into your own calendar, and lets Sebenza Hub see when you are busy so it doesn't book over a meeting.

Scroll down to **Calendar** ("Connect your calendar so interviews sync automatically and we can detect scheduling conflicts."). There are two cards:

- **Google Calendar** — syncs interviews to your Google Calendar and reads your busy times.
- **Microsoft 365 / Outlook** — syncs interviews to your Outlook calendar and reads your busy times.

1. Click **Connect Google Calendar** or **Connect Microsoft 365 / Outlook**.
2. Sign in to your Google or Microsoft account and allow access.
3. You come back to Settings. The card now shows the **Account** you connected and when it **Last sync**ed.

Once it's connected, the card has two switches:

- **Auto-create events for new interviews** — each interview you book becomes an event in your calendar.
- **Use calendar for conflict detection** — Sebenza Hub reads your busy times so it doesn't offer a time you're already booked.

Click **Sync now** to bring your calendar up to date straight away. A note confirms how many events were updated and removed. **Reconnect** signs you in again if the connection stops working. **Disconnect** removes the link.

If a card says **Not available yet**, Sebenza Hub has not switched that calendar on yet. There is nothing for you to set up.

> **Your calendar is yours.** Each person in the firm connects their own calendar. Connecting yours doesn't connect your colleagues'.

> [!screenshot] Screenshot needed: Calendar connected
> **Screen:** /dashboard/recruiter/settings?tab=integrations → Calendar
> **Show:** The **Calendar** heading and its two cards: Google Calendar connected (Account, Last sync, the **Auto-create events for new interviews** and **Use calendar for conflict detection** switches, and **Sync now**, **Reconnect** and **Disconnect**), and Microsoft 365 / Outlook not connected, with its **Connect** button.
> **Highlight:** The two switches and **Sync now**.
> **Data:** demo data only

### Or connect from Home

Home offers the same thing. Under **Recommended**, **Connect calendar and email** opens **Connect your calendar**. Choose **Microsoft 365** or **Google Workspace** and click **Connect**. Home then reads the times and titles of your calendar events to draw **On today's line**. You can disconnect any time from Settings.

## Step 2 — Choose where interviews can take place

At the top of the tab, under **Scheduling**, the **Where an interview takes place** block lists every place Scheduling can book an interview on. When you book an interview, Scheduling offers only the places that are connected and left on. The rest stay in the list, greyed out, with the reason.

| Place | What it is |
|---|---|
| **Sebenza Hub video room** | A room made by Video Interviews (live rooms) |
| **Google Meet** | A Meet link added to the calendar event |
| **Zoom** | A Zoom meeting made for the interview |
| **MS Teams** | A Teams meeting added to the calendar event |
| **Any pasted link** | Another video tool, such as Webex: the recruiter pastes the link. Needs nothing connected. |
| **WhatsApp call** | A call from the agency number, to candidates who opted in |
| **Conference line** | A dial-in number given to the panel and the candidate |

Each card shows two things:

- **Whether it's connected** — **Connected**, **Not available yet** (Sebenza Hub has not switched this place on yet) or **Not working right now**.
- **Whether your firm uses it** — **On for this firm** or **Off for this firm**.

To change it, click **Turn on** or **Switch off** on a card. A small window confirms what will happen and who is told: nobody. No candidate, interviewer or client hears about it. Click the button to confirm. You can **Undo** straight away. Interviews already booked on a place you switch off keep their joining details.

Only an owner or an admin of the firm can turn a place on or off. Everyone else sees the cards with the note "Only an owner or an admin of this firm turns a place on or off — ask whoever runs it."

Chapters 43 and 46 show how the places appear when you book an interview.

> [!screenshot] Screenshot needed: Where an interview takes place
> **Screen:** /dashboard/recruiter/settings?tab=integrations → Where an interview takes place
> **Show:** The **Scheduling** eyebrow and **Where an interview takes place** heading, and the seven place cards with their state (Connected or Not available yet) and **On for this firm** or **Off for this firm**, with **Turn on** or **Switch off** buttons and a reason line on a greyed-out card.
> **Highlight:** One **Switch off** button and its On for this firm line.
> **Data:** demo data only

## Step 3 — Connect LinkedIn

The **LinkedIn** card connects your own LinkedIn account: "Connect your LinkedIn account to share jobs, verify your profile, and sync leads."

1. Click **Connect LinkedIn**.
2. Sign in to LinkedIn and allow access.
3. Back in Settings, the card shows **Connected**, with **Reconnect** and **Disconnect** buttons.

If the connection runs out, the card says the token has expired and either refreshes it by itself on your next action, or asks you to reconnect.

Connecting LinkedIn is one of the steps toward the **LinkedIn Verified** badge on your profile; LinkedIn must also confirm your identity (Chapter 6). LinkedIn leads appear in **Find Talent → People** (Chapter 29).

## Step 4 — Send notifications to Slack

The **Slack** card sends hiring notifications, such as new applications, stage changes, interviews scheduled and offers accepted or declined, to a Slack channel your team already watches.

1. In Slack, create an **Incoming Webhook**: **Apps → Incoming Webhooks → Add to Slack**, then pick a channel. Slack gives you a link.
2. Paste it into **Webhook URL**. It looks like `https://hooks.slack.com/services/...`.
3. Click **Save Integrations** at the bottom of the tab.
4. Back on the Slack card, click **Send test message** and check your Slack channel. The button wakes up only once the webhook is saved.

Each person then chooses which events also go to Slack in **Settings → Notifications** (Chapter 8).

> [!screenshot] Screenshot needed: Slack card
> **Screen:** /dashboard/recruiter/settings?tab=integrations → Slack
> **Show:** The **Slack** card with a webhook link pasted into **Webhook URL**, the instruction line under it, and the **Send test message** button.
> **Highlight:** The **Send test message** button.
> **Data:** demo data only

## Step 5 — The other cards

- **WhatsApp Business** — connects your agency's own WhatsApp number for candidate conversations. Setting it up is a job of its own: see [[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]].
- **Job Boards** — click **Manage Job Boards** to open the Job Boards page, where you connect boards such as LinkedIn Jobs, Indeed, PNet, Careers24 and CareerJunction. See [[01 How-To Documents/recruiter/22-publish-to-job-boards|Chapter 22 — Publish to job boards]].
- **ATS Integration** — pick your **ATS Provider** (for example Bullhorn, Greenhouse, Workday or Zoho Recruit) and enter its **API Key**.
- **Video Conferencing** — pick your usual **Video Provider**: Zoom, Microsoft Teams, Google Meet or Cisco Webex. The places Scheduling actually offers are the ones in Step 2.
- **HRIS / Payroll** — pick your **HRIS Provider**, for example Sage HR, PaySpace, SimplePay or BambooHR.

The ATS, Video Conferencing and HRIS cards save your choice for the firm.

Click **Save Integrations** at the bottom of the tab to save the Slack, ATS, Video Conferencing and HRIS cards. The place cards, LinkedIn, WhatsApp Business and your calendar save as you go.

## Pro tips

- **Connect your calendar on day one.** It's the one connection that changes your day: interviews appear in your calendar and Home shows today's line.
- **Switch off the places your firm never uses.** Fewer choices when booking means fewer mistakes.
- **Point Slack at a shared channel**, not a personal one, so the whole desk sees new applications.
- **Ask every colleague to connect their own calendar.** Conflict checks only work for people whose calendars are connected.

## Checklist

- [ ] Your calendar is connected, and both switches are set the way you want
- [ ] Your firm's interview places are on or off as you want them
- [ ] LinkedIn is connected
- [ ] Slack is connected and the test message arrived (if your team uses Slack)
- [ ] You know where WhatsApp and job boards are set up (Chapters 61 and 22)

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Calendar sync and conflict detection | Settings → Integrations → Calendar |
| 2 | Connect your calendar from Home | Home → Recommended → Connect calendar and email |
| 3 | Where an interview takes place | Settings → Integrations → Scheduling |
| 4 | LinkedIn connection | Settings → Integrations → LinkedIn |
| 5 | Slack notifications | Settings → Integrations → Slack |
| 6 | ATS, video and HRIS choices | Settings → Integrations |

## Next chapter

[[01 How-To Documents/recruiter/10-add-and-import-clients|Chapter 10 — Add and import clients]]

## References

- [[01 How-To Documents/recruiter/03-find-your-way-around|Chapter 3 — Find your way around]]
- [[01 How-To Documents/recruiter/06-complete-your-own-profile-and-get-verified|Chapter 6 — Complete your own profile and get verified]]
- [[01 How-To Documents/recruiter/08-set-your-firms-defaults|Chapter 8 — Set your firm's defaults]]
- [[01 How-To Documents/recruiter/22-publish-to-job-boards|Chapter 22 — Publish to job boards]]
- [[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]
- [[01 How-To Documents/recruiter/43-schedule-interviews|Chapter 43 — Schedule interviews]]
- [[01 How-To Documents/recruiter/46-run-video-interviews|Chapter 46 — Run video interviews]]
- [[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]]
