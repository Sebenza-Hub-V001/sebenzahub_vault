---
title: "Chapter 67 — Automate your daily tasks"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, automation, workflow-automation, automation-templates, schedules, chains, history]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 67
dashboard-path: /dashboard/recruiter/workflow-automation
---

# Chapter 67 — Automate your daily tasks

Many recruiter tasks are the same every time: thank the candidate for applying, tell them their stage has changed, let the team know an offer went out. **Automation** does these for you with simple rules: **when X happens, do Y.** In this chapter you build your first rules, start from ready-made templates, and check that they ran.

Automation turns you from operator into supervisor, but only once your process is clean. Don't start here in month one.

## Where it lives

Open **Automation** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/workflow-automation](https://www.sebenzahub.co.za/dashboard/recruiter/workflow-automation). The page is headed **Workflow Automation**.

At the top are two buttons, **Templates** and **New Automation**, and six counters: Total, Active, Executions, Last 7 Days, Success Rate and Time Saved.

The tabs are **Automations**, **AI Insights**, **Chains**, **Templates**, **Webhooks**, **A/B Tests**, **History**, **Schedules**, **Analytics** and **Rapid Workflow**. This chapter covers Automations, Templates, Schedules, Chains and History. Rapid Workflow has its own chapter: [[01 How-To Documents/recruiter/68-fill-a-job-fast-with-rapid-workflow|Chapter 68 — Fill a job fast with Rapid Workflow]].

> [!screenshot] Screenshot needed: Workflow Automation page
> **Screen:** /dashboard/recruiter/workflow-automation → **Automations**
> **Show:** The Workflow Automation header with **Templates** and **New Automation**, the six counters, the tab strip, and a few demo automations with their trigger badge, action chips and on/off switch.
> **Highlight:** The **New Automation** button.
> **Data:** demo data only

## Which triggers work today

Only three triggers start an automation today:

| Trigger | When it fires |
|---|---|
| **New Application Received** | A candidate applies for a job |
| **Stage Changed** | A candidate moves to a different pipeline stage |
| **Offer Sent** | An offer letter goes out |

The other triggers in the list are marked **Coming soon** and can't be picked. Templates built on them show **Coming soon** instead of **Use This Template**. An automation saved earlier on one of them shows a red **Never runs** badge, with a note to edit it and pick another trigger.

For rules on time in a stage or a score, use **Pipeline → Auto-Pilot**, which handles those for one job at a time: see [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]].

## Step 1 — Start from a template

The quickest way in is a ready-made template.

1. Click **Templates** at the top, or open the **Templates** tab (headed **Automation Templates**).
2. Filter by category: **Communication**, **Pipeline Management**, **Screening & Assessment**, **Onboarding**, **Compliance & Reporting** or **Engagement**.
3. Read the template's description. A good first one is **Auto-Acknowledge Applications**, which sends an acknowledgement email the moment a new application arrives.
4. Click **Use This Template**. The automation is created and you're taken back to **Automations**.

> [!screenshot] Screenshot needed: Automation Templates
> **Screen:** /dashboard/recruiter/workflow-automation?tab=templates
> **Show:** The Automation Templates tab with the category filter and several template cards, one with **Use This Template** and one showing **Coming soon**.
> **Highlight:** The **Use This Template** button on Auto-Acknowledge Applications.
> **Data:** demo data only

## Step 2 — Build your own rule

1. Click **New Automation**. The **Create New Automation** dialog opens.
2. Give it an **Automation Name**, such as "Thank applicants".
3. Under **When this happens (Trigger)**, pick one of the three live triggers. The triggers are grouped: Candidate Events, Pipeline Events, Interview Events, Offer Events and Time-Based.
4. Under **Then do this (Actions)**, add one or more actions, such as **Send Email**, **Send WhatsApp**, **Notify Team Member**, **Move Pipeline Stage**, **Add Tag** or **Add to Talent Pool**.
5. Click **Create Automation**.

![[r-ch34-workflow-automation-rule-builder.png]]

> [!screenshot] Screenshot needed: Automation rule builder (r-ch34-workflow-automation-rule-builder.png)
> **Screen:** /dashboard/recruiter/workflow-automation → **New Automation**
> **Show:** The Create New Automation dialog with the trigger groups open (Candidate, Pipeline, Interview, Offer, Time-Based), **Stage Changed** selected, other triggers greyed out with a **Coming soon** badge, and a **Send Email** action added. Optionally, an older automation card behind it showing the red **Never runs** badge and its note.
> **Highlight:** The **Stage Changed** trigger and a **Coming soon** badge.
> **Data:** demo data only

### Good first rules

Start with one rule, not ten. Add the next one only when the first is working.

| When | Do |
|---|---|
| A new application arrives | Send the acknowledgement email |
| A candidate's stage changes | Send them an update email |
| An offer is sent | Notify the team member |

## Step 3 — Manage your automations

On **Automations**, each card shows the automation's name, its badge (**Active**, **Disabled** or **Never runs**), its trigger, how many times it has run and when it last ran, and its actions in order.

- Use the **switch** to turn an automation on or off.
- **Test** shows the simulated actions, so you can check what it would do. Nothing is sent.
- **Edit**, **Duplicate** and **Delete** do what they say.
- Search, or filter by trigger and status, to find one.
- Tick several automations to **Enable All** or **Disable All** at once.

## Step 4 — Check History

**History** (headed **Execution History**) is a log of every run. Filter by status (**Success**, **Failed**, **Partial** or **Skipped**) or by automation. Each row shows the automation, its trigger, how long it took, how many actions ran, any error, and when.

Check it every week for surprises, such as a run marked **Failed** or a rule that runs far more often than you expected.

> [!screenshot] Screenshot needed: Automation History
> **Screen:** /dashboard/recruiter/workflow-automation?tab=history
> **Show:** The Execution History tab with the status and automation filters and a few demo runs, one marked Success and one marked Failed with its error.
> **Highlight:** The status filter.
> **Data:** demo data only

## Step 5 — Add a schedule

**Schedules** (headed **Scheduled Automations**) holds time-based schedules for your automations, such as daily digests and weekly reports.

1. Open **Schedules** and click **Add Schedule**. (You need at least one automation first.)
2. Pick the **Automation**.
3. Pick the **Schedule Type**: **Daily**, **Weekly** or **Monthly**.
4. Set the **Time**, the **Days** and the **Timezone** (such as Africa/Johannesburg (SAST)).
5. Click **Create Schedule**.

Each schedule shows its automation, **Active** or **Paused**, its type, time, days and timezone, and its next run.

> [!screenshot] Screenshot needed: Create Schedule dialog
> **Screen:** /dashboard/recruiter/workflow-automation?tab=schedules → **Add Schedule**
> **Show:** The Create Schedule dialog with a demo automation picked, Schedule Type set to Weekly, a time, Monday ticked and Timezone set to Africa/Johannesburg (SAST).
> **Highlight:** The **Schedule Type** field.
> **Data:** demo data only

## Step 6 — Link automations with chains

**Chains** (headed **Automation Chains**) link several automations into one workflow.

1. Click **New Chain**.
2. Give it a **Name** (such as "Full Onboarding Pipeline") and a **Description**.
3. Pick the **Execution Mode**: **Sequential**, **Parallel** or **Conditional**.
4. Pick the **Error Strategy**: **Stop on Error**, **Continue** or **Retry**.
5. Click **Create Chain**.

Select a chain to see its flow: the trigger at the top, each step in order with what happens on success, and **Chain Complete** at the end. **Recent Executions** shows how far each run got.

> [!screenshot] Screenshot needed: Automation Chains
> **Screen:** /dashboard/recruiter/workflow-automation?tab=chains
> **Show:** The Automation Chains tab with **New Chain**, a list of demo chains, and one chain selected showing its flow from the trigger to **Chain Complete**, with Recent Executions below.
> **Highlight:** The chain's flow.
> **Data:** demo data only

## The right amount of automation

- **Automate the predictable** — confirmations, status updates, team alerts.
- **Don't automate the personal** — first contact with a senior candidate, negotiations, sensitive conversations.
- **Review your rules monthly.** Switch off what isn't earning its keep.

## Plans

Workflow automation is on Starter (5 workflows). Growth and above are unlimited.

## Pro tips

- **Templates first.** Automations that send email build on your email templates (Chapter 59).
- **Test before you switch on.** **Test** costs nothing and shows what would happen.
- **Name rules by what they do.** "Thank applicants" beats "Automation 4".
- **Get Slack alerts.** In **Settings**, notifications can go to Slack as well as email and push.

## Checklist

- [ ] You've created one automation from a template
- [ ] Every automation you have uses one of the three live triggers
- [ ] None of your automations shows **Never runs**
- [ ] You've tested a rule with **Test** before switching it on
- [ ] You check **History** weekly
- [ ] You review your automations monthly

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Automation rules: trigger, conditions, actions | Automation → Automations |
| 2 | Ready-made automations | Automation → Templates |
| 3 | Run log | Automation → History |
| 4 | Time-based schedules | Automation → Schedules |
| 5 | Linked automations | Automation → Chains |

## Next chapter

[[01 How-To Documents/recruiter/68-fill-a-job-fast-with-rapid-workflow|Chapter 68 — Fill a job fast with Rapid Workflow]]

## References

- [[01 How-To Documents/recruiter/59-create-email-templates|Chapter 59 — Create email templates]]
- [[01 How-To Documents/recruiter/60-set-up-email-sequences|Chapter 60 — Set up email sequences]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/64-automate-whatsapp-and-read-the-results|Chapter 64 — Automate WhatsApp and read the results]]
- [[03-workflows/recruiter-journey]] — The full journey this guide is built on
