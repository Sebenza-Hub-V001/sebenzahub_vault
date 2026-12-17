---
title: "Recruiter Dashboard"
type: entity
created: 2026-04-08
updated: 2026-12-17
tags: [dashboard, recruiter, agency, layout]
sources: [dashboard-layouts, code-review-2026-12-17]
status: active
user-types: [recruiter]
dashboard-path: /dashboard/recruiter/*
---

# Recruiter Dashboard

**File:** `client/src/pages/dashboard/recruiter/RecruiterDashboard.tsx`
**Route:** `/dashboard/recruiter/*`
**Menu:** 5 top items plus 9 groups, about 35 pages. Most old single-purpose pages are now tabs on a "book" page, and their old routes redirect there.

> Updated 17 December 2026 against the code. The April version listed 101 separate pages in a Recruitment Path → Parallel Tracks → Supporting layout. That layout is gone.

See [[03-workflows/recruiter-journey]] for the full journey with scenarios.

---

## Top of the menu

| Page | Route |
|------|-------|
| Home | `/dashboard/recruiter/home` |
| Profile | `/dashboard/recruiter/profile` |
| Team | `/dashboard/recruiter/team` |
| Clients | `/dashboard/recruiter/clients` |
| Manager Portal | `/dashboard/recruiter/hiring-manager` |

## Jobs & Sourcing

| Page | Route |
|------|-------|
| Jobs | `/dashboard/recruiter/jobs` |
| Candidates | `/dashboard/recruiter/candidates` |
| Talent Pools | `/dashboard/recruiter/talent-pool` |
| Find Talent | `/dashboard/recruiter/candidate-sourcing` |

## Screen & Evaluate

| Page | Route |
|------|-------|
| Applications | `/dashboard/recruiter/applications` |
| Pipeline | `/dashboard/recruiter/pipeline` |
| Tests | `/dashboard/recruiter/tests` |
| Background Checks | `/dashboard/recruiter/background-checks` |

## Interview

| Page | Route |
|------|-------|
| Scheduling | `/dashboard/recruiter/scheduling` |
| Interview Kits | `/dashboard/recruiter/interview-kits` |
| Video Interviews | `/dashboard/recruiter/video-interviews` |
| Scorecards | `/dashboard/recruiter/scorecards` |

## Offer & Place

| Page | Route |
|------|-------|
| Offers | `/dashboard/recruiter/offers` |
| Placements | `/dashboard/recruiter/placements` |
| Onboarding | `/dashboard/recruiter/onboarding` |

## Communication & Automation

| Page | Route |
|------|-------|
| Inbox | `/dashboard/recruiter/unified-inbox` |
| Templates | `/dashboard/recruiter/email-templates` |
| WhatsApp | `/dashboard/recruiter/whatsapp-bot` |
| Chatbot | `/dashboard/recruiter/chatbot` |
| Automation | `/dashboard/recruiter/workflow-automation` |

## Analytics & AI

| Page | Route |
|------|-------|
| Analytics | `/dashboard/recruiter/analytics` |
| AI Workbench | `/dashboard/recruiter/ai-toolbox` |

## Compliance & Governance

| Page | Route |
|------|-------|
| Compliance | `/dashboard/recruiter/compliance` |
| Equity | `/dashboard/recruiter/ee-reports` |
| Blind Hiring | `/dashboard/recruiter/blind-hiring` |
| Approvals | `/dashboard/recruiter/approval-workflows` |

## Brand & Growth

| Page | Route |
|------|-------|
| Brand | `/dashboard/recruiter/brand` |
| Job Boards | `/dashboard/recruiter/job-board-integrations` |
| Marketing | `/dashboard/recruiter/recruitment-marketing` |

## Account

| Page | Route |
|------|-------|
| Wikis | `/dashboard/recruiter/wiki` |
| Billing | `/dashboard/recruiter/billing` |
| Settings | `/dashboard/recruiter/settings` |

---

## Where the old pages went

Old routes still work. They redirect to a tab on one of the pages above.

| Old page (route) | Now at |
|---|---|
| Predictive Hiring (`predictive-hiring`) | AI Workbench → Predictive Hiring |
| Team DNA (`team-dna`), Panel Analysis (`disagreements`), Location Intel (`location-intel`) | AI Workbench tabs |
| Rapid Workflow (`rapid-workflow`) | Automation → Rapid Workflow |
| KPI Dashboard (`kpi-dashboard`) | Analytics → KPIs |
| Candidate NPS (`feedback`) | Analytics → Candidate NPS |
| Submissions (`submissions`) | Placements → Submissions |
| Reference Checks (`reference-checks`) | Background Checks → References |
| Referrals (`referrals`) | Find Talent → Referrals |
| Audit Trail (`audit-trail`) | Compliance → Audit Trail |
| B-BBEE (`bbbee`), Diversity Analytics (`diversity`) | Equity tabs |
| Career Site (`career-site`) | Brand → Career Site |
| Sequences (`sequences`) | Templates → Sequences |
| Platform inbox (`inbox`) | Inbox → Platform |
| WhatsApp Apply, WA Campaigns (`whatsapp-apply`, `whatsapp-campaigns`) | WhatsApp |
| AI JD Writer (`ai-writer`), Screening Roles (`roles`) | Jobs → AI Writer, Screening |
| Offer Letters (`offer-letters`), Negotiations (`offer-negotiation`) and the other offer pages | Offers tabs |
| Client Pipeline (`client-pipeline`), Call Notes (`call-notes`) | Clients → Board, Calls |
| Talent CRM (`talent-crm`), Re-Engagement (`re-engagement`) | Talent Pools → Contacts, Re-Engagement |

## References

- [[03-workflows/recruiter-journey]] — Full journey with scenarios
- [[01-entities/recruiter-user]] — Entity page with data model
