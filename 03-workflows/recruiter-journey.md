---
title: "Recruiter Journey: The Complete Agency Experience"
type: concept
created: 2026-04-07
updated: 2026-12-27
tags: [workflow, recruiter, journey, placement, revenue, analytics, compliance, brand]
sources: [repo-audit-2026-04-07, recruitment-features-2026-04-07, recruiter-journey-gap-analysis, code-review-2026-12-17]
status: active
confidence: high
user-types: [recruiter]
dashboard-path: /dashboard/recruiter/*
---

# Recruiter Journey: The Complete Agency Experience

The complete experience of a recruitment agency on Sebenza Hub, from signup through sourcing, placing and building a sustainable agency. The **recruitment path** (Steps 1 to 10) is the main journey. **Parallel tracks** run alongside it: communication at scale, analytics, compliance and brand. They switch on at pressure points (candidates ghosting, an audit, a falling fill rate) and feed back into the path.

> **Updated 17 December 2026** against the app code. Since April, most single-purpose pages were folded into a small number of "book" pages with tabs. Old routes still work and redirect to the right tab. Routes below are under `/dashboard/recruiter/`.

```
                    ┌───────────────────────────────────────────────────┐
                    │           RECRUITMENT PATH (Steps 1–10)           │
                    │  Signup → Profile → Clients → Jobs → Source →     │
                    │  Screen → Interview → Offer → Place → Retain      │
                    └───────┬──────────┬──────────┬──────────┬──────────┘
                            ▼          ▼          ▼          ▼
      ┌────────────────┐ ┌───────────┐ ┌──────────┐ ┌──────────────┐
      │ Communication  │ │ Analytics │ │Compliance│ │Brand & Growth│
      │ & Automation   │ │ & AI      │ │& Govern. │ │              │
      └───────┬────────┘ └─────┬─────┘ └────┬─────┘ └──────┬───────┘
              └────────────────┼─────────────┼──────────────┘
                               ▼
                     ┌─────────────────────┐
                     │   Revenue Engine    │
                     └─────────────────────┘
```

## The side menu

| Group | Pages (route) |
|---|---|
| — | Home (`home`), Profile (`profile`), Team (`team`), Clients (`clients`), Manager Portal (`hiring-manager`) |
| Jobs & Sourcing | Jobs (`jobs`), Candidates (`candidates`), Talent Pools (`talent-pool`), Find Talent (`candidate-sourcing`) |
| Screen & Evaluate | Applications, Pipeline (`pipeline`), Tests (`tests`), Background Checks (`background-checks`) |
| Interview | Scheduling (`scheduling`), Interview Kits (`interview-kits`), Video Interviews (`video-interviews`), Scorecards (`scorecards`) |
| Offer & Place | Offers (`offers`), Placements (`placements`), Onboarding (`onboarding`) |
| Communication & Automation | Inbox (`unified-inbox`), Templates (`email-templates`), WhatsApp (`whatsapp-bot`), Chatbot (`chatbot`), Automation (`workflow-automation`) |
| Analytics & AI | Analytics (`analytics`), AI Workbench (`ai-toolbox`) |
| Compliance & Governance | Compliance (`compliance`), Equity (`ee-reports`), Blind Hiring, Approvals (`approval-workflows`) |
| Brand & Growth | Brand (`brand`), Job Boards (`job-board-integrations`), Marketing (`recruitment-marketing`) |
| Account | Wikis, Billing (`billing`), Settings (`settings`) |

## Plans

Free (R0), Starter (R999 a month), Growth (R2 499), Pro (R6 999) and Enterprise (R14 999). Annual billing is cheaper per month. Source: `client/src/data/plans.ts`. See [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits]].

---

## Step 1: Signup and the firm

```
Sign-up page: First Name, Surname, Email, POPIA consent → magic link
    ↓
/onboarding → choose "Recruiter / Agency"
    ↓
"What is the name of your recruitment firm?"
  ├─ Wrong role? → Back to choose your path (website only; the role locks
  │                once you set up, join or ask to join a firm)
  ├─ Firm already on Sebenza Hub? → Join this team / Ask to join (owner or admin approves)
  ├─ Invited? → Join
  └─ New firm → created; you are its owner
    ↓
Home (`home`) → Launch path: name your agency, verify WhatsApp number,
                post your first role, publish your card
```

The firm is the account: team, jobs, candidates and billing sit under it. See [[02-concepts/authentication]].

## Step 2: Profile and trust

```
Profile (`profile`)
  ├─ Agency → Details, Sectors, Fees, Transformation (B-BBEE certificate)
  └─ You → About (capacity & availability), Your card
       (the public card prints bio, specialisations, years, certifications,
        languages and the contact route; email and WhatsApp only after opt-in)
    ↓
Trust tier from 7 badges (records, not claims):
  Identity Verified · LinkedIn Verified · B-BBEE Certified · Client Endorsed ·
  Placement Proven (10 recorded placements) · Retention Star (85%+ past 90 days) ·
  Response Champion (80% of candidate messages in the app answered
  within 1 working day, 10 or more messages in 90 days)
  Bronze 0–2 · Silver 3–4 · Gold 5 · Platinum 6–7
```

The DNA Card, Reputation Score, Profile Coach and recruiter benchmark from the April version do not exist in the app.

## Step 3: Clients and terms

```
Clients (`clients`) → add a client, contacts, engagement terms
  (fee %, payment terms, exclusivity)
  Tabs include Board (old client-pipeline) and Calls (old call-notes)
    ↓
Fee %, terms and standard guarantee for the agency page: Profile → Agency → Fees
  (not copied to a placement, which starts at free replacement and 90 days)
```

## Step 4: Post jobs

```
Jobs (`jobs`) → Create job: Blank · From a template · Paste text (AI) · Sebenza DOCX · CSV / Excel
  Create pane: Role, Requirements, Pay & perks, Company & place, Getting there,
               Apply, Compliance, Publishing, Preview, History, Performance
    ↓
Publish sheet checks: compliance, approval (held for the team), plan cap, reference
    ↓
Jobs tabs: Postings, Board, Closing, Health, Reach, Held, Hygiene, Compliance,
           AI Writer, Screening (Screening Roles)
```

Screening questions on the Apply tab are recorded on the posting only. Candidates are not asked them at apply time today.

## Step 5: Source candidates

```
Warm to cold:
  Talent Pools (`talent-pool`) → Pools, Matches, Engagement, Outreach, Overlap,
                                  Consent, Contacts (Talent CRM), Re-Engagement
  Candidates → Rediscover (past candidates, Silver Medalists)
  Find Talent (`candidate-sourcing`) → Today, People (incl. LinkedIn leads),
        Search, Outreach, Referrals, Results, Market
```

"Rank with AI" is a help to look, never a gate. There is no AI lead score.

## Step 6: Screen and evaluate

```
Applications → Inbox, By job, Stalled, Verdicts, Duplicates, Sources, Consents, Notifications
Pipeline (`pipeline`) → one requisition at a time; Board, Stages, Compare,
                        Team votes, Auto-Pilot, Equity, Saved
Jobs → Screening → AI Screen, Bulk AI Screen, Multi-Agent Screen
Tests (`tests`) → competency tests, culture fit
Chatbot → Screening Bot
Background Checks (`background-checks`) → checks (MIE), References
Blind Hiring → hide identifying details
```

## Step 7: Interview

```
Scheduling (`scheduling`) → Today, Interviews, Booking links, Feedback, Results, Setup
Interview Kits (`interview-kits`) → kits linked to postings, AI Questions
Video Interviews (`video-interviews`) → async and live; Video Analysis
Scorecards (`scorecards`) → calibration, bias
Client feedback → Manager Portal → "Ask a client to review"
  (the reviewer needs a Sebenza Hub login; consented candidates only)
```

## Step 8: Make an offer

```
Offers (`offers`) → Offers, Approvals, Negotiations, Letters, Templates,
                    Compliance, Analytics, Activity, Compare, Pay
  ├─ Templates carry a pay band
  ├─ An offer must be approved before it is sent
  ├─ Minimum wage breach blocks the send
  ├─ Counters answered before the respond-by date
  └─ Pay: benchmarking, salary calculator (PAYE/UIF), predictor (AI consent)
    ↓
Accepted → "Create the placement" (opens Placements with the record slip filled from the offer)
```

## Step 9: Placement and revenue

```
Placements (`placements`) → Today, Placements, Money, Guarantees, Billings, Submissions
  ├─ Record a placement (fee, guarantee, start date)
  ├─ Recorded in error → Void placement (reason kept; leaves every count; only with no invoice or payment)
  ├─ Started ticks by itself on the start date; you raise the invoice yourself
  │    (Sebenza Hub records it but doesn't send it)
  ├─ Guarantee: free replacement, full refund, pro-rata credit or refund
  ├─ Check-ins at day 7, 30 and 60; Mark the guarantee passed / Record a fall-off
  └─ No accounting sync yet: compare Money with your own books each month
    ↓
Analytics → KPIs (placements, revenue, time to fill, funnel, team)
```

## Step 10: Ongoing relationship

```
Onboarding (`onboarding`) → templates, documents, check-ins, buddies, surveys
Talent Pools → Re-Engagement; Templates → Sequences; Marketing
Find Talent → Referrals (each referral reviewed for permission)
Analytics → Candidate NPS
```

---

# Parallel Tracks

## Track A: Communication and automation — "I'm drowning in admin"

| Pressure point | Where |
|---|---|
| Candidates going cold between stages | Pipeline quick filters; Templates → Sequences (pipeline-event email drips); AI Workbench → Engagement |
| Messages scattered across channels | Inbox: Email, SMS, WhatsApp, Bot Chats, Platform; Needs Attention, SLA Tracker |
| WhatsApp at scale | WhatsApp: connect your own number, Apply & QR, Outbound broadcasts (approved templates, consent, STOP) |
| Repetitive tasks | Automation: rules with triggers, actions, Wait / Delay, If/Else; Rapid Workflow |
| Candidate questions at all hours | Chatbot: Knowledge Base, Flows, Handoff Rules, Embed & Deploy |

See [[02-concepts/whatsapp-integration]].

## Track B: Analytics and AI — "Am I performing well?"

| Pressure point | Where |
|---|---|
| "Why is this role taking so long?" | Analytics → Pipeline; AI Workbench → Requirement Check; Analytics → Predictive |
| Inconsistent interview panels | AI Workbench → Panel Analysis; Scorecards → Calibration, Bias; Equity → Diversity Analytics |
| Proving value to a client | Analytics → KPIs; Candidate NPS |
| Preparing faster | AI Workbench → AI Intelligence (summaries), Team DNA, Predictive Hiring |

AI output is a help to look, never a decision. See [[02-concepts/ai-features]].

## Track C: Compliance and governance — "The audit is next month"

| Pressure point | Where |
|---|---|
| EE report due | Equity: Workforce Profile (EEA2), Income (EEA4), Action Plans, Compliance |
| POPIA access or erasure request | Compliance → DSARs (30 days; erasure cannot be undone) |
| Retention | Compliance → Retention (nightly 04:15 SAST; call notes count only) |
| Breach | Compliance → Breaches (72 hours) |
| Fee dispute | Compliance → Audit Trail; Approvals → Audit; Offers → Activity |
| Client B-BBEE evidence | Equity → B-BBEE → Placements, Report |

See [[02-concepts/compliance]].

## Track D: Brand and growth — "I need more candidates and clients"

| Pressure point | Where |
|---|---|
| Candidates should find you | Brand (brand page) → Career Site; Job Boards (Pnet, Adzuna, CareerJunction, Careers24, CareerJet, plus others; LinkedIn listings not available) |
| New city or sector | AI Workbench → Location Intel; Find Talent → Market; Marketing |
| Referrals and goodwill | Find Talent → Referrals; Video Analysis → Coaching report; Background Checks → References |

---

## Supporting infrastructure

- **Billing** (`billing`) — plan, payment, invoices and usage. See [[02-concepts/billing-system]].
- **Settings** (`settings`) — team and roles, integrations (calendar, Slack, WhatsApp), notifications (email and push).
- **Team** (`team`) — members and invitations.

## Key touchpoints with other user types

| Stage | Interacts with |
|---|---|
| Candidate sourced | Individual job seekers |
| Job posted for a client | Business hiring teams |
| Candidate shared with a client | Client reviewer (with a login, consented candidates only) |
| Offer extended | Individual (candidate) and client (approval) |
| Placement recorded | Client (invoice) |
| Platform moderated | Sebenza Hub admin team |
| WhatsApp | Meta WhatsApp Business (agency's own number) |

## References

- [[01 How-To Documents/recruiter/index]] — The Recruiter Training Manual built on this journey
- [[02-concepts/application-lifecycle]] — Pipeline stages
- [[02-concepts/ai-features]] — AI tools for recruiters
- [[02-concepts/compliance]] — POPIA, B-BBEE, Employment Equity
- [[02-concepts/whatsapp-integration]] — WhatsApp Business API
