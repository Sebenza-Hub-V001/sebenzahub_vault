---
title: "Chapter 60 — Set up email sequences"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, sequences, email, automation, templates]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 60
dashboard-path: /dashboard/recruiter/email-templates
---

# Chapter 60 — Set up email sequences

A sequence is a series of emails that go out by themselves after something happens in your pipeline. A new application comes in, and the candidate gets a thank-you straight away and a "here's what happens next" email a day later. In this chapter you build a sequence, turn it on, and follow who is in it.

Sequences are built from your email templates, so make those first ([[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]]).

## Where it lives

Open **Templates** in the side menu (Communication & Automation), then the **Sequences** tab: [https://www.sebenzahub.co.za/dashboard/recruiter/email-templates?tab=sequences](https://www.sebenzahub.co.za/dashboard/recruiter/email-templates?tab=sequences).

The tab is headed **Email Sequences**. The old Sequences page is now **Templates → Sequences**, and old links open it there.

Your sequences are listed on the left. Each shows its trigger and an on/off switch. Click one to see its **Steps** and its **Execution Log** on the right.

## What can start a sequence

These are automatic email drips set off by a pipeline event:

- **Application Received** — a candidate applies.
- **Pipeline Stage Changed** — a candidate moves to another stage.
- **Offer Sent** — an offer goes out.

**Interview Scheduled** is no longer offered, because nothing starts a sequence on it yet. A sequence already saved on it says that it never enrols anyone.

## Step 1 — Create the sequence

1. Click **Create Sequence**.
2. Give it a **Name** that says what it does, such as "Post-Application Follow-up".
3. Pick the **Trigger Event**.
4. Click **Create**.

## Step 2 — Add the steps

1. With the sequence selected, click **Add Step**.
2. Pick the **Email Template** for this step.
3. Set the **Delay (minutes)**: how long after the candidate joins the sequence this email goes. Every delay counts from the moment they join, not from the step before. Use 0 to send straight away, 60 for an hour, 1440 for a day. A negative delay is refused.
4. Click **Add Step**. Repeat for each email, giving each later step a bigger delay.

The steps show in order, each with "Send:" and the template's name, and "After" its delay. To remove a step, hover over it and click the bin.

**AI Optimize** looks at your steps and suggests better timing. Read the suggestions, then change the delays yourself if they make sense.

![[r-ch23-email-sequences-builder.png]]

> [!screenshot] Screenshot needed: Sequence builder (r-ch23-email-sequences-builder.png)
> **Screen:** /dashboard/recruiter/email-templates → **Sequences**
> **Show:** The sequences list on the left with each sequence's trigger badge and on/off switch, and the selected sequence's **Steps** and **Execution Log** tabs with the Active badge, **AI Optimize** and **Add Step**, and three demo steps with their delays.
> **Highlight:** The **Add Step** button and a sequence's switch.
> **Data:** demo data only

### A simple first sequence

```
Step 1: Application acknowledgement     delay 0      (straight away)
Step 2: What happens next               delay 1440   (1 day after they join)
Step 3: Still interested? nudge         delay 7200   (5 days after they join)
```

## Step 3 — Turn it on

Turn on the switch next to the sequence. Its badge changes from **Paused** to **Active**. From now on, every candidate who sets off the trigger joins the sequence, and all of their emails are lined up at that moment.

Turn the switch off at any time to pause a sequence. Pausing stops new candidates from joining. Emails already lined up for people who joined earlier still go out.

A candidate who has turned off application updates is not added. If they turn updates off after joining, their remaining emails are cancelled.

## Step 4 — Follow the results

Open the **Execution Log** tab. It lists each **Candidate** in the sequence, the **Step** they're on, the **Status** and when they **Started**. With nobody yet, it says **No executions yet** and "Candidates will appear here when the sequence triggers".

To see how the emails themselves perform, open the **Analytics** tab on the Templates page ([[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59]]).

> [!screenshot] Screenshot needed: Execution Log
> **Screen:** /dashboard/recruiter/email-templates → **Sequences** → a sequence → **Execution Log**
> **Show:** The Execution Log table with a few demo candidates, their step, status and start date.
> **Highlight:** The **Status** column.
> **Data:** demo data only

## Outreach sequences are different

Sequences on this tab are for candidates already in your pipeline. For sourcing outreach to people outside your pipeline, use **Find Talent → Outreach** ([[01 How-To Documents/recruiter/30-run-outreach-and-referrals|Chapter 30 — Run outreach and referrals]]). Those sequences stop when someone replies and only send in contact hours.

## Sequences and your plan

Starter includes email templates and sequences, up to 10 templates. Growth and above have unlimited email sequences with A/B testing. See [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]].

## Pro tips

- **Start with one sequence.** An application follow-up is the easiest win.
- **Keep it short.** Two or three emails are enough. More starts to feel like spam.
- **Check the templates first.** A sequence sends exactly what the template says, merge fields and all. Preview each one.
- **Changes are for new joiners.** Adding or removing steps changes what new candidates get. People already in the sequence keep the emails lined up when they joined.
- **Don't automate the personal.** Offers, rejections after interviews and anything sensitive should come from you.

## Checklist

- [ ] You've built the templates the sequence will use
- [ ] You've created one pipeline email sequence with a clear name
- [ ] Each step has the right template and delay
- [ ] The sequence is switched on and shows **Active**
- [ ] You've checked the **Execution Log** after the first candidates went in

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Create a sequence and pick its trigger | Templates → Sequences |
| 2 | Steps, delays and AI timing tips | Templates → Sequences → Steps |
| 3 | Turn a sequence on or pause it | Templates → Sequences |
| 4 | Who is in each sequence | Templates → Sequences → Execution Log |

## Next chapter

[[01 How-To Documents/recruiter/61-set-up-whatsapp|Chapter 61 — Set up WhatsApp]]

## References

- [[02-concepts/ai-features]] — AI timing suggestions
- [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]]
- [[01 How-To Documents/recruiter/30-run-outreach-and-referrals|Chapter 30 — Run outreach and referrals]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/67-automate-your-daily-tasks|Chapter 67 — Automate your daily tasks]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
