---
title: "Chapter 46 — Run video interviews"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, video-interviews, async-interviews, live-rooms, interview-templates, popia]
status: active
user-types: [recruiter]
part: "Part 7 — Submit and interview"
plan-chapter: 46
dashboard-path: /dashboard/recruiter/video-interviews
---

# Chapter 46 — Run video interviews

Sebenza Hub has its own video interview platform, with two modes: **on-demand (async)**, where the candidate records answers in their own time, and **live**, a real-time call in a Live Room. This chapter covers creating an interview, running a live room, setting up reusable templates, and when to skip video. Reviewing the recordings and the AI analysis is in [[01 How-To Documents/recruiter/47-review-video-interviews|Chapter 47 — Review video interviews]].

## Where it lives

Open **Video Interviews** in the side menu (Interview): [https://www.sebenzahub.co.za/dashboard/recruiter/video-interviews](https://www.sebenzahub.co.za/dashboard/recruiter/video-interviews).

| Tab | What it's for |
|---|---|
| **Dashboard** | What's waiting and how interviews are going |
| **Interviews** | Every video interview, with its status |
| **Live Rooms** | Rooms for live video interviews |
| **Templates** | Reusable question sets |
| **Scorecards** | Evaluations of each interview (Chapter 47) |
| **Analytics** | How your video interviews perform |
| **Intelligence** | Patterns across interviews (Chapter 47) |
| **Rankings** | Candidates ranked by their evaluations (Chapter 47) |
| **Settings** | Interview branding, and automations such as reminders and what happens when an interview passes its deadline |
| **Video Analysis** | AI analysis of interview transcripts (Chapter 47) |

### Your plan

| Plan | Video interviews |
|---|---|
| Free | Not included |
| Starter | 10 a month, with AI analysis |
| Growth and above | Unlimited, with AI analysis |

![[r-ch19-video-interview-session.png]]

> [!screenshot] Screenshot needed: Video Interviews dashboard (r-ch19-video-interview-session.png)
> **Screen:** /dashboard/recruiter/video-interviews
> **Show:** The Video Interviews page on the **Dashboard** tab: the stat tiles (including Evaluated and Avg AI Score), the **New Interview** button and the tab strip from Dashboard to Video Analysis.
> **Highlight:** The **New Interview** button.
> **Data:** demo data only

## The two modes

### On-demand (async) interviews

The candidate records answers to your questions in their own time. No interviewer is present. Use it for:

- **High-volume early screening** — watch 50 short interviews in your own time.
- **Hard-to-match diaries** — no need to find a time that suits everyone.
- **A first filter** before you commit interviewer time.

### Live interviews

A real-time video call with one or more interviewers, in a **Live Room**. See Step 3 below.

## Step 1 — Set up an on-demand interview

1. Click **New Interview**. Set **Interview Type** to **On-Demand (Async)**.
2. Enter the candidate's name and email. Starting from a candidate's card in the Pipeline fills these in for you.
3. Add 3 to 5 questions, one per line, or pick one under **Use Template**. **AI Generate** suggests questions.
4. Set **Max Retakes** (re-records allowed) and **Time Limit per Question** (in seconds; 0 means no limit).
5. Set **Complete by** if you want a deadline. What happens when an interview passes it is set under **Settings → Interview Automations**.
6. Click **Create Interview**.

Each interview is for one candidate. To invite several people at once with the same questions, open **Quick Actions → Bulk Create** and list the candidates, one per line as Name, Email.

The candidate gets a unique link. If the invite didn't go, use **Resend Invite**. Before the camera starts, they're told what's being recorded and why, and must agree. Their agreement is recorded under POPIA. Each answer is recorded separately, so you can jump straight to a specific answer.

> [!screenshot] Screenshot needed: Create Video Interview dialog
> **Screen:** /dashboard/recruiter/video-interviews → New Interview
> **Show:** The **Create Video Interview** dialog with Interview Type set to On-Demand (Async), candidate name and email, Max Retakes, Time Limit per Question, Complete by, the questions box with **AI Generate**, and the **Create Interview** button.
> **Highlight:** **Interview Type** and **AI Generate**.
> **Data:** demo data only

### Questions that work

- **Brief intro** (90 seconds): "Tell me about yourself, focusing on what makes you a fit for this role."
- **Recent project** (3 minutes): "Walk me through a project from the last 12 months you're proud of. What was your part?"
- **Explain it simply** (3 minutes): "Explain [a key concept for the role] as if I'm not technical."
- **Motivation** (90 seconds): "Why this role, and why now?"

Avoid yes/no questions, questions that need back-and-forth, and more than 5 questions. Three or four is best.

## Step 2 — Track your interviews

Open the **Interviews** tab to see every video interview and its status. Click one to open its details. Use **Resend Invite** for anyone who hasn't started.

## Step 3 — Run a live room

On **Live Rooms**, click **New Room**, then copy the **Candidate link** for the candidate and the **Panel link** for your panel. Room settings include a waiting room, screen share, **In-Room Chat** and **Auto Record** (on by default) if you want the session recorded.

> [!screenshot] Screenshot needed: Live room links
> **Screen:** /dashboard/recruiter/video-interviews → Live Rooms
> **Show:** The **Live Rooms** tab with one room card showing its settings badges and the **Candidate link** and **Panel link** buttons.
> **Highlight:** The **Candidate link** and **Panel link** buttons.
> **Data:** demo data only

### Recording consent

Recording someone needs their consent under POPIA. For on-demand interviews, the platform asks and records consent before the camera starts. For live rooms, tell the candidate before you record and make sure they agree. If they don't, run the interview without recording.

## Step 4 — Set up templates

Templates save a question set you use often, so every candidate for a role gets the same questions.

1. Open the **Templates** tab (**Interview Templates**).
2. Click **New Template**. Fill in the **Template Name**, a description, the category, the duration in minutes, and the **Questions**, one per line.
3. Click **Create Template**.

Or click **AI Generator** to draft questions with AI first. Built-in templates are marked **Built-in**. On any template, **Use Template** opens a new interview with its questions filled in. The template's menu has **Clone**, which makes a copy you can change, and **Delete**.

> [!screenshot] Screenshot needed: Video interview templates
> **Screen:** /dashboard/recruiter/video-interviews?tab=templates
> **Show:** The **Templates** tab ("Interview Templates") with the **AI Generator** and **New Template** buttons and a few template cards, one marked **Built-in**, each with **Use Template**.
> **Highlight:** The **New Template** button.
> **Data:** demo data only

## Step 5 — Brand the interview and set automations

Open **Settings**:

- **Interview Branding** — your company name, colours, a welcome message and a thank-you message on the candidate's interview page. A preview shows how it looks.
- **Interview Automations** — click **New Automation** to set what happens on interview events, such as reminders and what happens when an interview passes its deadline.

> [!screenshot] Screenshot needed: Video interview settings
> **Screen:** /dashboard/recruiter/video-interviews?tab=settings
> **Show:** The **Settings** tab with the Interview Branding card (Company Name, Primary Color, Welcome Message, Thank You Message, the preview) and the Interview Automations card with **New Automation**.
> **Highlight:** The branding preview.
> **Data:** demo data only

## When to use video, and when to skip it

### Use video when:

- You're screening at high volume and need more than a CV.
- The role needs strong communication (sales, customer-facing, leadership).
- The candidate is far away and an in-person meeting is weeks off.
- The client wants to "meet" candidates without ten calls.

### Skip video when:

- The candidate has accessibility needs that make video hard.
- The role is confidential and a recording could leak.
- A 20-minute live call would tell you more.

## Pro tips

- **Three or four questions.** Five or more and candidates drop off.
- **Use a template per role.** Every candidate gets the same questions, which makes comparing fair.
- **Set a deadline.** Without **Complete by**, interviews drift.
- **Don't forward raw recordings to clients.** Share evaluations instead. Raw files are a privacy risk.
- **Brand the interview page.** Candidates trust a page that looks like your agency.

## Checklist

- [ ] You've set up an on-demand interview with 3 to 4 questions
- [ ] You've run a live room
- [ ] You know that consent comes before any recording
- [ ] You've created a template for a role you fill often
- [ ] Your interview branding is set

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | On-demand (async) interviews | Video Interviews → New Interview, Interviews |
| 2 | Bulk create | Video Interviews → Quick Actions → Bulk Create |
| 3 | Live rooms | Video Interviews → Live Rooms |
| 4 | Templates and AI questions | Video Interviews → Templates |
| 5 | Branding and automations | Video Interviews → Settings |

## Next chapter

[[01 How-To Documents/recruiter/47-review-video-interviews|Chapter 47 — Review video interviews]]

## References

- [[02-concepts/compliance]] — POPIA consent for recording
- [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]]
- [[01 How-To Documents/recruiter/43-schedule-interviews|Chapter 43 — Schedule interviews]]
- [[01 How-To Documents/recruiter/47-review-video-interviews|Chapter 47 — Review video interviews]]
