---
title: "Chapter 73 — Use the advanced AI tools"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, ai-workbench, team-dna, panel-analysis, engagement-score, requirement-check, location-intelligence, batch-jobs]
status: active
user-types: [recruiter]
part: "Part 10 — Analytics and AI"
plan-chapter: 73
dashboard-path: /dashboard/recruiter/ai-toolbox
---

# Chapter 73 — Use the advanced AI tools

Some problems need more than a quick answer. Why does this team keep losing hires? Why do my interviewers disagree? Why won't this role fill? Is the talent even in that city? This chapter covers the bigger tools in the **AI Workbench** that answer those questions, plus **Batch Jobs**, where you watch long AI runs finish.

## Where it lives

All of these are tabs on **AI Workbench**, in the side menu under **Analytics & AI**: [https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox](https://www.sebenzahub.co.za/dashboard/recruiter/ai-toolbox).

| Tool | Tab | Use it when |
|---|---|---|
| **Team DNA** | **AI Workbench → Team DNA** | You take a brief and want to know what makes people succeed in that team |
| **Panel Analysis** | **AI Workbench → Panel Analysis** | Your interviewers disagree, or one scores very differently |
| **Engagement** | **AI Workbench → Engagement** | You want to know which candidates are cooling off |
| **Requirement Check** | **AI Workbench → Requirement Check** | One role isn't filling |
| **Location Intel** | **AI Workbench → Location Intel** | You're asked to fill a role in a place you don't know |
| **Batch Jobs** | **AI Workbench → Batch Jobs** | You started a big AI run and want to see how it's going |

Old links to Team DNA, Disagreements, Engagement, Requirement Check, Location Intel and Batch AI Jobs open the right tab.

The AI Workbench asks for your consent to AI processing the first time you open it. The quick tools and AI Intelligence are in [[01 How-To Documents/recruiter/72-use-the-ai-workbench-every-day|Chapter 72 — Use the AI Workbench every day]]. Predictive Hiring is in [[01 How-To Documents/recruiter/71-use-predictions-and-candidate-feedback|Chapter 71 — Use predictions and candidate feedback]]. For diversity analytics, see [[01 How-To Documents/recruiter/79-track-bbbee-and-diversity|Chapter 79 — Track B-BBEE and diversity]].

## 1. Team DNA: what makes a hire succeed

**AI Workbench → Team DNA** helps you understand what makes hires succeed in a team.

1. Open the **DNA Profiler** tool.
2. Fill in **Role to Fill**, **Team Description**, **Successful Past Hires**, **Team Culture** and **Current Challenges**.
3. Click **Build Team DNA Profile**.

The AI suggests what to look for in the next hire. Other Team DNA tools include **Candidate Match**, **JD Writer**, **Composition Map**, **Gap Analysis**, **Hiring Persona**, **Team Health** and **Retention Radar**.

Use it when taking a brief from a client, so you search for what really makes people succeed there.

![[r-ch26-team-dna-composition.png]]

> [!screenshot] Screenshot needed: Team DNA Composition Map (r-ch26-team-dna-composition.png)
> **Screen:** /dashboard/recruiter/ai-toolbox → **Team DNA** → **Composition Map**
> **Show:** The Team DNA tool list and a finished Composition Map for a demo team (team structure and archetypes).
> **Highlight:** The Composition Map tool.
> **Data:** demo data only

## 2. Panel Analysis: how your interviewers score

Open **AI Workbench → Panel Analysis**. It looks at how your interviewers score. Its tabs are **Command Center**, **Disagreements**, **Calibration**, **Consensus Sim**, **Score Normalizer**, **Transcript Analyzer**, **Panel Optimizer**, **Decision Matrix**, **Bias Detection**, **Debrief Guide**, **Questions** and **Effectiveness**.

It shows:

- **Each interviewer's scoring profile**, including a **Leniency Index** on **Calibration** (who always scores high or low).
- **Where panel members disagree**, and how often.
- **Bias patterns**, such as one interviewer scoring one group lower.

![[r-ch26-disagreement-scorecard-overlay.png]]

> [!screenshot] Screenshot needed: Panel disagreements (r-ch26-disagreement-scorecard-overlay.png)
> **Screen:** /dashboard/recruiter/ai-toolbox → **Panel Analysis** → **Disagreements**
> **Show:** The Panel Analysis tab strip and the Disagreements view comparing panel members' scores for one demo candidate.
> **Highlight:** The criterion where panel members disagree most.
> **Data:** demo data only

### Acting on what you find

**Calibration** ("Interviewer A always scores higher than the team"):

- Sit in on one of their interviews and talk about what they score on.
- Tighten the scorecard. Vague ratings cause most drift.
- Hold calibration sessions where everyone scores the same interview.

**Bias** ("Interviewer B scores women lower on average"):

- This is more serious. Discuss it privately, not in a team meeting.
- Don't assume it's deliberate. Many patterns are unconscious.
- Be specific about which scores show it. It's often "communication" or "culture fit".
- Track it monthly. Improvement is what matters.

In South Africa, bias in hiring is a legal issue as well as an ethical one, under the Employment Equity Act. Being able to show that you check for it protects you and your clients.

![[r-ch26-interviewer-effectiveness-scoring.png]]

> [!screenshot] Screenshot needed: Interviewer effectiveness (r-ch26-interviewer-effectiveness-scoring.png)
> **Screen:** /dashboard/recruiter/ai-toolbox → **Panel Analysis** → **Effectiveness**
> **Show:** Each demo interviewer's effectiveness results on the Effectiveness tab.
> **Highlight:** One interviewer's effectiveness score.
> **Data:** demo data only

Scorecards and video interviews have their own bias checks. See [[01 How-To Documents/recruiter/49-calibrate-scorecards-and-check-for-bias|Chapter 49 — Calibrate scorecards and check for bias]] and [[01 How-To Documents/recruiter/47-review-video-interviews|Chapter 47 — Review video interviews]].

## 3. Engagement: who is cooling off

**AI Workbench → Engagement** estimates how engaged a candidate is, from their last activity, application history, response pattern and pipeline stage, and flags **Drop-off Risk**. Its tabs are **Score**, **Bulk Score**, **Portfolio**, **Decay**, **Convo Intel**, **What-If**, **Message Lab** and **Coaching**.

Use it to triage: call the candidates whose engagement is slipping before they go quiet. **Message Lab** helps you write the message to send them. For a full plan, see [[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Chapter 89 — Stop candidates from going quiet]].

> [!screenshot] Screenshot needed: Engagement score
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=engagement → **Score**
> **Show:** The Engagement tab strip and a finished score for one demo candidate, with the Drop-off Risk shown.
> **Highlight:** The Drop-off Risk.
> **Data:** demo data only

## 4. Requirement Check: when one role is stuck

Open **AI Workbench → Requirement Check** for a job that isn't filling.

1. Add the job's requirements with **Manual Entry**, **Paste JD** or **AI Generate**.
2. Click **Run Comprehensive Analysis**.
3. Read the result tabs: **Overview**, **Bias**, **Compliance**, **Benchmark**, **Funnel**, **Personas**, **Readability** and **Intelligence**.

**Intelligence** gives the job an overall grade and a verdict: **Ready to Post**, **Minor Changes Needed**, **Major Changes Needed** or **Do Not Post**. **Overview** lists the **Flagged Requirements** that are too restrictive and suggests **AI-Optimized Requirements**, with a **Copy** button. You can switch a requirement off to see what changes.

It usually points to one of three things:

1. **The screening is too tight.** Relax a knock-out or the years of experience ([[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]).
2. **The role isn't competitive.** Talk to the client about the pay, the location or a nice-to-have requirement.
3. **The sourcing is too narrow.** Add channels, or search wider on Find Talent ([[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]).

![[r-ch25-source-quality-scoring.png]]

> [!screenshot] Screenshot needed: Requirement Check results (r-ch25-source-quality-scoring.png)
> **Screen:** /dashboard/recruiter/ai-toolbox → **Requirement Check**
> **Show:** A finished analysis with the result tabs (Overview to Intelligence), the **Flagged Requirements** list and the **AI-Optimized Requirements** card.
> **Highlight:** The Flagged Requirements list.
> **Data:** demo data only

## 5. Location Intel: check where the talent is

Open **AI Workbench → Location Intel** (headed **Location Intelligence**) before you promise to fill a role in a city you don't know. Its tabs are **Overview**, **Analyzer**, **Provinces**, **Cost Compare**, **Talent Map**, **Salaries**, **Relocation**, **Remote Ready**, **Migration**, **Zone Optimizer**, **Risk** and **Reports**.

The two you'll use most:

- **Talent Map.** Fill in the **Role / Job Title**, **Industry** and, if you like, the **Seniority Level**, then click **Analyze Talent Density**. It scores each province for that role and lists the top cities.
- **Analyzer.** Fill in the **Candidate Province** and **Job Province** (and cities if you know them), the **Work Model** (Fully Remote, Hybrid or Onsite) and the role, then click **Analyze Location Fit**. It tells you how well a candidate's location suits the job.

**Cost Compare** compares the cost of living between two cities, and **Salaries** gives salary estimates by province. Figures are AI estimates and reference data, so use them to plan the conversation, not as quotes. Results from **Analyzer**, **Provinces** and **Cost Compare** are kept on the **Reports** tab on this browser.

Location intelligence is on Growth and above.

> [!screenshot] Screenshot needed: Location Intel Talent Map
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=location → **Talent Map**
> **Show:** The Location Intelligence tab strip with **Talent Map** selected, a demo role and industry filled in, and the Province Talent Scores and top cities after **Analyze Talent Density**.
> **Highlight:** The top province in Province Talent Scores.
> **Data:** demo data only

## 6. Batch Jobs: watch big AI runs finish

Some AI work runs in the background, such as screening every candidate on a job at once. **AI Workbench → Batch Jobs** (headed **Batch AI Jobs**) is where you watch those runs.

### Start a batch

You start a batch from the page where the work lives. For example, on a screening role's candidate list, click **Batch Screen**. It queues up to 50 candidates who haven't been screened yet. If more are waiting, the message tells you how many: press **Batch Screen** again once this run has finished. The page then opens that batch for you.

### Follow its progress

1. Open **AI Workbench → Batch Jobs**. Each batch shows its name, its status (**Pending**, **Processing**, **Completed**, **Failed** or **Cancelled**), its type (such as **Bulk Screen** or **CV Export**), when it was created and finished, and a progress bar with how many items are done. The list updates on its own.
2. Click a batch to open it. You'll see how many items are **Completed**, **Failed** and **Remaining**, and an estimate of the time left while it runs.
3. Open the **Results** tab for the combined results, such as the score spread and top results, once it finishes. Open the **Items** tab to see each item, and filter by **All**, **Completed**, **Failed**, **Processing** or **Pending**.
4. If some items failed, click **Retry [number] Failed**.
5. To stop a batch that's still running, click **Cancel**.
6. To remove a finished batch from the list, click the bin icon. It's removed straight away.

A **CV Export** batch builds branded CV packs. Its page links to **CV Exports**, where you download the files ([[01 How-To Documents/recruiter/41-build-a-branded-cv-pack|Chapter 41 — Build a branded CV pack]]).

Before your first batch, the tab says **No batch jobs yet**.

> [!screenshot] Screenshot needed: Batch AI Jobs list
> **Screen:** /dashboard/recruiter/ai-toolbox?tab=batch
> **Show:** Two demo batches: one Bulk Screen batch Processing with its progress bar and a Cancel button, and one Completed with its summary numbers.
> **Highlight:** The progress bar of the processing batch.
> **Data:** demo data only

> [!screenshot] Screenshot needed: Batch job detail
> **Screen:** /dashboard/recruiter/batch-jobs/(a demo batch)
> **Show:** A finished demo Bulk Screen batch with the Completed, Failed and Remaining counts, the **Retry Failed** button, and the Items tab filtered to Failed.
> **Highlight:** The **Retry Failed** button.
> **Data:** demo data only

## Plans

Team DNA and panel calibration are on Growth and above. So is Location Intel.

## Pro tips

- **Run Team DNA when you take the brief**, not after the first shortlist fails.
- **Calibrate your panels every quarter.**
- **Fix the requirement, not the job ad.** A stuck role is usually one requirement too many.
- **Check the talent before you promise the client.**
- **Let a batch finish** before you start the same one again.
- **Never let an AI score decide.** Use it to point your attention.

## Checklist

- [ ] You've built a Team DNA profile for a client team
- [ ] You've checked your interviewers' scoring profiles
- [ ] You hold calibration sessions
- [ ] You check Engagement for candidates who are cooling off
- [ ] You run a Requirement Check when a role is stuck
- [ ] You check Location Intel before you take a role in a new area
- [ ] You know how to follow, retry and cancel a batch

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Team DNA | AI Workbench → Team DNA |
| 2 | Panel Analysis | AI Workbench → Panel Analysis |
| 3 | Engagement | AI Workbench → Engagement |
| 4 | Requirement Check | AI Workbench → Requirement Check |
| 5 | Location Intel | AI Workbench → Location Intel |
| 6 | Batch AI Jobs | AI Workbench → Batch Jobs |

## Next chapter

[[01 How-To Documents/recruiter/74-manage-consent-data-requests-and-retention|Chapter 74 — Manage consent, data requests and retention]]

## References

- [[02-concepts/ai-features]] — AI bias risks in screening and analysis
- [[02-concepts/compliance]] — Employment Equity legal context
- [[01 How-To Documents/recruiter/20-set-up-screening-for-a-job|Chapter 20 — Set up screening for a job]]
- [[01 How-To Documents/recruiter/29-find-new-talent|Chapter 29 — Find new talent]]
- [[01 How-To Documents/recruiter/41-build-a-branded-cv-pack|Chapter 41 — Build a branded CV pack]]
- [[01 How-To Documents/recruiter/49-calibrate-scorecards-and-check-for-bias|Chapter 49 — Calibrate scorecards and check for bias]]
- [[01 How-To Documents/recruiter/72-use-the-ai-workbench-every-day|Chapter 72 — Use the AI Workbench every day]]
- [[01 How-To Documents/recruiter/79-track-bbbee-and-diversity|Chapter 79 — Track B-BBEE and diversity]]
- [[01 How-To Documents/recruiter/89-stop-candidates-from-going-quiet|Chapter 89 — Stop candidates from going quiet]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
