---
title: "Chapter 40 — Use blind hiring"
type: concept
created: 2026-12-21
updated: 2026-12-21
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

At the top you'll find the **Active** switch and the **Save** button, then four summary cards: how many fields are **Hidden**, how many are **Visible**, your **Protection** percentage, and whether blind hiring is **Active** or **Inactive** with the preset in use.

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

2. Under **Configuration Scope**, choose **Organization-wide** (every job) or **Per Job**, and then pick the job.
3. Fine-tune the fields. Each group has a switch per field, plus **Hide All** and **Show All**. A hidden field shows a red **Hidden** badge.

| Group | Fields |
|---|---|
| **Personal Information** | Candidate Name, Profile Photo, Email Address, Phone Number, Address / Location, Social / Web Links |
| **Demographics** | Age / Date of Birth, Gender, Race / Ethnicity |
| **Education** | Institution Name, Graduation Year, Field of Study, Grade / GPA |
| **Professional** | Company Names, Job Titles, Certifications |

4. Turn on the **Active** switch at the top.
5. Click **Save**. One Save stores the switch, the scope and every field.

A hidden name is replaced with an anonymous ID, such as "Candidate #A7F2". Hiding the **Institution Name** reduces bias toward well-known universities.

To reuse your choices, click **Save as Preset**, give it a **Name** and **Description**, and click **Save**. Your own presets appear next to the built-in ones.

The **Live Note Debiaser** switch, under **Session Settings**, flags biased language as reviewers type their notes.

> [!screenshot] Screenshot needed: Blind hiring configuration
> **Screen:** /dashboard/recruiter/blind-hiring → Config
> **Show:** The Config tab with the **Quick Apply Preset** buttons, **Configuration Scope** set to Organization-wide, the Personal Information and Demographics groups with several fields marked **Hidden**, and the **Active** switch and **Save** button at the top
> **Highlight:** The **Active** switch and the **Save** button
> **Data:** demo data only

## 2. Preview what reviewers see

Open the **Preview** tab. It shows a sample profile side by side: **Original** on one side and **Anonymized** on the other, using your current settings. Hidden details show as "[redacted]", "[University]", "[Company]", "[Role]" or "[hidden]".

You can also test any text with the **Resume Anonymizer**:

1. Paste CV or profile text into **Original Resume / Profile Text**.
2. Click **Anonymize Resume**.
3. Read the **Anonymized Output** and the counts of **Names Removed**, **Locations Hidden** and **Companies Masked**.
4. Click **Copy** to copy the result, or **Clear** to start again.

![[r-ch17-blind-hiring-before-after.png]]

> [!screenshot] Screenshot needed: Blind hiring preview (r-ch17-blind-hiring-before-after.png)
> **Screen:** /dashboard/recruiter/blind-hiring → Preview
> **Show:** Blind Hiring on the **Preview** tab, showing the Original and Anonymized sample profiles side by side with personal details hidden, and the tab strip (Config, Preview, Reviews, AI Lab, Analytics, Comply, Audit).
> **Highlight:** The hidden fields on the anonymized profile.
> **Data:** demo data only

## 3. Review fairly

Open the **Reviews** tab.

1. Under **Select Job to Review**, choose the job.
2. The **Review Queue** lists candidates by anonymous ID with their skills. Each is **Pending**, **Scored** or **Revealed**.
3. Click **Review**. Score each part of the **Scoring Rubric** from 1 to 5, with a comment if you like:

| Criterion | Weight |
|---|---|
| Technical Skills | 30% |
| Relevant Experience | 25% |
| Problem Solving | 20% |
| Communication | 15% |
| Growth Potential | 10% |

4. Check the **Weighted Score** out of 5.0 and choose a **Recommendation**: **Strong Yes**, **Yes**, **Maybe**, **No** or **Strong No**.
5. Add **Notes**. If the debiaser spots a biased word, it suggests a better one. Click **Fix** to use it.
6. Click **Submit**.

Use **Compare** to see the scored candidates side by side.

> [!screenshot] Screenshot needed: Blind review
> **Screen:** /dashboard/recruiter/blind-hiring → Reviews → Review
> **Show:** The **Blind Review** dialog for an anonymous candidate: the five rubric criteria with 1 to 5 scores, the Weighted Score, the Recommendation choice and the Notes box with the **Live Debiaser ON** badge
> **Highlight:** The **Weighted Score**
> **Data:** demo data only

### Reveal an identity

Once a candidate is scored, you can reveal who they are.

1. Click **Reveal** on a scored row.
2. Type a **Reason (required)**. **Confirm** stays greyed out until you do.
3. Click **Confirm**.

A reveal is logged and can't be undone. The **Suggested Reveal Timing** card helps you decide when: **Reveal Now**, **Keep Blind** or **Wait**.

**Score first, reveal later.** Finish every blind review for the job before you reveal anyone.

## 4. Check for bias with AI Lab and Analytics

- **AI Lab → Language Bias Scanner** — paste a job ad or note and click **Scan for Bias**. It rates the risk (**Low Risk**, **Moderate** or **High Risk**) and suggests better words.
- **AI Lab → What-If Bias Estimator** — switch fields on or off and click **Estimate Impact** for an illustrative estimate of the effect.
- **AI Lab → Reviewer Blind Spot Profiles** — each reviewer's average score, consistency, panel agreement and reveals, marked **Lenient**, **Strict** or **Balanced**.
- **Analytics** — blind reviews, average score, reveal rate, identity fields hidden, review trends and an **Equity Snapshot**.

## 5. Show you're compliant

Open the **Comply** tab.

- **Compliance Dashboard** — an overall percentage across five frameworks: EEO, POPIA, GDPR, the SA Employment Equity Act and B-BBEE. Click **Report** for a summary, or **Export** to download it.
- **Adverse Impact Calculator (4/5ths Rule)** — enter the **Highest Group Selection Rate (%)** and the **Protected Group Selection Rate (%)**. A ratio under 80% points to potential adverse impact. Click **Record analysis** to keep the result.
- **Candidate Fairness Certificate** — click **Download PDF** to issue a **Fair Evaluation Certificate**, or **Copy Summary**.
- **Detailed Checklist** — what's in place for the SA Employment Equity Act, POPIA and B-BBEE.

> [!screenshot] Screenshot needed: Blind hiring compliance
> **Screen:** /dashboard/recruiter/blind-hiring → Comply
> **Show:** The Comply tab with the **Compliance Dashboard** ring, the **Adverse Impact Calculator (4/5ths Rule)** with demo rates and its result, and the **Candidate Fairness Certificate** preview with **Download PDF**
> **Highlight:** The calculator's result
> **Data:** demo data only

## 6. Read the audit

Open the **Audit** tab. The **Activity Log** records every change and reveal, with who did it and when.

1. Use **Filter** to pick an event type, such as **Identity Revealed**, **Config Updated** or **Bias Scan**.
2. Use **Date Range** (**All Time**, **7 Days**, **30 Days** or **90 Days**) and **Search**.
3. Entries load 50 at a time. Click **Load more** for older ones. Search covers the entries loaded so far.
4. Click **CSV** to download the log.

> [!screenshot] Screenshot needed: Blind hiring audit log
> **Screen:** /dashboard/recruiter/blind-hiring → Audit
> **Show:** The Audit tab with the Filter set to **Identity Revealed**, the Date Range set to 30 Days, and the Activity Log showing a few entries with their action badge, "by" a demo email and the date
> **Highlight:** The **Filter** and **CSV** button
> **Data:** demo data only

## Where blind hiring shows up

When blind hiring is on for a job:

- In **Applications**, names are hidden and the search matches job titles only (Chapter 31).
- On the **Pipeline**, cards hide names (Chapter 33).
- An open application says its identity is masked, and hidden fields read "withheld — blind hiring".
- **Duplicates** leaves those applications out, because linking them would reveal who they are.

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
- [ ] You've revealed an identity with a reason, after scoring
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
