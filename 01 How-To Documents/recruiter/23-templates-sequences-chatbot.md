---
title: "Chapter 23 — Email templates, sequences, and the chatbot"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, templates, sequences, automation, chatbot, snippets, ab-testing]
status: draft
user-types: [recruiter]
---

# Chapter 23 — Email templates, sequences, and the chatbot

Most recruiter messages are variations on the same ten. This chapter covers the tools that turn them into a system: **templates**, **sequences**, the **chatbot** and **automation**.

## Where it lives

All three pages sit in the side menu under **Communication & Automation**:

| Page | What it does |
|---|---|
| **Templates** | Email templates, snippets, A/B tests, AI Studio and sequences |
| **Chatbot** | Your website chatbot and the screening bot |
| **Automation** | "When X happens, do Y" rules |

The old Sequences page is now **Templates → Sequences**. The old Rapid Workflow page is now **Automation → Rapid Workflow**.

## 1. Email templates

Open **Templates**: [https://www.sebenzahub.co.za/dashboard/recruiter/email-templates](https://www.sebenzahub.co.za/dashboard/recruiter/email-templates).

The tabs are **Templates**, **A/B Testing**, **Snippets**, **AI Studio**, **Analytics** and **Sequences**.

### The 10 templates every recruiter needs

| # | Template | When you'll use it |
|---|---|---|
| 1 | **Application acknowledgement** | Thank you, and what happens next |
| 2 | **Screening invitation** | "Your CV looks promising, let's chat" |
| 3 | **Interview invitation** | The confirmed interview details |
| 4 | **Interview reminder** | 24 hours before |
| 5 | **Rejection (early stage)** | A kind "we've gone with other candidates" |
| 6 | **Rejection (late stage)** | More personal, with feedback where it's right |
| 7 | **Offer cover note** | The personal note with the formal offer |
| 8 | **Follow-up nudge** | "Just checking in. Any questions?" |
| 9 | **Reference request** | Asking the candidate for referees |
| 10 | **Re-engagement** | Reaching a past candidate about a new role |

These cover about 80% of your messages. The rest is personal and shouldn't be templated.

### Building a template

1. Click **Create Template**. Start from the library or from scratch.
2. Give it a clear name ("Interview invite — Sandton office" beats "Template 7") and a **Category**.
3. Write the subject. **AI Subject Ideas** can suggest subject lines.
4. Write the body using merge fields, such as `{{candidate_first_name}}`, `{{job_title}}`, `{{client_name}}`, `{{interview_date}}`, `{{interview_time}}`, `{{interview_location}}`, `{{calendar_link}}` and `{{recruiter_name}}`.
5. Insert **Snippets** for text you reuse often, such as your sign-off or office directions.
6. Save.

![[r-ch23-template-variable-editor.png]]

### AI Studio and A/B tests

- **AI Studio** drafts a template from a description ("Describe the email you want to create…"), in a tone of your choice (such as Professional, Friendly or Empathetic) and in several languages, including Afrikaans, isiZulu, isiXhosa, Sesotho and Setswana.
- **A/B Testing** sends two versions of a template and shows which performs better.

### Template hygiene

- **Sound human.** Add a line you personalise before sending.
- **Preview with real data.** A misspelled merge field shows up as `{{candidate_first_name}}` to the candidate.
- **Review every quarter.** Remove templates that no longer fit.
- **Don't keep 50 templates.** Past 15 to 20, nobody can find the right one.

## 2. Sequences

There are two kinds of sequence on Sebenza Hub.

### Pipeline email sequences (Templates → Sequences)

These are automatic email drips set off by a pipeline event:

- **Application Received**
- **Pipeline Stage Changed**
- **Offer Sent**

**Interview Scheduled** is no longer offered, because nothing starts a sequence on it yet. A sequence already saved on it says that it never enrols anyone.

To build one:

1. Open **Templates → Sequences** and click **Create Sequence**.
2. Name it and pick the **Trigger Event**.
3. **Add Step** for each email: pick the **Email Template** and the **Delay** before it sends. A negative delay is refused.
4. Activate the sequence.

The **Execution Log** shows who's in each sequence and where. You can pause or deactivate a sequence at any time.

![[r-ch23-email-sequences-builder.png]]

### Outreach sequences (Find Talent → Outreach)

For sourcing outreach to people outside your pipeline, use **Find Talent → Outreach** (Chapter 14). These sequences stop when someone replies and only send in contact hours.

A typical outreach sequence:

```
Day 0:  A short first message about the role
Day 4:  A follow-up if they didn't answer
Day 10: A last touch on a different channel
Any reply: the sequence stops, so you can answer yourself
```

### Sequences and your plan

Starter includes email templates and sequences, up to 10 templates. Growth and above have unlimited email sequences with A/B testing.

## 3. The chatbot

Open **Chatbot**: [https://www.sebenzahub.co.za/dashboard/recruiter/chatbot](https://www.sebenzahub.co.za/dashboard/recruiter/chatbot).

The chatbot answers candidates on your website or career site, at any hour. The **Screening Bot** tab runs screening conversations (Chapter 17).

The tabs are **Conversations**, **Knowledge Base**, **Flows**, **Canned Responses**, **Triggers**, **Handoff Rules**, **AI Training**, **Widget Config**, **Analytics**, **Live Takeover**, **Simulator**, **Intelligence**, **Lead Scoring**, **Embed & Deploy** and **Screening Bot**.

### What the chatbot does well

- **Always on.** Candidates browse at midnight.
- **Common questions at scale.** "Is this remote?" "How long does the process take?"
- **Guiding applications.**
- **Handing over** to a person when the question gets specific.

### What it shouldn't do

- **Sell a specific role.** That's a human conversation.
- **Negotiate offers.** Never.
- **Handle sensitive topics**, such as discrimination or accommodation requests. Hand those to a person straight away.

### Setting up the chatbot

1. Fill the **Knowledge Base** with your common questions and answers.
2. Build **Flows** for the main paths: apply, browse jobs, check an application, talk to a recruiter.
3. Set **Handoff Rules** for when a person takes over. Use **Live Takeover** to step into a live chat.
4. Choose the bot's personality (for example Professional, Friendly & Casual or Empathetic) and its languages (English, Afrikaans, isiZulu, isiXhosa, Sesotho and Setswana).
5. Test it in the **Simulator**.
6. On **Widget Config** and **Embed & Deploy**, place it on your site.

Make it sound like your agency, not a generic help-desk bot.

The website FAQ chatbot is on Growth and above.

## 4. Automation

Open **Automation**: [https://www.sebenzahub.co.za/dashboard/recruiter/workflow-automation](https://www.sebenzahub.co.za/dashboard/recruiter/workflow-automation).

Automation is a rule engine: **when X happens, do Y.** The tabs are **Automations**, **AI Insights**, **Chains**, **Templates**, **Webhooks**, **A/B tests**, **History**, **Schedules**, **Analytics** and **Rapid Workflow**.

### Building a rule

1. Start from a **Template** (Communication, Pipeline Management, Screening & Assessment, Onboarding, Compliance & Reporting or Engagement) or from scratch.
2. Pick the trigger. Only three triggers start an automation today: **a new application**, **a pipeline stage change** and **an offer sent**. The others are marked **Coming soon** and can't be picked, and templates built on them show **Coming soon** instead of **Use This Template**. An automation saved earlier on one of them shows **Never runs**, with a note to edit it and pick another trigger. For rules on time in stage or a score, use **Pipeline → Auto-Pilot** (Chapter 16).
3. Add actions, such as **Send Email**, **Move Pipeline Stage**, **Add Tag**, **Add to Talent Pool**, **Assign Recruiter**, **Create Task**, **Notify Team Member**, **Schedule Interview** or **Request Feedback**.
4. Use **Wait / Delay** and **If/Else Branch** for steps that depend on time or conditions.
5. Save and turn it on. **History** shows every run and whether it worked.

> [!screenshot] Screenshot needed: Automation trigger picker
> **Screen:** /dashboard/recruiter/workflow-automation → **New Automation**
> **Show:** The New Automation dialog with the trigger list open: the three live triggers selectable and the rest greyed out with a **Coming soon** badge. Optionally, an older automation card showing the red **Never runs** badge and its note.
> **Highlight:** A **Coming soon** badge and one live trigger.
> **Data:** demo data only

### Useful rules

| When | Do |
|---|---|
| A new application arrives | Send the acknowledgement email |
| A candidate moves to **Interview** | Send the interview invitation |
| An offer is sent | Notify the team member and create a follow-up task |

### The right amount of automation

- **Automate the predictable** — confirmations, reminders, status changes.
- **Don't automate the personal** — first contact with a senior candidate, negotiations, sensitive conversations.
- **Review your rules monthly.** Switch off what isn't earning its keep.

Starter includes 5 workflows. Growth and above are unlimited. For quick rules on one job, use **Pipeline → Auto-Pilot** (Chapter 16).

## Pro tips

- **Templates first.** Sequences, the chatbot and automation all build on them.
- **Always let a reply stop outreach.** A sequence that keeps sending after someone replies damages your reputation.
- **Get Slack alerts.** In **Settings**, notifications can go to Slack as well as email and push.

## Checklist

- [ ] You've built at least 5 of the 10 essential templates
- [ ] Your merge fields show correctly in a preview
- [ ] You've set up one pipeline email sequence
- [ ] Your chatbot has a knowledge base and handoff rules
- [ ] You've built at least one automation rule
- [ ] You review your automations monthly

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Email templates and snippets | Templates |
| 2 | AI Studio and A/B testing | Templates |
| 3 | Pipeline email sequences | Templates → Sequences |
| 4 | Website chatbot | Chatbot |
| 5 | Screening bot | Chatbot → Screening Bot |
| 6 | Automation rules | Automation |

## Next chapter

[[01 How-To Documents/recruiter/24-whatsapp-at-scale|Chapter 24 — WhatsApp at scale]]

## References

- [[02-concepts/ai-features]] — Chatbot and AI drafting
- [[01 How-To Documents/recruiter/13-linkedin-leads-rediscovery|Chapter 13 — Re-engagement]]
- [[01 How-To Documents/recruiter/14-sourcing-channels|Chapter 14 — Find Talent outreach]]
- [[01 How-To Documents/recruiter/22-unified-inbox|Chapter 22 — Unified Inbox]]
- [[01 How-To Documents/recruiter/24-whatsapp-at-scale|Chapter 24 — WhatsApp at scale]]
