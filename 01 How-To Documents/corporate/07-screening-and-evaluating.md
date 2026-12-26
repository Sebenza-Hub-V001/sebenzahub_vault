---
title: "Chapter 7 — Screening and evaluating"
type: concept
created: 2026-04-26
updated: 2026-12-26
tags: [how-to, corporate, screening, screening-roles, screening-bot, video-interviews, scorecards, background-checks, ai-matching, batch-screening]
status: active
user-types: [business]
---

# Chapter 7 — Screening and evaluating

Once applications are landing in the pipeline (covered in [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6]]), the next job is to compress 100 applications into a shortlist of 10 with as little manual work as possible — and to get a defensible record of the decisions you made along the way. This is the densest chapter in the manual, because Sebenza Hub has more screening surface area than any other workflow. The features split cleanly into four groups, each handled in its own section below:

1. **AI matching and screening** — the match score and verdict on each application, and AI ranking against a screening role
2. **Configurable screening flow** — the per-role criteria (Screening Roles), the conversational Screening Bot, and AI insights on a candidate
3. **Interviews and scorecards** — live and on-demand video, plus the structured feedback form
4. **Verification** — third-party background checks before you make an offer

The pages you'll use, in the order you'll reach for them:

- **Screening Roles** ([https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles)) — the criteria the AI ranks candidates against, per role or role family. First set up around posting time (see [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5]]) and revisited from here as criteria evolve.
- **Screening Bot** ([https://www.sebenzahub.co.za/dashboard/business/screening-bot](https://www.sebenzahub.co.za/dashboard/business/screening-bot)) — a conversational pre-screen you send to candidates.
- **Video Interviews** ([https://www.sebenzahub.co.za/dashboard/business/video-interviews](https://www.sebenzahub.co.za/dashboard/business/video-interviews)) — live and on-demand (async) video interviews.
- **Scorecards** ([https://www.sebenzahub.co.za/dashboard/business/scorecards](https://www.sebenzahub.co.za/dashboard/business/scorecards)) — structured interview feedback against set criteria.
- **Background Checks** ([https://www.sebenzahub.co.za/dashboard/business/background-checks](https://www.sebenzahub.co.za/dashboard/business/background-checks)) — third-party verification before extending an offer.
- **The application pane** — opens from Applications or a Pipeline card. Its **Match** tab holds the AI match score and the verdict check.
- **The candidate record** — opens from Candidates. Its **AI** tab holds the AI insights on that person.

The **Screen & Evaluate** sidebar group also holds **Compare**, **Culture Fit**, **Tests**, **Test Library**, **Test Templates**, **Reference Checks** and **Blind Hiring**.

## 1. AI matching and screening

None of these features has its own sidebar item. You work with them from the application pane, the Applications inbox and Screening Roles.

### AI match score and the verdict check

**What this feature is.** Every application gets an **AI match** score, shown on its Pipeline card and in the Applications inbox. The **verdict check** goes further: it reads the application against the job's requirements and writes a verdict, showing how many requirements were met and whether any must-have was not met.

**Why it matters.** Match scores focus your attention on the right 10 of 200 candidates instead of forcing you to read all 200. The verdict gives you something defensible to show a hiring manager who asks "why is this candidate ranked higher than that one?". The AI similarity score is a guide; **the verdict is what counts**, and the decision is always yours.

**How to use it.** Open an application and go to the **Match** tab. Read **Why this score**, and click **Run the check** to run the verdict check if it hasn't run yet. The Applications inbox's **Verdicts** tab shows which jobs have applications not yet judged, or verdicts that are out of date. Run the check again after you change a job's requirements.

![[corporate-07-01-match-tab.webp]]
*The Match tab of an application. 1: Verdict check, one line for each requirement.*

### AI screening against a screening role

**What this feature is.** Inside a screening role, the AI ranks candidates against the role's criteria and gives each one an **Overall Score**, with **AI Reasoning**, any **Flags**, and whether they were **Knocked Out**.

**Why it matters.** Screening 300 CVs manually takes 10 hours; AI does it much faster and more consistently than any single recruiter. This is one of the biggest time-savers in the TA workflow. AI screening uses your plan's AI allowance; the Pricing page lists 50 AI candidate screenings a month on Starter and unlimited on Growth and above.

**How to use it.** Open a screening role (see section 2), add candidates, and click **AI Screen** for one candidate, **Bulk AI Screen** for many, or **Multi-Agent Screen**, where four AI agents each look at a different side of the candidate. The **Rankings** tab shows the ranked list. Override the rank where the reasoning misses context (e.g. an internal candidate the AI doesn't know is a strong fit because of context outside the CV).

![[corporate-07-02-rankings.webp]]
*The Rankings tab. 1: the score of the top candidate.*

### Batch screening

**What this feature is.** **Batch Screen** queues a screening run in the background for a whole screening role, and opens a batch job page where you watch it progress.

**Why it matters.** High-volume requisitions (call centres, graduate programmes, retail) bring 500+ applications. Batch screening turns a multi-day review into a short one. For corporate hiring, this is the feature that makes graduate-recruitment season feasible without doubling headcount.

**How to use it.** In a screening role, click **Batch Screen**. One run takes up to 50 candidates who haven't been screened yet; the message says how many went in and how many are still waiting. Press **Batch Screen** again once the run has finished to screen the rest. You land on the batch job's page ([https://www.sebenzahub.co.za/dashboard/business/batch-jobs](https://www.sebenzahub.co.za/dashboard/business/batch-jobs)) while it runs.

![[corporate-07-03-batch-screening.webp]]
*A finished batch screening job. 1: how many people have been screened.*

## 2. Configure the screening criteria

### Screening Roles

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles), in the **Screen & Evaluate** sidebar group.

**What it does.** A screening role holds the criteria the AI ranks and evaluates candidates against: must-have skills, nice-to-have skills, knockouts and scoring weights. Keep one per role family — Junior Engineering, Senior Engineering, Sales, Operations, Customer Support, Graduate Programme, etc. — so you're not redefining "what does a Senior Engineer screen for?" on every new req.

**Why it matters.** Without role-family criteria, every recruiter screens differently and the result is the wrong-people-advanced problem that destroys hiring-manager trust in the TA function. Centralising the criteria fixes this and makes the screening defensible: every screened candidate was ranked against the same criteria.

**How to use it.**

1. Click **Create Screening Role**, fill in the **Job title** and description, and click **AI generate criteria** for a first draft. Review the **Must-have skills**, **Nice-to-have skills**, **Knockouts** and **Scoring weights**, then click **Create role**.
2. Add candidates to the role — by hand, from your candidate pool, or by dropping CVs — and screen them (section 1). The role's tabs are **Candidates**, **Rankings**, **AI Insights** (recurring concerns across candidates) and **Activity**. From a candidate you can **Shortlist**, reject, **Add to talent pool** or add a note.
3. Revisit the criteria quarterly. Markets shift; what was a must-have a year ago may now be a nice-to-have, and the **AI bias check** on the job (Chapter 6) will tell you when a requirement is doing more harm than good.

![[corporate-07-04-screening-role.webp]]
*A screening role on the Candidates tab. 1: the screening buttons.*

### Screening Bot

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/screening-bot](https://www.sebenzahub.co.za/dashboard/business/screening-bot), in the **Screen & Evaluate** sidebar group. The page is called **AI Screening Bot**.

**What it does.** A conversational pre-screen that asks the questions you'd otherwise ask on a first phone screen (notice period, salary expectation, must-have qualifications, work eligibility, location), captures the answers and analyses them. You build the question sets on the bot's own **Templates** and **Questions** tabs; the other tabs are **Dashboard**, **Sessions**, **Campaigns**, **Leaderboard**, **Playbooks**, **Insights** and **AI Scripts**. Start one with **New Screening**, or create a **Self-Service Link** and send it to candidates.

**Why it matters.** Recruiter time spent on first phone screens is the single biggest time tax in volume hiring. The bot doesn't replace the phone screen for a senior or scarce-skill role — but for high-applicant-volume requisitions where most candidates fail on a basic must-have, it removes much of the work and surfaces the candidates worth a real call.

**When to use it.**

- Volume hiring where recruiter time on first screens is the bottleneck.
- Skip it for executive search and scarce-skill engineering — at that level the candidate experience is the recruitment, and a chatbot first-touch feels patronising.

The Pricing page lists the Screening Bot as basic on Starter and with custom flows on Growth and above.

![[corporate-07-05-screening-bot.webp]]
*The Sessions tab of the AI Screening Bot. 1: New Screening.*

![[corporate-07-06-screening-session.webp]]
*One finished screening, opened with the eye icon. 1: Score Breakdown.*

### AI insights on a candidate

**Where it lives.** On the **AI** tab of a candidate record (open one from **Candidates**). There is no standalone page.

**What it does.** Click **Generate insights** and the AI writes a fit read, skill gaps and career gaps for the candidate. Nothing is generated until you ask, because each run uses your AI allowance.

**When to use it.** When you open a candidate record after the first screen. It saves the recruiter and the hiring manager from re-reading the same CV across stages, which is what causes interviewer fatigue and inconsistent rating across a panel.

**A note on judgement.** AI insights, the Screening Bot and AI screening are good at narrowing 200 candidates to a shortlist of 20. They are not good at picking the one you should hire. Use them for the first kind of work; make the second yourself.

![[corporate-07-07-generate-insights.webp]]
*The AI tab of a candidate record. 1: Generate insights.*

![[corporate-07-08-ai-insights.webp]]
*The same tab after the AI has answered, with the fit read, skill gaps and career gaps.*

## 3. Interviews and scorecards

### Video Interviews

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/video-interviews](https://www.sebenzahub.co.za/dashboard/business/video-interviews), in the **Screen & Evaluate** sidebar group.

**What it does.** Creates and runs video interviews: **On-Demand (Async)**, where the candidate records answers to set questions in their own time, and **Live Interview**. The tabs are **Dashboard**, **Interviews**, **Live Rooms**, **Templates**, **Scorecards**, **Analytics**, **Intelligence**, **Rankings** and **Settings**. Each interview's detail has **Overview**, **AI Analysis**, **Evaluations**, **Notes** and **Collaboration**.

**Why it matters.** Async video is the cheapest way to get a structured first-round signal on a candidate without a recruiter on the call — useful for high-volume requisitions where 50 candidates need a basic communication and motivation check. Live video keeps the panel interview and its evaluations together in one place rather than scattered across recordings nobody can find.

**How to use it.**

1. Click **New Interview**. In **Create Video Interview**, optionally pick a template, enter the candidate's name and email, and choose the **Interview Type**: **Live Interview** or **On-Demand (Async)**. Set the duration, the date and time, retakes, the time limit per question and the **Complete by** date.
2. For on-demand interviews, the candidate records their answers and the recording lands on the interview. Reviewers watch in their own time and add their evaluation.
3. For live interviews, use the scheduled time and **Live Rooms**.
4. Pair video with a scorecard (next section). The recording is evidence; the scorecard is the structured judgement.

![[corporate-07-09-create-video-interview.webp]]
*A new video interview. 1: Interview Type.*

### Scorecards

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/scorecards](https://www.sebenzahub.co.za/dashboard/business/scorecards), in the **Screen & Evaluate** sidebar group.

**What it does.** Scorecards are the structured feedback form interviewers fill out against set criteria. Each criterion is rated from 1 (**Poor**) to 5 (**Excellent**), and each evaluation ends with a recommendation: **Strong Yes**, **Yes**, **No** or **Strong No**. The tabs are **Overview**, **Responses**, **Analytics**, **Calibration**, **Insights**, **Bias**, **Predictive**, **Live Cal.**, **360° Intel** and **Templates**.

**Why it matters.** Unstructured feedback ("seemed fine, would hire") is how hiring decisions become legally indefensible and how interviewers anchor on the wrong things. Scorecards force the interviewer to rate against the criteria that matter, give written rationale, and let the panel's verdict be compared rather than averaged in someone's head. They're also the input for the hiring-to-performance loop covered in [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13]].

**How to use it.**

1. Click **Create Scorecard** and add the criteria (**Add Criterion**) you want to rate: technical, behavioural, leadership. Five to eight criteria per scorecard works well. Start from **Templates** if one fits.
2. Interviewers file their scorecard after the interview. A scorecard filed from Scheduling or from the candidate's card counts either way.
3. Read the panel's results on **Responses** (filter by scorecard, recommendation, evaluator or score range). **Calibration** shows where interviewers score the same candidate differently. Disagreement (e.g., one Strong No on a panel of three Strong Yeses) is the conversation worth having before offering.

![[corporate-07-10-scorecard-responses.webp]]
*The Responses tab. 1: the score and the recommendation on each scorecard.*

**Standardise scorecards across the function.** Different scorecards for different recruiters or hiring managers means no useful comparison across hires. One scorecard per role family, used by everyone — TA-leader responsibility to enforce.

## 4. Verification

### Background Checks

**Where it lives.** [https://www.sebenzahub.co.za/dashboard/business/background-checks](https://www.sebenzahub.co.za/dashboard/business/background-checks), in the **Screen & Evaluate** sidebar group.

**What this feature is.** Background Checks is the page where you order verification on a candidate before extending an offer, and where the results, timestamps, and consent records are kept for audit. Checks run through **MIE**, the main supplier for most check types. The tabs are **Checks**, **Decisions**, **Disputes**, **Compliance**, **Re-screening**, **Documents**, **Packages**, **Providers**, **Settings**, **Insights** and **Campaigns**.

**Why it matters.** SA hiring at any scale needs verification — qualifications get embellished, criminal records get hidden, and the cost of a bad senior hire is far higher than the cost of the check. Doing it inside the platform keeps the consent record, the result, and the audit trail tied to the candidate, which is what you need when an EE audit asks "what verification did you do before this hire?" or when a regulator (financial-services FAIS, healthcare HPCSA) asks for the registered-professional check.

**How to use it.**

1. Click **New check** on the Background Checks page, or open an application, go to its **Background checks** tab and click **Request a check**. Pick the package. Each check shows its cost before you order.
2. Every check starts at **awaiting consent**. It is held until the candidate's POPIA consent is recorded against it, and the provider is only called after that. The platform does not message the candidate for you: get their consent, then record it.

![[corporate-07-11-check-awaiting-consent.webp]]
*A check that waits for the candidate. 1: the status, Awaiting consent.*

3. The provider runs the check. Turnaround varies: criminal record checks are typically 24–48 hours, qualification verification can take a week.
4. Each finding comes back as **Clear**, **Consider** or **Not verified**. A finding marked Consider needs a human decision before you proceed (the **Decisions** tab); the system does not auto-reject. If the candidate disputes a result, it goes to **Disputes**.

![[corporate-07-12-check-result.webp]]
*A check result. 1: a Consider finding. A person must decide what it means.*

5. The Audit Trail (covered in [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12]]) records who ordered the check, when consent was captured, and when the result returned.

**When to order.** At the offer stage, not at screening. Background checks cost real money — only run them on candidates you're seriously about to offer. For checks your sector requires earlier (regulated industries — financial services, healthcare, education), order earlier in the process; the cost is part of the cost of operating in those sectors.

**Privacy.** Results contain sensitive personal data. Don't export, don't email, don't store outside the platform.

**During the trial.** Background Checks have a per-trial cap of **2 checks**. After two, you'll be prompted to upgrade to a paid plan to run more. This protects against trial abuse — the verification API costs real money per call. The Pricing page lists background checks on Starter and above.

**POPIA reality.** Background checks are processing of personal information by an Operator on your behalf. The consent record on the candidate side is the part you have to do correctly, and the platform holds every check until that consent is recorded.

## How to combine the screening tools — a defensible sequence

For a typical mid-level corporate role, here's a sequence that combines the screening tools well:

1. **Applications** — review the inbox and run the verdict check on the job (section 1)
2. **Rank** — screen the strongest against a screening role, with **Batch Screen** for volume
3. **Converse** — send the Screening Bot to the top candidates, if the role suits it
4. **Hiring-manager shortlist review** — the hiring manager reviews the shortlist (with AI insights and verdicts, not raw CVs) and confirms who they want to interview. **Team votes** on the Pipeline keeps their view in the platform rather than in email.
5. **Video interview round** — on-demand for the volume cut (top 20 → top 8), live for the panel round (top 8 → top 3)
6. **Scorecards** — every interview leaves a scorecard. Compare them on **Responses** for the panel debrief.
7. **Background check** — only for the candidate(s) you're offering. Order at the offer-creation moment.

Each layer rejects a smaller, more carefully-selected portion of the funnel. By the time someone reaches a background check, you're confident enough to spend money on verification.

## Pro tips

- **Read AI screening outputs, don't worship them.** Override is always there. AI scores can be biased against unconventional career paths, gaps, and underrepresented backgrounds. Under POPIA (section 71), a decision about a person must not rest on an automated score alone. Your Diversity Analytics ([[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14]]) and the Pipeline's **Equity** tab show whether a stage is skewing demographics.
- **Don't rely on a single tool.** Chatbot alone is too thin (people game the question set). AI screening alone misses context the CV doesn't show. Scorecards alone miss verification. Combine.
- **Order background checks once, late.** Don't burn money checking everyone — only the people you're committed to offering. The exception is regulated sectors where the check is mandatory at shortlist, not at offer.
- **Audit your screening for bias quarterly.** If demographics drop sharply at one stage, that stage needs a closer look.
- **Keep Screening Roles fresh.** A quarterly review against the job's **AI bias check** is the difference between criteria that filter for fit and criteria that filter for "people who look like the last person we hired".

## Checklist

- [ ] Screening Roles are defined per role family
- [ ] The verdict check has been run on every live job, and re-run after requirement changes
- [ ] AI screening is being read on every shortlist; the override is being used where context warrants
- [ ] Batch Screen is in use on the high-volume requisitions (graduate programmes, call centres, retail)
- [ ] The Screening Bot is set up for volume requisitions; bypassed for executive search
- [ ] Video Interviews are paired with a scorecard for every round
- [ ] Scorecard templates exist per role family (and align to the Performance Management framework in Chapter 13)
- [ ] Background Checks are run before every offer; consent is recorded before any check runs
- [ ] AI insights are being used to compress re-reads, not to make decisions
- [ ] Diversity Analytics is reviewed quarterly to detect bias drift in the screening funnel

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Screening Roles | [https://www.sebenzahub.co.za/dashboard/business/screening-roles](https://www.sebenzahub.co.za/dashboard/business/screening-roles) |
| 2 | Screening Bot | [https://www.sebenzahub.co.za/dashboard/business/screening-bot](https://www.sebenzahub.co.za/dashboard/business/screening-bot) |
| 3 | AI screening (AI Screen, Bulk AI Screen, Multi-Agent Screen) | Screening Roles → a role |
| 4 | AI match score and verdict check | Application pane → Match; Applications → Verdicts |
| 5 | Batch screening | Screening Roles → a role → Batch Screen |
| 6 | AI insights on a candidate | Candidates → a candidate → AI |
| 7 | Video Interviews | [https://www.sebenzahub.co.za/dashboard/business/video-interviews](https://www.sebenzahub.co.za/dashboard/business/video-interviews) |
| 8 | Scorecards | [https://www.sebenzahub.co.za/dashboard/business/scorecards](https://www.sebenzahub.co.za/dashboard/business/scorecards) |
| 9 | Background Checks (per-check fees, trial cap of 2) | [https://www.sebenzahub.co.za/dashboard/business/background-checks](https://www.sebenzahub.co.za/dashboard/business/background-checks) |

## Next chapter

[[01 How-To Documents/corporate/08-interviewing|Chapter 8 — Interviewing]]

## References

- [[02-concepts/application-lifecycle]] — Candidate lifecycle and stage model
- [[02-concepts/ai-features]] — AI capabilities in screening
- [[02-concepts/compliance]] — POPIA, EE, and bias auditing context
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
- [[01 How-To Documents/corporate/06-receiving-applications|Chapter 6 — Receiving applications]]
- [[01 How-To Documents/corporate/08-interviewing|Chapter 8 — Interviewing]]
- [[01 How-To Documents/corporate/12-compliance-and-audit-trail|Chapter 12 — Compliance and audit trail]]
- [[01 How-To Documents/corporate/13-workforce-and-hr|Chapter 13 — Workforce and HR]]
- [[01 How-To Documents/corporate/14-analytics-and-reporting|Chapter 14 — Analytics and reporting]]
- [[01 How-To Documents/corporate/19-advanced-and-ai-orchestration|Chapter 19 — Advanced and AI orchestration]]
