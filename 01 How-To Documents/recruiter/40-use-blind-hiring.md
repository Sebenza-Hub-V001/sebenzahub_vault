---
title: "Chapter 40 — Use blind hiring"
type: concept
created: 2026-12-21
updated: 2026-12-27
tags: [how-to, recruiter, blind-hiring, bias, employment-equity, popia, compliance]
status: active
user-types: [recruiter]
part: "Part 6 — Screen and evaluate"
plan-chapter: 40
dashboard-path: /dashboard/recruiter/blind-hiring
---

# Chapter 40 — Use blind hiring

Blind hiring hides personal details, such as a candidate's name, photo, age, gender and race, while your team reviews them. People are then judged on their skills and experience, not on things that can trigger bias. This chapter shows you how to choose what to hide, preview what a reviewer sees, run a fair blind review, and read the audit.

## Where it lives

Open **Blind Hiring** in the side menu (Compliance & Governance): [https://www.sebenzahub.co.za/dashboard/recruiter/blind-hiring](https://www.sebenzahub.co.za/dashboard/recruiter/blind-hiring).

At the top you'll find the **Active** switch and the **Save** button, then four summary cards: how many fields are **Hidden**, how many are **Visible**, your **Protection** percentage, and whether blind hiring is **Active**, **Inactive** or **Not saved** with the preset in use.

**Nothing is hidden until you switch on Active and click Save.** Until then the last card says **Not saved**, and a yellow note says that applications still show every detail. The seven fields that show as hidden are only a suggestion.

![[recruiter-40-06-nothing-saved-yet.webp]]
*Before the first save. 1: the yellow note. 2: the Active switch, which starts off. 3: Save.*

The tabs are **Config**, **Preview**, **Reviews**, **AI Lab**, **Analytics**, **Comply** and **Audit**.

Blind hiring is on Growth and above.

## 1. Choose what to hide

Open the **Config** tab.

1. Under **Quick Apply Preset**, pick a starting point:

| Preset | What it does |
|---|---|
| **Full Blind** | Maximum anonymisation. Only skills and accomplishments are visible |
| **Semi-Blind** | Hides demographics and personal details. Shows qualifications |
| **Skills Only** | Only skills and experience bullets. All identity hidden |
| **SA Employment Equity** | Set up for South African employment equity |
| **POPIA Maximum** | Maximum data protection in line with POPIA |
| **B-BBEE Neutral** | Neutral screening that supports B-BBEE with merit-based assessment |

2. Under **Configuration Scope**, choose **Organization-wide** (every job) or **Per Job**, and then pick the job. **Save** doesn't work until you pick the job.
3. Fine-tune the fields. Each group has a switch per field, plus **Hide All** and **Show All**. A hidden field shows a red **Hidden** badge.

| Group | Fields |
|---|---|
| **Personal Information** | Candidate Name, Profile Photo, Email Address, Phone Number, Address / Location, Social / Web Links |
| **Demographics** | Age / Date of Birth, Gender, Race / Ethnicity |
| **Education** | Institution Name, Graduation Year, Field of Study, Grade / GPA |
| **Professional** | Company Names, Job Titles, Certifications |

4. Turn on the **Active** switch at the top. It starts off, also for a job without its own settings.
5. Click **Save**. One Save stores the switch, the scope and every field.

**Check Active before you save a setting for one job.** If it's off, every name on that job shows, even when the rest of the firm is blind.

**If you hide the name, hide the email address too.** An email address often contains the name. A warning above the fields reminds you. **B-BBEE Neutral** and **SA Employment Equity** leave the email address visible.

A hidden name is replaced with an anonymous ID, such as "Candidate #A7F2". Hiding the **Institution Name** reduces bias toward well-known universities.

To reuse your choices, click **Save as Preset**, give it a **Name** and **Description**, and click **Save**. Your own presets appear next to the built-in ones.

The **Live Note Debiaser** switch, under **Session Settings**, flags biased language as reviewers type their notes.

![[recruiter-40-01-config-tab.webp]]
*The Config tab. 1: the Active switch. 2: Save.*

## 2. Preview what reviewers see

Open the **Preview** tab. It shows a sample profile side by side: **Original** on one side and **Anonymized** on the other, using your current settings. Hidden details show as "[redacted]", "[University]", "[Company]", "[Role]" or "[hidden]".

You can also test any text with the **Resume Anonymizer**:

1. Paste CV or profile text into **Original Resume / Profile Text**.
2. Click **Anonymize Resume**.
3. Read the **Anonymized Output** and the counts of **Names Removed**, **Locations Hidden** and **Companies Masked**.
4. Click **Copy** to copy the result, or **Clear** to start again.

![[recruiter-40-02-preview-tab.webp]]
*The Preview tab, with the app's own sample profile. 1: the Anonymized side, as a reviewer sees it.*

## 3. Review fairly

Open the **Reviews** tab.

1. Under **Select Job to Review**, choose the job.
2. The **Review Queue** lists everyone who applied for that job, by anonymous ID. Each is **Pending**, **Scored** or **Revealed**.
3. Click **Review**. Read the skills, experience and education that your settings allow. The CV and the cover letter stay closed.
4. Score each part of the **Scoring Rubric** from 1 to 5, with a comment if you like. Every question starts on 3, so check all five:

| Criterion | Weight |
|---|---|
| Technical Skills | 30% |
| Relevant Experience | 25% |
| Problem Solving | 20% |
| Communication | 15% |
| Growth Potential | 10% |

5. Check the **Weighted Score** out of 5.0 and choose a **Recommendation**: **Strong Yes**, **Yes**, **Maybe**, **No** or **Strong No**.
6. Add **Notes**. If the debiaser spots a biased word, it suggests a better one. Click **Fix** to use it, then read the sentence again.
7. Click **Submit**. The applicant changes to **Scored**.

![[recruiter-40-07-review-queue.webp]]
*The Review Queue of a job with six applicants. 1: the job. 2: how many applicants. 3: Review.*

![[recruiter-40-03-blind-review.webp]]
*Scoring a candidate blind. 4: the Scoring Rubric. 5: the Weighted Score. 6: the Recommendation. 7: Fix a biased word. 8: Submit.*

A colleague can score the same applicant with **Edit**. It adds their own score and leaves yours as it is. The queue then has one row for each review. Everyone in the firm can see the stars as soon as a review is saved, so ask your team to score first and look at the other scores afterwards.

**Compare** on this tab doesn't open a comparison yet. To compare applicants, use [[01 How-To Documents/recruiter/34-compare-candidates-and-vote-as-a-team|Chapter 34]].

![[recruiter-40-08-reviews-tab.webp]]
*The Reviews tab after four reviews. 1: Suggested Reveal Timing. 2: the stars and Scored. 3: Edit. 4: Reveal.*

### Close the scoring with Reveal

When all the reviewers are done, **Reveal** closes the scoring for that applicant. **It doesn't show you the name.** To see names, follow the steps under "Show the names when the blind stage is over".

1. Click **Reveal** on a scored row.
2. Type a **Reason (required)**. **Confirm** stays greyed out until you do.
3. Click **Confirm**.

All the reviews of this applicant change to **Revealed**, and nobody can score them any more. A reveal is logged and can't be undone. The **Suggested Reveal Timing** card gives a hint: **Reveal Now** (4 or higher, from two or more reviews), **Keep Blind** (below 3) or **Wait**.

### Open the CV of one applicant

While the name is hidden, the CV and cover letter are closed. If you really need the CV:

1. Open the application and click **Reveal documents**.
2. Type a **Reason** and confirm. The reveal is recorded against your name.

The CV opens for you only, until you reload the page or sign out. A CV nearly always contains the name, so after this you know who it is. **Score first, reveal later.**

### Show the names when the blind stage is over

This is the only way to show the names:

1. Wait until everyone has finished scoring. This opens **every** applicant on the job, for the whole team.
2. On **Config**, choose **Per Job** and pick the job.
3. Switch **Active** off. For a job without its own settings, it's already off.
4. Click **Save**, also when Active was already off. The other jobs stay blind.

## 4. Check for bias with AI Lab and Analytics

- **AI Lab → Language Bias Scanner** — paste a job ad or note and click **Scan for Bias**. It rates the risk (**Low Risk**, **Moderate** or **High Risk**) and suggests better words.
- **AI Lab → What-If Bias Estimator** — switch fields on or off and click **Estimate Impact** for an illustrative estimate of the effect.
- **AI Lab → Reviewer Blind Spot Profiles** — each reviewer's average score, consistency, panel agreement and reveals, marked **Lenient**, **Strict** or **Balanced**.
- **Analytics** — blind reviews, average score, reveal rate, identity fields hidden, review trends and an **Equity Snapshot**. Reviews that were revealed don't count in the number of reviews or the average score. With only two or three people in it, the Equity Snapshot can give away who is who, so look at it after the scoring is done.

None of the AI Lab cards uses AI today. They work with fixed word lists and simple sums.

## 5. Show you're compliant

Open the **Comply** tab.

- **Compliance Dashboard** — an overall percentage across five frameworks: EEO, POPIA, GDPR, the SA Employment Equity Act and B-BBEE. Click **Report** for a summary, which you can export from that window. **Export** on the tab itself downloads the audit log. The labels only check your switches. A green label doesn't mean your firm complies with the law.
- **Adverse Impact Calculator (4/5ths Rule)** — enter the **Highest Group Selection Rate (%)** and the **Protected Group Selection Rate (%)**. A ratio under 80% points to potential adverse impact. Click **Record analysis** to keep the result.
- **Candidate Fairness Certificate** — click **Download PDF** to issue a **Fair Evaluation Certificate**, or **Copy Summary**. It's about your settings, not about one candidate, and it always says **Anonymized Blind Review**. Share it only when your team really scored blind.
- **Detailed Checklist** — what's in place for the SA Employment Equity Act, POPIA and B-BBEE.

![[recruiter-40-04-comply-tab.webp]]
*The Comply tab. 1: the 4/5ths rule result.*

## 6. Read the audit

Open the **Audit** tab. The **Activity Log** records every change to the settings and every reveal on the **Reviews** tab, with who did it and when. New scores aren't listed. A reveal of documents isn't listed here either. It's kept in the firm's own audit trail, which only owners and admins can open.

1. Use **Filter** to pick an event type, such as **Identity Revealed**, **Config Updated** or **Bias Scan**.
2. Use **Date Range** (**All Time**, **7 Days**, **30 Days** or **90 Days**) and **Search**.
3. Entries load 50 at a time. Click **Load more** for older ones. Search covers the entries loaded so far.
4. Click **CSV** to download the log.

![[recruiter-40-05-audit-tab.webp]]
*The Audit tab. 1: the Filter. 2: CSV.*

## Where blind hiring shows up

When blind hiring is on for a job:

- In **Applications**, names are hidden and the search matches job titles only (Chapter 31).
- On the **Pipeline**, cards hide names (Chapter 33).
- An open application says its identity is masked, and hidden fields read "withheld — blind hiring".
- **Duplicates** leaves those applications out, because linking them would reveal who they are.
- **Scheduling** still shows the real name and email. Book interviews after the blind stage, or ask someone who doesn't score to book them.

## Pro tips

- **Start with a preset.** **Semi-Blind** suits most roles. **SA Employment Equity** suits EE-focused hiring.
- **Hide the school, too.** University names drive a lot of hidden bias.
- **Agree when to reveal.** Decide as a team at which stage names come back, usually before interviews.
- **Run the 4/5ths check every quarter.** It's a quick early warning.

## Checklist

- [ ] You've picked a preset and chosen which fields to hide
- [ ] You've set the scope and turned blind hiring **Active**
- [ ] You've checked the **Preview**
- [ ] You've completed a blind review with the rubric
- [ ] You've switched blind hiring off for the job once everyone has scored
- [ ] You've checked the **Audit** log

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Presets, scope and hidden fields | Blind Hiring → Config |
| 2 | Preview and Resume Anonymizer | Blind Hiring → Preview |
| 3 | Blind reviews and reveals | Blind Hiring → Reviews |
| 4 | Bias scanner, estimator and reviewer profiles | Blind Hiring → AI Lab |
| 5 | Blind review analytics | Blind Hiring → Analytics |
| 6 | Compliance, 4/5ths rule and fairness certificate | Blind Hiring → Comply |
| 7 | Audit log | Blind Hiring → Audit |

## Next chapter

[[01 How-To Documents/recruiter/41-build-a-branded-cv-pack|Chapter 41 — Build a branded CV pack]]

## References

- [[02-concepts/compliance]] — POPIA and blind hiring
- [[01 How-To Documents/recruiter/31-work-your-applications-inbox|Chapter 31 — Work your applications inbox]]
- [[01 How-To Documents/recruiter/33-move-candidates-through-the-pipeline|Chapter 33 — Move candidates through the pipeline]]
- [[01 How-To Documents/recruiter/34-compare-candidates-and-vote-as-a-team|Chapter 34 — Compare candidates and vote as a team]]
- [[01 How-To Documents/recruiter/77-set-up-employment-equity|Chapter 77 — Set up employment equity]]
- [[01 How-To Documents/recruiter/41-build-a-branded-cv-pack|Chapter 41 — Build a branded CV pack]]
