---
title: "Chapter 11 — Communication and automation"
type: concept
created: 2026-04-26
updated: 2026-12-21
tags: [how-to, corporate, communication, unified-inbox, email-templates, brand-voice, content-repurpose, approvals, automation-rules, whatsapp]
status: active
user-types: [business]
---

# Chapter 11 — Communication and automation

The hiring conversation happens across email, WhatsApp, SMS and in-platform threads, plus a separate set of internal approvals on jobs, hires and other high-stakes decisions. The **Communication & Automation** sidebar group pulls that into one place. This chapter covers five of its pages: a unified candidate inbox, a library of email templates, the AI Brand Voice profile, the Content Repurpose tool that reshapes a job post for each channel, and the internal approvals centre. The group also holds **Public Brand Page** and **Career Site**, which are covered in [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3]].

One further layer sits on top of these pages: **Automation Rules** in Settings, the "when X happens, do Y" engine. It's covered at the end of this chapter because it's how templates and approvals stop being one-off tools and become part of how the TA function runs.

The pages you'll use:

- **Unified Inbox** ([https://www.sebenzahub.co.za/dashboard/business/unified-inbox](https://www.sebenzahub.co.za/dashboard/business/unified-inbox)) — multi-channel candidate threads, all in one view.
- **Email Templates** ([https://www.sebenzahub.co.za/dashboard/business/email-templates](https://www.sebenzahub.co.za/dashboard/business/email-templates)) — the canned messages your team sends out.
- **Brand Voice** ([https://www.sebenzahub.co.za/dashboard/business/brand-voice](https://www.sebenzahub.co.za/dashboard/business/brand-voice)) — the voice profile the AI features write against.
- **Content Repurpose** ([https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose)) — turns one of your job posts into channel-shaped text for WhatsApp, LinkedIn, email and SMS.
- **Approvals** ([https://www.sebenzahub.co.za/dashboard/business/approvals](https://www.sebenzahub.co.za/dashboard/business/approvals)) — in-platform approval workflows.

> [!screenshot] Screenshot needed: Communication & Automation sidebar group
> **Screen:** /dashboard/business/unified-inbox (sidebar open)
> **Show:** The Communication & Automation group expanded, listing Unified Inbox, Email Templates, Brand Voice, Public Brand Page, Career Site, Content Repurpose and Approvals
> **Highlight:** The group heading
> **Data:** demo data only

## Bring multi-channel candidate conversations together

### Unified Inbox — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/unified-inbox](https://www.sebenzahub.co.za/dashboard/business/unified-inbox), in the **Communication & Automation** sidebar group.

**What it does.** Unified Inbox brings candidate conversations from **Email**, **WhatsApp**, **SMS** and **Platform** messages into a single view. The left side has views for **Inbox**, **Needs Attention**, **SLA Tracker**, **Starred**, **Archived**, **Scheduled**, **Intelligence**, **Templates**, **Labels** and **Analytics**. You can filter by channel (including **Bot Chats**), status (Open, Pending, Resolved, Closed), priority and label, and search conversations. When you reply, the box says "Reply via" the thread's channel, so the answer goes back on the channel the conversation is on.

**Why it matters.** SA candidates answer WhatsApp at rates email can't match. Interview confirmations, offer reminders and scheduling exchanges that would die in an inbox get answered on WhatsApp. Without a unified view, recruiters pick one channel and miss replies on the other. The Unified Inbox fixes this and keeps the whole exchange in one place.

**How to use it.**

1. Connect WhatsApp in **Settings → Integrations** ([https://www.sebenzahub.co.za/dashboard/business/settings](https://www.sebenzahub.co.za/dashboard/business/settings)). The **WhatsApp Business** card connects your own WhatsApp number for candidate conversations: enter the **Phone Number ID** and **Access Token** from Meta (the **WABA ID** is optional), click **Connect**, then **Verify**. Pick a **Bot mode**: "Human inbox" (your team replies) or "Linda bot answers on your number".
2. Once connected, candidate WhatsApp messages land in the Unified Inbox alongside email. Open a thread to read it, reply, add notes, assign it, star, snooze or archive it.

![[c-ch11-unified-inbox-multichannel.png]]

> [!screenshot] Screenshot needed: Unified Inbox with threads (c-ch11-unified-inbox-multichannel.png)
> **Screen:** /dashboard/business/unified-inbox
> **Show:** The Unified Inbox with the view list (Inbox, Needs Attention, SLA Tracker and the rest), the channel/status/priority filters, a thread list mixing email and WhatsApp threads, and one open thread with the "Reply via" box
> **Highlight:** The channel filter
> **Data:** demo data only

3. In **Settings → Notifications**, choose how your own team is told about events. Each event (new application, stage changed, interview scheduled, offer accepted, and so on) has **Email**, **Push** and **Slack** switches, and there are **Daily digest**, **Weekly report** and **Quiet hours** settings.

![[c-ch08-notification-channels-matrix.png]]

> [!screenshot] Screenshot needed: Notification settings (c-ch08-notification-channels-matrix.png)
> **Screen:** /dashboard/business/settings → Notifications tab
> **Show:** The Application, Interview and Offer notification sections with the Email, Push and Slack columns, plus the Digest & Quiet Hours section
> **Highlight:** The Email / Push / Slack columns
> **Data:** demo data only

4. Train recruiters and hiring managers on the channel rules so the noise level is predictable. Multi-channel done badly is just more spam; done well, it's the signal that gets through when it matters.

**During the trial.** WhatsApp campaigns have a per-trial cap of **50 messages** to control external spend. Plenty for a real evaluation; not enough to run a 5,000-candidate broadcast.

### Slack notifications

If your team lives in Slack, connect it in **Settings → Integrations**. The **Slack** card takes a **Webhook URL** and sends hiring notifications (new applications, stage changes, interviews) to your Slack channel. Save the integration first, then send a test. You then choose per event in **Settings → Notifications** whether it goes to Slack.

## Maintain the email templates

Templates are the foundation. Automation rules (end of this chapter) can send them for you.

### Email Templates — _Tier: Standard_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/email-templates](https://www.sebenzahub.co.za/dashboard/business/email-templates), in the **Communication & Automation** sidebar group.

**What it does.** Email Templates is the library of canned messages the team sends: application acknowledgements, interview invites, rejections, offer-stage updates, follow-ups and more. Each template uses variables (candidate name, job title, interview date, recruiter name) so one template adapts to every candidate and job. The page has five tabs: **Templates**, **A/B Testing**, **Snippets**, **AI Studio** and **Analytics**. The header has **Template Library** (ready-made professional templates) and **Create Template**.

**Why it matters.** Without a template library, every recruiter writes their own version of the same message and the candidate experience becomes inconsistent. Templates make the baseline consistent and free recruiter time for the messages that need a personal touch.

### The 10 templates every TA team needs

Build these once and reuse forever:

| # | Template | When you'll use it |
|---|---|---|
| 1 | **Application acknowledgement** | When a candidate applies; thank you, here's what happens next |
| 2 | **Initial screening invitation** | "Your CV looks promising — let's chat" |
| 3 | **Interview invitation** | Confirmed interview details |
| 4 | **Interview reminder** | 24 hours before |
| 5 | **Polite rejection (early stage)** | "We've decided to move forward with other candidates" with a kind framing |
| 6 | **Polite rejection (late stage)** | More personalised, specific feedback if appropriate |
| 7 | **Offer cover note** | Personal message that accompanies the formal offer letter |
| 8 | **Follow-up nudge** | "Just checking in — any questions?" |
| 9 | **Reference request** | Asking the candidate for referees |
| 10 | **Re-engagement (cold)** | Reaching out to a dormant CRM contact about a new role |

These cover most of your TA team's daily messaging. The rest is genuinely personal and shouldn't be templated.

### Building a template

1. Open [https://www.sebenzahub.co.za/dashboard/business/email-templates](https://www.sebenzahub.co.za/dashboard/business/email-templates).
2. Click **Create Template** (or start from **Template Library**).
3. Give it a **Template Name** (be descriptive: "Interview invite — Sandton office" beats "Template 7").
4. Pick a **Category** (for example application received, interview invite, rejection, offer, follow up, reference check).
5. Choose **Applies to**: "Both — Recruiter & Business", "Recruiter dashboard only" or "Business dashboard only".
6. Write the **Subject Line** (use **AI Subject Ideas** if you're stuck).
7. Write the **Email Body**, inserting variables from the variable list, for example:
   - `{{candidate_first_name}}`, `{{candidate_name}}`
   - `{{job_title}}`, `{{company_name}}`, `{{department}}`
   - `{{interview_date}}`, `{{interview_time}}`, `{{interview_location}}`, `{{interviewer_name}}`
   - `{{recruiter_name}}`, `{{recruiter_title}}`, `{{recruiter_phone}}`
   - `{{calendar_link}}`, `{{application_link}}`

![[c-ch11-template-merge-fields-editor.png]]

> [!screenshot] Screenshot needed: Create New Template dialog (c-ch11-template-merge-fields-editor.png)
> **Screen:** /dashboard/business/email-templates → Create Template
> **Show:** The Create New Template dialog with Template Name, Category, Applies to, Subject Line (with AI Subject Ideas), Email Body and the variable list beside it
> **Highlight:** The variable list
> **Data:** demo data only

8. Before saving, click **Compliance** to get a compliance and inclusivity report, and preview the template on **Desktop** and **Mobile**. Then save.

### Template hygiene

- **Sound human.** Templates that read like form letters are worse than no template. Leave a line the recruiter fills in before sending.
- **Test the variables.** Preview the template before you use it. A misspelled variable shows up as raw `{{...}}` text on the recipient's side.
- **Audit quarterly.** Templates drift out of date as your processes change. Re-read them every quarter and prune anything that no longer applies.
- **Don't have 50 templates.** Past 15–20, recruiters can't remember which one to use. Consolidate.
- **Tone-check rejection templates more than any others.** Rejected candidates tell their friends about you.

### A note on sequences

The business dashboard's Email Templates page has no Sequences tab, so there is no multi-step sequence builder here. For a contact you want to keep warm on a schedule, use **Autopilot** on the contact's record in the Talent CRM ([[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10]]). For a follow-up that fires after a set number of silent days, use an Automation Rule (below).

## Keep AI text on-brand

### Brand Voice — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/brand-voice](https://www.sebenzahub.co.za/dashboard/business/brand-voice), in the **Communication & Automation** sidebar group. The page is titled **Brand Voice Enforcer**.

**What it does.** Brand Voice is your organisation's voice profile for AI-generated content: job descriptions, emails, offer letters and chatbot responses. The page has five tabs:

- **Voice Identity** — a **Profile Name**, and **Tone Dimensions** sliders for Formality, Warmth, Confidence, Innovation, Industry Jargon and Humor.
- **Vocabulary** — **Sample Phrases**, **Preferred Words**, **Banned Words**, **Industry Terms** and **Custom Writing Rules**.
- **Content Types** — per-content-type adjustments for Job Descriptions, Emails & Outreach, Offer Letters and Chatbot Responses.
- **Live Preview** — **Generate Preview** shows sample content in your voice (save your profile first).
- **Voice Score** — paste any content and click **Analyze Content** to get an overall score, violations and strengths.

A switch at the top turns voice enforcement on or off. Click **Save Profile** to keep your changes.

**Why it matters.** AI features default to bland, generic prose. With a voice profile, your AI-written job descriptions and emails sound like your company.

**When to use it.** Set it up once, in the first month. The first round produces output that feels close-but-off; tune it over a few rounds. Revisit it quarterly as your tone evolves.

![[c-ch11-brand-voice-profile-editor.png]]

> [!screenshot] Screenshot needed: Brand Voice Enforcer (c-ch11-brand-voice-profile-editor.png)
> **Screen:** /dashboard/business/brand-voice → Voice Identity tab
> **Show:** The Brand Voice Enforcer header with the enforcement switch and Save Profile button, the five tabs, Profile Name, and the six Tone Dimensions sliders
> **Highlight:** The Tone Dimensions sliders
> **Data:** demo data only

## Reshape the job post for distribution

### Content Repurpose — _Tier: Premium_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose), in the **Communication & Automation** sidebar group.

**What it does.** Content Repurpose auto-generates channel-specific content from one of your job postings: a WhatsApp text, a LinkedIn post, an email snippet and an SMS.

**Why it matters.** Posting the same long job description on LinkedIn that you wrote for the careers page is how senior roles get ignored on social channels. Each channel has different conventions; Content Repurpose gives you a starting version for each without adding a content writer to the team.

**How to use it.**

1. Open Content Repurpose. Under **Generate Channel Content**, pick a job from **Select a job posting**.
2. Click **Generate All**.
3. Review the result on the **WhatsApp**, **LinkedIn**, **Email** and **SMS** tabs. Each tab shows a character count.

![[c-ch11-content-repurpose-channel-variants.png]]

> [!screenshot] Screenshot needed: Content Repurpose results (c-ch11-content-repurpose-channel-variants.png)
> **Screen:** /dashboard/business/content-repurpose
> **Show:** A job selected in Select a job posting, the Generate All button, and the generated content with the WhatsApp, LinkedIn, Email and SMS tabs, the character-count badge and the Copy button
> **Highlight:** The Copy button
> **Data:** demo data only

4. Click **Copy** on each tab and paste the text into the channel where you'll post it.

## Route approvals

### Approvals — _Tier: Standard_

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/approvals](https://www.sebenzahub.co.za/dashboard/business/approvals), in the **Communication & Automation** sidebar group. The page is titled **Approval Governance Center**.

**What it does.** Approvals is the in-platform routing for decisions that need a sign-off. A workflow can be for an Offer Letter, Job Posting, Hiring Decision, Budget Request, Policy Exception, Contract, Promotion, Termination or Salary Change, and it moves through Pending, In Progress, Approved, Rejected or Cancelled. The page has tabs for **Job posts**, **My Queue**, **All**, **Intelligence**, **Templates**, **Policy Rules**, **Analytics**, **Compliance**, **Audit** and **Delegations**. (Offer-letter approvals also have their own Offer Approvals page, covered in [[01 How-To Documents/corporate/09-making-offers|Chapter 9]].)

**Why it matters.** Without an approvals layer, sign-offs happen in email, get lost, and become "did anyone actually approve this?" investigations. In-platform approvals keep the decision, the reason and the approver attached to the workflow.

**How to use it.**

1. To require sign-off on new job posts from your team, turn the workflow on in **Settings → Approvals**. New job posts then appear on the **Job posts** tab for approval.
2. For other decisions, click **New Workflow** (or **From Template** once you have templates) and add the approval steps. Use **Policy Rules** to add rules based on things like salary amount, job level, department, headcount or budget.
3. Approvers work from **My Queue**: approve, reject, comment or escalate. Use **Delegations** to hand your approvals to a colleague while you're away.

![[c-ch11-approvals-routing-config.png]]

> [!screenshot] Screenshot needed: Approval Governance Center (c-ch11-approvals-routing-config.png)
> **Screen:** /dashboard/business/approvals → My Queue tab
> **Show:** The Approval Governance Center header with From Template and New Workflow, the tab row (Job posts, My Queue, All, Intelligence, Templates, Policy Rules, Analytics, Compliance, Audit, Delegations), and a queue of workflows with Approve and Reject actions
> **Highlight:** The New Workflow button
> **Data:** demo data only

4. Each workflow keeps its history (created, approved, rejected, escalated, delegated, commented) on the **Audit** tab.

## Automation Rules — the rule engine

Automation Rules connect the pages in this chapter, and the rest of the dashboard, into one system. It's a rule engine: **when X happens, do Y.** You'll find it in **Settings → Automations** ([https://www.sebenzahub.co.za/dashboard/business/settings](https://www.sebenzahub.co.za/dashboard/business/settings)).

**How to set one up.**

1. Open **Settings → Automations** and click **Create Rule** (or pick one of the starter templates: "Auto-acknowledge new applications", "Follow up after 5 days silence", "Alert team on 90+ score candidate", "Auto-screen on application").
2. Give it a **Rule Name**.
3. Pick **When (Trigger)**: Application Received, Stage Changed, Interview Scheduled, Interview Completed, Offer Accepted, Offer Declined, Candidate Inactive, SLA Breached, Score Threshold Met or Time in Stage Exceeded. Some triggers ask for a number of days or a minimum score.
4. Pick **Then do (Action)**: Send Email, Send Slack, Move Stage, Assign Reviewer, Create Task, Trigger AI Screening, Send NPS Survey, Notify Team or Fire Webhook.
5. Click **Create Rule**. You can switch a rule on or off, or delete it, from the list.

![[c-ch11-workflow-automation-rule-builder.png]]

> [!screenshot] Screenshot needed: Create Automation Rule (c-ch11-workflow-automation-rule-builder.png)
> **Screen:** /dashboard/business/settings → Automations tab → Create Rule
> **Show:** The Automation Rules list and the Create Automation Rule dialog with Rule Name, When (Trigger) and Then do (Action) filled in
> **Highlight:** The trigger and action dropdowns
> **Data:** demo data only

### Example rules

| When | Do |
|---|---|
| **Application Received** | Send Email (your acknowledgement template) |
| **Candidate Inactive** for 5 days | Send Email (a follow-up nudge) |
| **Score Threshold Met** (90+) | Notify Team |
| **Offer Accepted** | Create Task (start onboarding) |
| **Time in Stage Exceeded** | Send Slack to the recruiter |

### The right amount of automation

There's a temptation to automate everything. Resist. Over-automation feels impersonal, and candidates and hiring managers can sense it. The right balance:

- **Automate the predictable** — confirmations, reminders, status changes, routine touches
- **Don't automate the personal** — first outreach to a senior candidate, offer negotiations, sensitive conversations, anything that needs judgment
- **Audit your automation monthly** — switch off rules that aren't earning their keep
- **Templates first, then automation.** Don't set up rules before you have good templates. The result is automated bad messages, which is worse than no automation.

## Chatbots

The **Screening Bot** (in the **Screen & Evaluate** sidebar group) is the conversational layer at the **Applied** stage; it's covered in [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7]]. On WhatsApp, the **Linda** bot mode in **Settings → Integrations** lets the bot answer on your connected number instead of your team.

### What a chatbot does well

- **24/7 availability** — candidates message at midnight; the bot is there
- **FAQs at scale** — "Is this remote?" "How long is the application process?"
- **Routing** — handing over to a human recruiter when the question gets specific

### What a chatbot doesn't do well

- **Selling on a specific role** — that's a hiring-manager or recruiter conversation
- **Negotiating offers** — never let a bot anywhere near this
- **Sensitive topics** — discrimination questions, accommodation requests, anything emotional; route to a human immediately

## Pro tips

- **Templates first, then automation.** Each layer builds on the previous.
- **A/B test your templates.** When response rates are flat, use the **A/B Testing** tab to try a second version of your most-used template and compare.
- **Subject lines matter.** "Job opportunity" gets filtered. "Re: your work on X" gets opened. **AI Subject Ideas** can help draft these, but the candidate-specific context has to be yours.
- **Prune old automation rules.** Rules pile up. Quarterly, switch off anything that's not generating value.
- **Brand Voice is worth the investment.** Tune the profile properly in the first month.
- **Slack for the busy team.** If your TA team is in Slack most of the day, send key notifications there. The Unified Inbox is still where the conversation lives.

## Checklist

- [ ] WhatsApp is connected in Settings → Integrations and the Unified Inbox is the recruiter's main candidate-conversation page
- [ ] Notification settings are tuned per event (Email, Push, Slack)
- [ ] The Email Templates library covers the 10 essentials: application acknowledgement, screening, interview, rejection (early/late), offer cover, follow-up, reference, re-engagement
- [ ] Brand Voice has been set up and tuned at least once; AI features are producing on-brand output
- [ ] Content Repurpose is in use for at least one role family
- [ ] Approvals cover the decisions your governance framework requires sign-off for (and job-post approval is on in Settings if you need it)
- [ ] At least 2 Automation Rules are active; the rules have been reviewed in the last quarter
- [ ] You've not over-automated personal outreach

## Features covered in this chapter

| # | Feature | Tier | Route |
|---|---------|------|-------|
| 1 | Unified Inbox | Premium | [https://www.sebenzahub.co.za/dashboard/business/unified-inbox](https://www.sebenzahub.co.za/dashboard/business/unified-inbox) |
| 2 | Email Templates | Standard | [https://www.sebenzahub.co.za/dashboard/business/email-templates](https://www.sebenzahub.co.za/dashboard/business/email-templates) |
| 3 | Brand Voice | Premium | [https://www.sebenzahub.co.za/dashboard/business/brand-voice](https://www.sebenzahub.co.za/dashboard/business/brand-voice) |
| 4 | Content Repurpose | Premium | [https://www.sebenzahub.co.za/dashboard/business/content-repurpose](https://www.sebenzahub.co.za/dashboard/business/content-repurpose) |
| 5 | Approvals | Standard | [https://www.sebenzahub.co.za/dashboard/business/approvals](https://www.sebenzahub.co.za/dashboard/business/approvals) |
| 6 | Automation Rules | Premium | _Settings → Automations_ |
| 7 | WhatsApp and Slack connections | — | _Settings → Integrations_ |

## Next chapter

[[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]

## References

- [[02-concepts/ai-features]] — AI tone analysis and template suggestions
- [[02-concepts/compliance]] — POPIA opt-out requirements for candidate messaging
- [[01 How-To Documents/corporate/03-setting-up-your-org|Chapter 3 — Setting up your org]]
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/07-screening-and-evaluating|Chapter 7 — Screening and evaluating]]
- [[01 How-To Documents/corporate/08-interviewing|Chapter 8 — Interviewing]]
- [[01 How-To Documents/corporate/09-making-offers|Chapter 9 — Making offers]]
- [[01 How-To Documents/corporate/10-vendor-management-and-sourcing|Chapter 10 — Vendor management and sourcing]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
