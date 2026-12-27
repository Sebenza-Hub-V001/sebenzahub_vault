---
title: "Chapter 53 — Get the pay right"
type: concept
created: 2026-12-21
updated: 2026-12-27
tags: [how-to, recruiter, offers, salary-benchmarking, salary-calculator, paye, acceptance-predictor, compare-offers]
status: active
user-types: [recruiter]
part: "Part 8 — Offer and place"
plan-chapter: 53
dashboard-path: /dashboard/recruiter/offers
---

# Chapter 53 — Get the pay right

Most offers that fail, fail on pay. This chapter shows you the tools that help you get the number right before you send it: the **Pay** tab, **Benchmarking**, the **Salary Calculator**, the **Predictor** and **Compare**.

## Where it lives

Open **Offers** in the side menu (Offer & Place): [https://www.sebenzahub.co.za/dashboard/recruiter/offers](https://www.sebenzahub.co.za/dashboard/recruiter/offers).

| Tool | Where | What it tells you |
|---|---|---|
| **Pay** | Offers → Pay | Whether every live offer is lawful and inside its band |
| **Benchmarking** | Offers → Pay → Open the pay tools → Benchmarking | What the market pays for a role |
| **Salary Calculator** | Offers → Pay → Open the pay tools → Salary Calculator | Take-home pay and cost to company, with South African tax |
| **Predictor** | Offers → Pay → Open the pay tools → Predictor | An AI estimate of whether an offer will land |
| **Compare** | Offers → Compare | Two or three offers side by side |

## Step 1 — Read the Pay tab

Open the **Pay** tab. It answers one question: is every live offer lawful and inside its band?

- The verdict at the top names any offer below the national minimum wage first, then any outside its band. If all is well, it says every live offer sits inside its band and above the floor.
- **The book's pay** sums it up: the typical place up the band, how many offers are **Below the minimum wage**, how many are **Outside the band**, and how many have **No template, so no band**.
- **Where each live offer sits** lists every live offer with its package, its band and its place in the band, from 0% (the band's lowest) to 100% (its highest). Offers under the floor come first, then those outside the band.

Each offer is checked against R30.23 an hour, or R5 241 a month, the national minimum wage from 1 March 2026.

Each problem row carries its fix: **Change the pay**, or **Edit the band** when the band itself is wrong (Chapter 51).

![[recruiter-53-01-offers-pay-tab.webp]]
*The Pay tab. 1: an offer above the top of its band. 2: the button that changes its pay.*

At the foot, the **Pay tools** card lists the three tools. Click **Open the pay tools** to open them. They sit on three sub-tabs: **Benchmarking**, **Salary Calculator** and **Predictor**.

## Step 2 — Benchmark the role

**Benchmarking** (the **Salary Benchmarking** page) holds your market salary data for roles in South Africa. You add the numbers yourself, from your own data or a salary survey.

To add one, click **Add Benchmark** and fill in:

- **Job Title** (required), **Industry**, **Sub-Industry**, **Region** and **Experience Level** (Junior, Mid-Level, Senior or Executive).
- **Source** — Internal Data, Industry Survey or External API.
- **Salary Percentiles (ZAR Annual)** — the minimum, the 25th percentile, the **Median** (required), the 75th percentile and the maximum.
- **Sample Size** — how many salaries the numbers come from.

Type the job title exactly as it is on your offers, because the page matches on the title. Type yearly amounts. The bin next to a benchmark deletes it at once, without asking.

![[recruiter-53-02-add-benchmark.webp]]
*The Add New Benchmark form. 1: Median, the one salary figure you must fill in.*

Then use the page's tabs:

| Tab | What it shows |
|---|---|
| **Ranges** | Market salary ranges for each role you track, from minimum to maximum |
| **Benchmarks** | Your benchmarks as a list, filtered by region and level |
| **Compare** | One offer against one benchmark: where the offer falls on the market range and its distance from the median |
| **Regional** | Median salaries across South African provinces |
| **Trends** | The average median for each industry you've added. **Salary Trend Over Time** stays empty for benchmarks you type in |
| **Calculator** | A total compensation calculator: base, bonuses, equity and benefits |
| **Insights** | General suggestions on offer competitiveness |

The **Overall Competitiveness Score** at the top shows the share of your offers at or above the market median, against a target of 75%. Offers below the 25th percentile sit in the risk zone.

Two things on this page aren't your own numbers, so don't quote them to a client: the line **3.2% vs last quarter**, and the percentages on **Insights**.

![[recruiter-53-06-benchmarking-compare.webp]]
*One offer against one benchmark on the Compare tab. 1: the offer. 2: the benchmark. 3: Market Position Analysis.*

## Step 3 — Work out take-home and cost to company

The **Salary Calculator (ZA)** uses the 2026/2027 tax year rates (1 March 2026 to 28 February 2027). It has three modes:

- **Gross → Net** — what the candidate takes home. Enter the **Monthly gross / basic (R)**, the candidate's age, medical aid members and dependants, and any retirement contributions, travel allowance, fringe benefits and annual bonus. You get the **monthly net take-home**, with PAYE, UIF, the medical credit, the effective and marginal tax rates and the bonus month.
- **Cost-to-Company** — what the client pays in total, including employer UIF, SDL, employer medical aid and pension.
- **Net → Gross** — when a candidate asks for a take-home number, enter the **Target monthly net (R)** to find the **Required gross**.

![[recruiter-53-03-salary-calculator.webp]]
*The calculator on Gross to Net. 1: the monthly take-home pay.*

**Quote take-home, not gross.** South African candidates anchor on what lands in their account. Show the client the **Cost-to-Company** figure, so nobody is surprised by the employer's costs.

## Step 4 — Sense-check with the Predictor

The **Predictor** (**Offer Acceptance Predictor**) is an AI estimate of whether an offer will land. Because it sends offer details to an AI model, it sits behind a consent card. Read it and click **I Consent** to use it, or **Decline**. It needs the Growth plan or higher. Leave out ID numbers, health details and other private facts.

To run a prediction, open **Predict**:

1. Pick an offer under **Quick-fill from existing offer**, or type the details.
2. Describe the candidate under **Candidate Profile** and the package under **Offer Details**. Add **Market Context** and any **Competing Offers** if you know them.
3. Click **Predict Acceptance**.

The result shows a percentage with **In Your Favour**, **Risk Factors** and **How to Improve Your Odds**. Each prediction uses one run of your plan.

![[recruiter-53-04-offer-predictor.webp]]
*A prediction for one offer. 1: the chance that the candidate accepts.*

The Predictor has more tabs for deeper work: **Overview**, **Batch** (up to 10 offers at once), **What-If** (change salary, benefits or work arrangement and see the effect), **Negotiate**, **X-Ray**, **CTC Calc**, **Counter Intel** (what the candidate's current employer may counter with), **Insights**, **Analytics** and **History**. **CTC Calc** still uses the 2024/25 tax rates, so use the Salary Calculator for any amount you tell a candidate.

Each offer also has its own **AI estimate** tab. It reads the terms of that offer only, and sends nothing about the candidate.

Use it as a sense check, not a gate. You and the client make the decision.

## Step 5 — Compare offers side by side

Open the **Compare** tab to put two or three offers next to each other. Add an offer with **Compare** on its row in the Offers list, or pick a live offer in the picker. **Same role** shortcuts load up to three offers for one role at once.

- **Same role** — Compare shows the pay spread, who sits outside the band and by how much, and anyone under the minimum wage. A spread over 10% is a pay-equity question first, and **Open Compliance** takes you there (Chapter 52).
- **Different roles** — only the terms compare, not the packages.

The table shows only the terms where the offers differ, plus each offer's place in its band. What they agree on is one line. Nothing is scored and there is no winner. Click **Remove** to take an offer out.

![[recruiter-53-05-compare-offers.webp]]
*Two offers for the same role on the Compare tab. 1: the spread in pay.*

## Pro tips

- **Benchmark before you propose.** Five minutes on the pay tools saves a doomed offer.
- **Keep your benchmarks fresh.** Add new numbers as you place, so your bands follow the market.
- **Answer a take-home ask with Net → Gross.** Never guess the gross.
- **Use the Predictor as a sense check, not a gate.**
- **Compare before a client meeting.** Two offers side by side make the case for a better package.

## Checklist

- [ ] The Pay tab shows no offer below the minimum wage
- [ ] Every live offer is inside its band, or has a reason
- [ ] The role is benchmarked
- [ ] You've briefed the candidate on take-home pay, not gross
- [ ] You've shown the client the **Cost-to-Company** figure
- [ ] You compared offers for the same role before sending

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | The book's pay against bands and the floor | Offers → Pay |
| 2 | Salary Benchmarking | Offers → Pay → Open the pay tools → Benchmarking |
| 3 | Salary Calculator (Gross → Net, Cost-to-Company, Net → Gross) | Offers → Pay → Open the pay tools → Salary Calculator |
| 4 | Offer Acceptance Predictor | Offers → Pay → Open the pay tools → Predictor |
| 5 | Compare offers | Offers → Compare |

## Next chapter

[[01 How-To Documents/recruiter/54-record-a-placement-and-track-your-fee|Chapter 54 — Record a placement and track your fee]]

## References

- [[02-concepts/compliance]] — Pay equity and the minimum wage
- [[01 How-To Documents/recruiter/50-create-and-send-an-offer|Chapter 50 — Create and send an offer]]
- [[01 How-To Documents/recruiter/51-write-offer-letters-and-templates|Chapter 51 — Write offer letters and templates]]
- [[01 How-To Documents/recruiter/52-approve-negotiate-and-check-an-offer|Chapter 52 — Approve, negotiate and check an offer]]
- [[01 How-To Documents/recruiter/54-record-a-placement-and-track-your-fee|Chapter 54 — Record a placement and track your fee]]
