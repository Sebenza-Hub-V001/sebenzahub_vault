---
title: "Chapter 33 — Move candidates through the pipeline"
type: concept
created: 2026-04-09
updated: 2026-12-27
tags: [how-to, recruiter, pipeline, kanban, daily-workflow, auto-pilot, stages]
status: active
user-types: [recruiter]
part: "Part 6 — Screen and evaluate"
plan-chapter: 33
dashboard-path: /dashboard/recruiter/pipeline
---

# Chapter 33 — Move candidates through the pipeline

![[recruiter-33-01-pipeline-board.webp]]
*The Pipeline for one job. 1: click the job name to switch jobs. 2: the tabs.*

If you only opened one page in Sebenza Hub every morning, it should be the Pipeline. Every candidate on a job sits here, by stage, with what's owed next. This chapter covers how to use the Board, how to read the Stages tab, how to use Auto-Pilot with care, and a daily routine that makes it a habit.

## Where it lives

Open **Pipeline** in the side menu (Screen & Evaluate): [https://www.sebenzahub.co.za/dashboard/recruiter/pipeline](https://www.sebenzahub.co.za/dashboard/recruiter/pipeline).

The Pipeline shows **one job (requisition) at a time**. Use the switcher at the top to pick a job, or press **J** and **K** to step through them. To compare jobs, click **Compare roles** and tick several to show them side by side in lanes.

The Pipeline is on every plan. Free has a basic three-stage board. Starter adds custom stages, compare and Auto-Pilot (3 rules). Growth and above have unlimited Auto-Pilot rules.

## The tabs

| Tab | What it's for |
|---|---|
| **Board** | The Kanban board: one column per stage |
| **Stages** | How many sit in each stage, how long they've been there, and who is past the target |
| **Compare** | Compare two or more selected cards side by side (Chapter 34) |
| **Team votes** | Each person on the hiring team votes once per candidate (Chapter 34) |
| **Auto-Pilot** | Rules that act when a card enters a stage, sits too long or gets scored |
| **Equity** | The share of designated-group candidates at each stage (Chapter 34) |
| **Saved comparisons** | Comparisons you've saved (Chapter 34) |

To compare candidates, vote as a team, or read the equity view, see [[01 How-To Documents/recruiter/34-compare-candidates-and-vote-as-a-team|Chapter 34 — Compare candidates and vote as a team]].

## 1. Use the Board

The default stages are:

| Stage | What's here |
|---|---|
| **New** | Just applied, or just added, not yet reviewed |
| **Screening** | Being screened |
| **Interview** | In the interview process |
| **Offer** | Offer made, waiting for an answer |
| **Hired** | Accepted |
| **Rejected** | Turned down at any stage |
| **Withdrawn** | The candidate pulled out |

You can show the board as **Board**, **List** or **Compact**, and order it by **Board order**, **Waiting on** (who owes the next step), match, date or name. Each card shows the candidate, their AI match score and what's waiting. If blind hiring is on, names are hidden (Chapter 40).

### Moving candidates

1. Drag a card to another column, or select it and use **Move to**.
2. To move many at once, select several cards (Ctrl or Cmd and click, or tick the boxes in the list) and move them together. Any card that can't move is named, never skipped silently.
3. Decide on **Ask before notifying**. On, every move asks if the candidate should be told. Off, moves are quiet. Leave it on until you know your process well.
4. A move to **Hired**, **Rejected** or **Withdrawn** always asks for a reason. The candidate never sees it.

Select **UNDO** right after a move if you made a mistake. A card in **Withdrawn** is locked and can't move again.

![[recruiter-33-02-selected-cards.webp]]
*Two cards selected. 1: Move to. 2: Ask before notifying.*

### Quick filters

Click the **Waiting on me**, **Over SLA** or **Unscored** tile to show only those cards. You can also click **Ask** on the right of the tabs to open the **Desk Agent**, which answers the questions you ask most:

- **Who waits on me here?**
- **Which cards are over the SLA?** (past the stage's day target)
- **Whose scorecard is owed?** (a scorecard filed from **Scheduling** counts, as well as one filed on **Scorecards**)
- **How does each stage pass by group?**

You can also filter by score: **Excellent** (80% and up), **Good** (60 to 79%), **Fair** (40 to 59%), **Low** (under 40%) or **Not scored**. Search by name, email or skills.

### Other actions

- **Add candidates** — pick people from your database. They join the **New** stage.
- **Read by AI** — the AI gives an opinion on the board. It uses your AI quota.
- **Client update** — the shortlist as text you can paste to the client. Sebenza Hub doesn't send it for you.
- **Export CVs** — opens CV Exports with your selection already picked (Chapter 41).
- **Open in WhatsApp** — message a candidate on WhatsApp.

### Reading the board at a glance

The board tells you four things in 30 seconds:

1. **How healthy is this job?** 50 in New, 5 in Screening and none in Interview means screening is the bottleneck.
2. **Where are people stuck?** The **Stages** tab shows who's past the stage target.
3. **Where's your next placement coming from?** Strong cards in Offer are your next revenue. If that column is empty, so is your forecast.
4. **What's waiting on you?** Order by **Waiting on**, or use **Who waits on me here?**.

## 2. Set up and read Stages

### Your firm's stages

Your firm sets the stages for every board in **Settings → Pipeline → Pipeline Stages** (**Add Stage**). Only an owner or an admin can change them. Keep a stage name to 50 characters or fewer, or cards can't move to it.

Set the day targets in **Settings → Candidate XP → Stage SLA Timers**. Without them, nothing can be over the SLA. The two switches there, for warnings and escalation, are saved but don't send anything yet. See Chapter 8 for your firm's settings. The **Pipeline stages** field on a job's **Publishing** tab is only recorded on the posting for now. The board keeps your firm's stages.

### The Stages tab

Open the **Stages** tab to see how many candidates sit in each stage, how long they've been there, and who is past the stage's target. Use it every midday to nudge stuck candidates along.

![[recruiter-33-03-stages-tab.webp]]
*The Stages tab with day targets set. 1: a stage with someone past the target.*

## 3. Use Auto-Pilot with care

**Auto-Pilot** holds rules for this job that act when a card enters a stage, sits too long, or gets scored. Use it for repetitive moves, such as a reminder when someone sits in Screening too long.

1. Open the **Auto-Pilot** tab and click **New Rule**. To start from a ready-made rule, click **Templates** and **Use Template**.
2. Give the rule a name (for example "Fast-Track Top Talent") and say what it does.
3. Choose the trigger: **Time in Stage**, **Score Threshold**, **Stage Entry** or **Manual** (runs only when a team member starts it). Always pick a stage from the list. If you leave it empty, the rule runs on every stage.
4. Click **Next**, then **Add Action** and pick what happens, such as **Move to Stage**, **Send Email**, **Send WhatsApp**, **Add Tag**, **Notify Team**, **Add to Talent Pool** or **Hold for review (propose reject)**.
5. Click **Create Rule**. Each rule shows **Active** or **Inactive**, and you can switch it off at any time.

Good to know:

- **Time in Stage** is checked once a day, at about 07:30. It counts only candidates who enter the stage after the rule was switched on.
- **Notify Team** sends a notification in Sebenza Hub to the people you pick. If you pick nobody, the owner of the job gets it. It shows only your own words and doesn't name the candidate, so type the job title in the message.
- **A rule never rejects anyone.** **Hold for review** keeps the candidate in the same stage for you to decide. The board doesn't show the hold yet, so add a talent pool action and open the pool to see who was held.
- The bin deletes a rule at once, with no question and no undo.

**Why care matters:** a rule acts without asking you each time. A rule that messages candidates does it to everyone who meets the trigger. Start with reminders and team notifications. Add rules that message candidates only once you trust the trigger.

![[recruiter-33-04-auto-pilot-rules.webp]]
*The Auto-Pilot tab, with one rule on and one off. 1: New Rule.*

![[recruiter-33-05-rule-trigger.webp]]
*Step 2 of a new rule. 1: the trigger choices, here Time in Stage.*

![[recruiter-33-06-notify-team.webp]]
*Step 3 of the Stale Candidate Alert template. 1: the message. 2: who to notify. 3: Create Rule.*

Chapter 67 covers automation across the whole firm.

## The daily Pipeline routine

### Morning (15 minutes)

1. **Who waits on me here?** Act on each one: message, schedule, move or reject.
2. **Offer column.** Follow up with anyone who hasn't answered. Send any offer that's waiting on you.
3. **Interview column.** Confirm today's interviews. Make sure yesterday's scorecards are in (**Whose scorecard is owed?**).
4. **New column.** Review the top new applications by score. Move them to Screening or reject them.

### Midday (10 minutes)

5. **Over the SLA?** Check who's past the stage target on the **Stages** tab and nudge things along.

### End of day (10 minutes)

6. **Plan tomorrow.** Pick the five candidates who need you first thing.

About 35 minutes a day. Sourcing, client work and analytics fit around this routine, not instead of it.

## The Pipeline is the source of truth

A candidate's stage on the Pipeline is the **one record** of where they are. Don't keep parallel notes in spreadsheets or email. If a stage doesn't match reality, fix it. If your team uses stages differently, agree what each stage means.

## Related tools

- **Engagement** — how engaged each candidate is. Now on **AI Workbench → Engagement**.
- **Requirement Check** — finds requirements that shrink your candidate pool for no good reason. Now on **AI Workbench → Requirement Check** (Chapter 73). Run it on any job that's short of applicants.

## Pro tips

- **Time in stage is your key number.** A board full of 14-day-old cards means your process is stuck.
- **One stage per candidate.** Move people when reality moves. Don't move them early "just in case".
- **Reject with care.** Tell candidates when they're out. Ghosting hurts your reputation.
- **Walk the Pipeline in team meetings.** It's the most honest view of what's happening.
- **Work one job at a time.** Juggling six jobs at once is how candidates get forgotten.

## Checklist

- [ ] You've opened the Pipeline and switched between jobs
- [ ] You've moved a candidate from one stage to another
- [ ] You've decided whether **Ask before notifying** stays on
- [ ] You use **Who waits on me here?** every morning
- [ ] You've checked the **Stages** tab for anyone past the target
- [ ] You've set up one safe Auto-Pilot rule, such as a reminder
- [ ] You've run **Requirement Check** on any job short of applicants

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Pipeline board | Pipeline → Board |
| 2 | Stages and SLA | Pipeline → Stages |
| 3 | Firm-wide pipeline stages | Settings → Pipeline → Pipeline Stages |
| 4 | Auto-Pilot rules | Pipeline → Auto-Pilot |
| 5 | Engagement | AI Workbench → Engagement |
| 6 | Requirement Check | AI Workbench → Requirement Check |

## Next chapter

[[01 How-To Documents/recruiter/34-compare-candidates-and-vote-as-a-team|Chapter 34 — Compare candidates and vote as a team]]

## References

- [[02-concepts/application-lifecycle]] — Stage definitions
- [[01 How-To Documents/recruiter/08-set-your-firms-defaults|Chapter 8 — Set your firm's defaults]]
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/32-check-match-scores-and-verdicts|Chapter 32 — Check match scores and verdicts]]
- [[01 How-To Documents/recruiter/34-compare-candidates-and-vote-as-a-team|Chapter 34 — Compare candidates and vote as a team]]
- [[01 How-To Documents/recruiter/40-use-blind-hiring|Chapter 40 — Use blind hiring]]
- [[01 How-To Documents/recruiter/41-build-a-branded-cv-pack|Chapter 41 — Build a branded CV pack]]
- [[01 How-To Documents/recruiter/67-automate-your-daily-tasks|Chapter 67 — Automate your daily tasks]]
- [[01 How-To Documents/recruiter/73-use-the-advanced-ai-tools|Chapter 73 — Use the advanced AI tools]]
