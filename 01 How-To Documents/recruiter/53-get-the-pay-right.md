---
title: "Chapter 53 — Get the pay right"
type: concept
created: 2026-12-21
updated: 2026-12-21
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

Each problem row carries its fix: **Change the pay**, or **Edit the band** when the band itself is wrong (Chapter 51).

> [!screenshot] Screenshot needed: Offers Pay tab
> **Screen:** /dashboard/recruiter/offers?tab=pay
> **Show:** The **Pay** tab: the verdict, **The book's pay** card, and **Where each live offer sits** with demo offers on their band scales, one marked outside the band with **Change the pay** and **Edit the band**.
> **Highlight:** The row outside the band and its two buttons.
> **Data:** demo data only

At the foot, the **Pay tools** card lists the three tools. Click **Open the pay tools** to open them. They sit on three sub-tabs: **Benchmarking**, **Salary Calculator** and **Predictor**.

## Step 2 — Benchmark the role

**Benchmarking** (the **Salary Benchmarking** page) holds your market salary data for roles in South Africa. You add the numbers yourself, from your own data or a salary survey.

To add one, click **Add Benchmark** and fill in:

- **Job Title** (required), **Industry**, **Sub-Industry**, **Region** and **Experience Level** (Junior, Mid-Level, Senior or Executive).
- **Source** — Internal Data, Industry Survey or External API.
- **Salary Percentiles (ZAR Annual)** — the minimum, the 25th percentile, the **Median** (required), the 75th percentile and the maximum.
- **Sample Size** — how many salaries the numbers come from.

> [!screenshot] Screenshot needed: Add Benchmark
> **Screen:** /dashboard/recruiter/offers?tab=pay-tools&pay=benchmarking → Add Benchmark
> **Show:** The **Add Benchmark** form for a demo role: Job Title, Industry, Region, Experience Level, Source, and the five salary percentiles with a sample size.
> **Highlight:** The **Median** field.
> **Data:** demo data only

Then use the page's tabs:

| Tab | What it shows |
|---|---|
| **Ranges** | Market salary ranges for each role you track, from minimum to maximum |
| **Benchmarks** | Your benchmarks as a list, filtered by region and level |
| **Compare** | One offer against one benchmark: where the offer falls on the market range and its distance from the median |
| **Regional** | Median salaries across South African provinces |
| **Trends** | The average market median over time, once you have history |
| **Calculator** | A total compensation calculator: base, bonuses, equity and benefits |
| **Insights** | General suggestions on offer competitiveness |

The **Overall Competitiveness Score** at the top shows the share of your offers at or above the market median, against a target of 75%. Offers below the 25th percentile sit in the risk zone.

> [!screenshot] Screenshot needed: Benchmarking Compare
> **Screen:** /dashboard/recruiter/offers?tab=pay-tools&pay=benchmarking&bm=compare
> **Show:** The Benchmarking **Compare** tab with a demo offer and a benchmark picked, showing the **Market Position Analysis**: the offer's place on the range and its distance from the median.
> **Highlight:** The **Market Position Analysis**.
> **Data:** demo data only

## Step 3 — Work out take-home and cost to company

The **Salary Calculator (ZA)** uses the 2026/2027 tax year rates (1 March 2026 to 28 February 2027). It has three modes:

- **Gross → Net** — what the candidate takes home. Enter the **Monthly gross / basic (R)**, the candidate's age, medical aid members and dependants, and any retirement contributions, travel allowance, fringe benefits and annual bonus. You get the **monthly net take-home**, with PAYE, UIF, the medical credit, the effective and marginal tax rates and the bonus month.
- **Cost-to-Company** — what the client pays in total, including employer UIF, SDL, employer medical aid and pension.
- **Net → Gross** — when a candidate asks for a take-home number, enter the **Target monthly net (R)** to find the **Required gross**.

![[r-ch20-salary-calculator-gross-to-net.png]]

> [!screenshot] Screenshot needed: Salary Calculator, Gross to Net (r-ch20-salary-calculator-gross-to-net.png)
> **Screen:** /dashboard/recruiter/offers?tab=pay-tools&pay=calculator
> **Show:** The **Salary Calculator** in **Gross → Net** mode with a monthly gross entered and the take-home result, with PAYE, UIF and the medical credit shown.
> **Highlight:** The take-home figure.
> **Data:** demo data only

**Quote take-home, not gross.** South African candidates anchor on what lands in their account. Show the client the **Cost-to-Company** figure, so nobody is surprised by the employer's costs.

## Step 4 — Sense-check with the Predictor

The **Predictor** (**Offer Acceptance Predictor**) is an AI estimate of whether an offer will land. Because it sends offer details to an AI model, it sits behind a consent card. Read it and click **I Consent** to use it, or **Decline**. It never scores a person on a list.

To run a prediction, open **Predict**:

1. Pick an offer under **Quick-fill from existing offer**, or type the details.
2. Describe the candidate under **Candidate Profile** and the package under **Offer Details**. Add **Market Context** and any **Competing Offers** if you know them.
3. Click **Predict Acceptance**.

The result, **Will They Accept?**, shows a probability with its **Positive factors**, **Risk factors** and **Suggestions**.

> [!screenshot] Screenshot needed: Offer Acceptance Predictor result
> **Screen:** /dashboard/recruiter/offers?tab=pay-tools&pay=predictor → Predict
> **Show:** The **Predict** tab with a demo offer quick-filled and the **Will They Accept?** result: the probability, positive factors, risk factors and suggestions.
> **Highlight:** The probability.
> **Data:** demo data only

The Predictor has more tabs for deeper work: **Overview**, **Batch** (up to 10 offers at once), **What-If** (change salary, benefits or work arrangement and see the effect), **Negotiate**, **X-Ray**, **CTC Calc**, **Counter Intel** (what the candidate's current employer may counter with), **Insights**, **Analytics** and **History**.

Use it as a sense check, not a gate. You and the client make the decision.

## Step 5 — Compare offers side by side

Open the **Compare** tab to put two or three offers next to each other. Add an offer with **Compare** on its row in the Offers list, or pick a live offer in the picker. **Same role** shortcuts load up to three offers for one role at once.

- **Same role** — Compare shows the pay spread, who sits outside the band and by how much, and anyone under the minimum wage. A spread over 10% is a pay-equity question first, and **Open Compliance** takes you there (Chapter 52).
- **Different roles** — only the terms compare, not the packages.

The table shows only the terms where the offers differ, plus each offer's place in its band. What they agree on is one line. Nothing is scored and there is no winner. Click **Remove** to take an offer out.

> [!screenshot] Screenshot needed: Compare offers
> **Screen:** /dashboard/recruiter/offers?tab=compare
> **Show:** The **Compare** tab with two demo offers for the same role: the picker with their chips, the verdict on the pay spread, and the table of differing terms.
> **Highlight:** The verdict on the pay spread.
> **Data:** demo data only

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
