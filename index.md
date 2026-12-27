---
title: "Wiki Index"
type: overview
created: 2026-04-06
updated: 2026-12-27
tags: [index, navigation]
status: active
---

# Wiki Index

> Last updated: 2026-12-27 (recruiter How-To notes synced to app commit `93beebaa7` on the default branch `claude/build-sebenza-hub-website-559Nz`; see [[Sync log]]) | Pages: 94 | Sources: 16 (+11 raw docs) | Presentations: 0 | How-To's: 3 manuals + 3 quick-starts | AI Features: 152 | Endpoints: 3,741 | Tables: 820+ (delta pending re-count) | Migrations: 87 (was 37, +50 in 2026-04-21 → 2026-05-06 window)

## Entities
- [[01-entities/sebenza-hub]] — Multi-sided recruitment & career SaaS platform (South Africa)
- [[01-entities/individual-user]] — Job seeker: search jobs, build skills, manage career
- [[01-entities/recruiter-user]] — Talent agency: source candidates, manage clients, earn placement fees
- [[01-entities/business-user]] — Employer / corporate HR: post jobs, hire, manage workforce
- [[01-entities/admin-user]] — Platform operator: configure features, monitor health, enforce compliance
- [[01-entities/offer-system]] — Full offer lifecycle: creation, approval chains, negotiation, compliance
- [[01-entities/screening-system]] — CV screening, chatbot, competency tests, background checks
- [[01-entities/linkedin-integration]] — OAuth, lead gen form sync, AI scoring, nurture sequences
- [[01-entities/community-learning-hub]] — Forum, mentorship, learning paths, skill verification, gamification
- [[01-entities/whatsapp-bot]] — "Linda" — AI-powered recruitment assistant via WhatsApp (20 admin tabs, 6 SA languages)
- [[01-entities/job-aggregation]] — External job aggregation via Adzuna and CareerJet APIs

## Concepts
- [[02-concepts/authentication]] — Passwordless magic-link login via Resend
- [[02-concepts/rbac]] — Role-based access control with 40+ granular permissions
- [[02-concepts/multi-tenancy]] — Organization-based data isolation for Recruiters and Businesses
- [[02-concepts/application-lifecycle]] — Full hiring pipeline: apply → screen → interview → offer → hire
- [[02-concepts/ai-features]] — OpenAI + Anthropic + Google Gemini powering matching, screening, interviews (83% of pages still untouched)
- [[02-concepts/compliance]] — POPIA, B-BBEE, Employment Equity (South African compliance)
- [[02-concepts/billing-system]] — 18 subscription plans, credits, usage metering, 157 seeded features
- [[02-concepts/whatsapp-integration]] — WhatsApp Business API: apply, campaigns, chatbots
- [[02-concepts/tech-stack]] — React + Express + PostgreSQL + Railway
- [[02-concepts/seo-strategy]] — SEO implementation (mature foundation) + content growth strategy
- [[02-concepts/public-help-pages]] — Public Watch Videos page (portal picker) and Knowledge Base Articles page (added 2026-12-21)

## Workflows
- [[03-workflows/individual-journey]] — Complete 57-feature journey: hiring + AI tools + learning + career dev + community
- [[03-workflows/recruiter-journey]] — Agency journey on the current side menu: recruitment path (Steps 1–10) + communication, analytics, compliance and brand tracks (updated 2026-12-27)
- [[03-workflows/business-journey]] — Complete employer journey: hiring + vendor management + workforce & HR + compliance
- [[03-workflows/admin-journey]] — Platform operator: 4 operations steps + 3 parallel tracks (AI governance, trust/safety, config)

## Procedures
- [[05-procedures/admin-whatsapp-command-center-setup]] — Admin runbook: connect Meta credentials, verify webhook, turn the bot on, configure flows/intents/templates, day-to-day operations across all 21 tabs
- [[05-procedures/admin-whatsapp-tab-reference]] — Tab-by-tab reference for all 21 Command Center tabs (layout, controls, metrics, when to use) + 8 hidden gems most admins miss
- [[05-procedures/admin-whatsapp-morning-routine]] — One-page printable: 5 checks in 10 minutes every morning, plus red-flag escalation table

## Sources
- [[09-sources/repo-audit-2026-04-07]] — Full codebase audit, 2026-04-07
- [[09-sources/features-inventory-2026-04-07]] — Platform feature inventory (325 pages, 3586 endpoints, 755 tables, 157 features)
- [[09-sources/individual-features-2026-04-07]] — 56+ Individual features detailed guide
- [[09-sources/recruitment-features-2026-04-07]] — 95+ Recruiter features detailed guide
- [[09-sources/ai-enhancement-opportunities-2026-04-07]] — AI enhancement audit (56 opportunities, 83% of pages lack AI)
- [[09-sources/seo-plan-2026-04-07]] — SEO strategy (target: 10K monthly organic visitors)
- [[09-sources/whatsapp-bot-training-manual-2026-04-07]] — WhatsApp bot operational manual v1 (20 admin tabs)
- [[09-sources/whatsapp-bot-training-manual-v2-2026-04-11]] — Linda — WhatsApp Bot Training Manual v2 (named persona, sentiment thresholds, screening modes, troubleshooting)
- [[09-sources/individual-journey-gap-analysis-2026-04-07]] — Journey gap analysis (40% coverage → 100% rewrite)
- [[09-sources/recruiter-journey-gap-analysis-2026-04-08]] — Recruiter journey gap analysis (60% coverage → 100% rewrite)
- [[09-sources/business-journey-gap-analysis-2026-04-08]] — Business journey gap analysis (65% coverage → 100% rewrite)
- [[09-sources/dashboard-layouts-2026-04-08]] — Dashboard layouts restructured to follow user journeys (223 total pages)
- [[09-sources/database-erd-2026-04-10]] — Full database ERD: 794 tables, 29 domains, 1208 FK relationships
- [[09-sources/sa-ai-policy-compliance-review-2026-04-11]] — SA National AI Policy compliance gap analysis (6 principles, 10 priority actions)
- [[09-sources/repo-sync-2026-04-20]] — 151-commit repo sync: WhatsApp AI Phase 0–6, Flow Builder maturation, POPIA AI-consent enforcement, 9-area Individual-dashboard de-hardcode, pay-equity rollout
- [[09-sources/repo-sync-2026-05-06]] — 325-commit repo sync (50 migrations): 30-day → 14-day trial system (Phases 7–10), pricing-tier overage billing, AI cost governance (gpt-4o default, kill switch, Spend Explorer, ZAR), iOS+Android mobile apps, Linda agent-runtime as the only path, Business–Recruiter Alignment Phase 1 (Brand Profile, Integrations API, Cost Centers, SCIM 2.0, Succession Planning, Vendor Performance), Recruiter public-profile expansion, CV Reviews saved snapshots, Interview Studio, Salary Calculator, KYC (Smile ID), domain verification

## Raw Source Documents
- `13-raw/data/features-inventory.md` — Platform feature inventory (325 pages, 3586 endpoints, 755 tables)
- `13-raw/articles/individual-features.md` — 56 Individual features detailed guide
- `13-raw/articles/recruitment-features.md` — 95+ Recruiter features detailed guide
- `13-raw/articles/ai-enhancement-opportunities.md` — AI enhancement audit (83% of pages lack AI)
- `13-raw/articles/seo-plan.md` — SEO strategy document
- `13-raw/articles/whatsapp-bot-training-manual.md` — WhatsApp chatbot training guide (v1)
- `13-raw/articles/whatsapp-bot-training-manual-v2.md` — Linda — WhatsApp Bot Training Manual v2
- `13-raw/articles/individual-journey-gap-analysis.md` — Individual journey coverage audit
- `13-raw/articles/dashboard-layouts.md` — Dashboard layouts (journey-aligned, all 4 dashboards)
- `13-raw/data/database-erd.md` — Complete database ERD (794 tables, every column and FK)
- `13-raw/articles/sa-ai-policy-compliance-review.md` — SA National AI Policy compliance review (Gazette 54477, 2026)

## Dashboards
- [[15-dashboards/individual-dashboard]] — 51 pages, journey-aligned sidebar (Hiring Path + Parallel Tracks)
- [[15-dashboards/recruiter-dashboard]] — Side menu of 5 top items + 9 groups (~35 pages), plus where the old pages went (updated 2026-12-17)
- [[15-dashboards/business-dashboard]] — 47 pages, journey-aligned sidebar (Hiring Path + Parallel Tracks)
- [[15-dashboards/admin-dashboard]] — 24 pages, journey-aligned sidebar (Operations Path + Parallel Tracks)

## How-To's
- [[01 How-To Documents/index]] — End-user how-to guides (one per user type)
- [[01 How-To Documents/individual/index]] — Individual (job seeker) how-to — all 24 chapters drafted (Ch 20 partial, blocked on Autopilot open question), plus a 5-minute Quick Start
- [[01 How-To Documents/individual/03.5-quick-start|Individual Quick Start (Ch 3.5)]] — your first 3 actions after onboarding
- [[01 How-To Documents/recruiter/03-find-your-way-around|Recruiter Chapter 3 — Find your way around]] — Home, the menu and your first three actions
- [[01 How-To Documents/corporate/03.5-quick-start|Corporate Quick Start (Ch 3.5)]] — your first 3 actions after org setup

## Standards
- [[04-standards/sa-national-ai-policy]] — Draft SA National AI Policy (Gazette 54477, 2026) — risk-based AI classification, 6 principles, recruitment = HIGH risk

## Comparisons
- [[06-comparisons/user-type-comparison]] — Side-by-side feature matrix across all 4 user types

## Decisions

## Tweets
- [[10-tweets/04-karpathy-llm-knowledge-bases]] — LLM-powered knowledge bases replace RAG at personal scale, @karpathy, 2026-04
- [[10-tweets/03-farzatv-farzapedia-personal-wiki]] — LLM compiles 2,500 personal notes into 400-article wiki for agent consumption, @FarzaTV, 2026-04
- [[10-tweets/02-explorax-20-agentic-skills]] — 20 reusable agentic skill files (.md) for Claude/ChatGPT/Gemini across writing, visual, research, video & coding, @exploraX_, 2026-04
- [[10-tweets/01-aiedge-claude-skills-guide]] — Claude Skills architecture: progressive loading, A/B testing, trigger optimisation, eval framework, @aiedge_, 2026-03
- [[10-tweets/05-coreyganim-hidden-claude-code-features]] — 10 hidden Claude Code features: Channels, /batch, Agent Teams, TaskCompleted hook, /loop + Skills, @coreyganim, 2026-04
- [[10-tweets/07-roundtablespace-debugging-methodology-prompt]] — 8-step systematic debugging methodology prompt (detective thinking, no hallucinated causes), @RoundtableSpace, 2026-03
- [[10-tweets/06-neilxbt-obsidian-claude-memory]] — Obsidian + CLAUDE.md as persistent memory layer for Claude Code (compounding knowledge flywheel), @neil_xbt, 2026-04
- [[10-tweets/09-nickspisak-claude-managed-agents]] — Claude Managed Agents public beta: Anthropic-hosted agent runtime (sandbox, session, MCP, per-tool permissions, $0.08/session-hr), @NickSpisak_, 2026-04-09
- [[10-tweets/08-aiedge-claude-obsidian-second-brain]] — Claude Code + Obsidian second-brain setup guide (Marp, Dataview, Web Clipper, qmd on top of Karpathy's schema), @aiedge_, 2026-04-09
- [[10-tweets/10-bloggersarvesh-claude-cowork-chief-of-seo]] — 20-prompt "Chief of SEO" audit library in Claude Cowork: GBP (8), website (5), backlinks (3), content (4) — maps 1:1 onto three Sebenza Hub SEO gaps, @bloggersarvesh, 2026-03-25
- [[10-tweets/11-shippernow-website-to-app]] — "Paste any URL → Claude Opus 4.7 builds you a mobile app" — competitive-landscape data point, skip-with-justification (no overlap with Sebenza Hub's recruitment domain), @shipper_now, 2026-04-29
- [[10-tweets/12-negligible-cap-anthropic-financial-templates]] — Anthropic ships 10 vertical agent templates for finance with $SPGI / $MCO partnerships — validates Sebenza Hub's vertical-AI bet and points to a "recruitment agent templates + named SA data partners" playbook, @negligible_cap, 2026-05-05

## Presentations

_(No presentations yet.)_

## Questions
- [[08-questions/how-to-full-review-2026-12-21]] — Open questions and app gaps from the full How-To review against app 442af88ec. Status: open
- [[08-questions/recruiter-business-relationship]] — How is the vendor relationship established? Status: partially resolved (medium confidence)
- [[08-questions/trust-tier-calculation]] — How are recruiter trust tiers calculated? Status: partially resolved (medium confidence)
- [[08-questions/subscription-plans]] — What are the 18 plans and their pricing? Status: partially resolved (pricing hints found)
- [[08-questions/ai-provider-selection]] — How is the AI provider selected per feature? Status: partially resolved (admin-configurable confirmed)
- [[08-questions/individual-training-manual-plan]] — Plan and outline for the Individual how-to guide. Status: in progress (Part 1 drafted)
