---
title: "Chapter 5 — Uploading or building a CV"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, individual, cv, resume-upload, ai-parsing, skill-inference, soft-skills, cv-builder, cv-templates, cv-insights, batch-tailor, job-radar, interview-prep, sa-readiness]
status: active
user-types: [individual]
---

# Chapter 5 — Uploading or building a CV

Your CV is the single most important thing on your profile. Sebenza Hub does not replace it with the platform's profile fields — it works *alongside* it. Recruiters look at both. Some employers will only ever read the CV file itself. So before you do anything else in Part 2, you need a CV in the system.

This chapter walks you through six features that work together the moment you put a CV into the platform: the upload itself, the parser that reads it, the skill inference that fills in what you left out, the soft-skills detection that adds what you can't articulate yourself, the in-app CV Builder (the **CV Templates** page) for designing the look, and the profile record that all of it flows into.

## A word on your profile before we start

Everything in this chapter writes into your Profile — the core record Sebenza Hub keeps about you.

### Profile Management — _Tier: see Pricing_

**What this feature is.** Your profile is the home-base record holding your personal details, contact info, role preferences, documents, and privacy settings. It's not a separate thing you set up once and forget — every feature downstream of this chapter (matching, search, applications, AI tools) reads from it.

**Why it matters.** Without a complete profile, nothing else on the platform works. Recruiters can't find you. The AI has nothing to reason over. Applications go out half-filled. This is why profile editing is free on every plan — the cost of a half-complete profile is borne by you in missed roles, not by Sebenza Hub.

**How to use it.** You already filled in the basics during onboarding (Chapter 3). You'll revisit your Profile (sidebar **Home & Profile → Profile**) at [https://www.sebenzahub.co.za/dashboard/individual/profile](https://www.sebenzahub.co.za/dashboard/individual/profile) throughout your time on the platform — whenever you change phone number, move cities, finish a qualification, or shift what kind of role you're chasing. For this chapter you don't need to do anything in Profile directly — uploading a CV (and confirming the overwrite prompt) populates most of what's missing automatically.

## Decide which route you're on

Pick one:

| If… | Take this route |
|-----|-----------------|
| You already have a recent CV in PDF or Word format | **Upload route** (Step 1A) |
| You have an old CV that's badly out of date | **Upload route, then heavily edit in My CVs** |
| You don't have a CV at all | **Build route** (Step 1B) |
| Your CV is in a format you're embarrassed by | **Upload route, then redesign it on the CV Templates page** |

Both routes take 10–20 minutes. The build route takes longer but produces a more polished result. The upload route is faster and lets the AI parser populate your profile fields automatically.

## The My CVs page at a glance

Open **My CVs** from the sidebar (**Home & Profile → CVs & Letters**): [https://www.sebenzahub.co.za/dashboard/individual/cvs](https://www.sebenzahub.co.za/dashboard/individual/cvs)

Whichever route you take below, you'll land here either before or after. The page is a hub, not just a list — it shows stats across all your CVs and gives you AI tools that work *over* the CVs you've already saved:

- **Stat cards** — Total CVs, Default CV, Avg. Completeness across all CVs, and Last Updated. A quick way to spot a stale CV before a recruiter does.
- **Toolbar** — the buttons under the stat cards:
  - **Upload Resume** — asks whether to replace your profile, then opens the **Upload Resume (AI Powered)** dialog on this page (Step 1A below)
  - **Build CV** — opens the **Build CV Manually** wizard to create a CV from scratch (Step 1B below)
  - **Compare CVs** — side-by-side comparison (shows once you have two or more CVs)
  - **Insights** — the **CV Insights & Analytics** dialog: section completeness, skills distribution, experience timeline, and improvement suggestions (Step 4)
  - **Batch Tailor** — generates up to five tailored CV variants in one go from a list of job titles and descriptions (Step 4)
  - **Job Radar** — scans active jobs on the platform and shows how well each one matches a CV (Step 4)

  Insights, Batch Tailor and Job Radar only appear once you have at least one CV.
- **Search, sort and filter** — under the **Your CVs** divider, with a grid or list view.
- **CV cards** — every saved CV shown with a completeness score, key facts, a **Preview** button, an **AI Tools** button, and a "…" menu containing **Edit**, **Duplicate**, **Rename**, **Set as Default**, **Job Radar**, **Interview Prep**, **SA Readiness**, **Version History**, and **Delete**.

> [!screenshot] Screenshot needed: My CVs page
> **Screen:** /dashboard/individual/cvs
> **Show:** The My CVs page with the four stat cards (Total CVs, Default CV, Avg. Completeness, Last Updated), the toolbar buttons (Upload Resume, Build CV, Compare CVs, Insights, Batch Tailor, Job Radar) and two CV cards below the Your CVs divider
> **Highlight:** The toolbar buttons
> **Data:** demo data only

Steps 1–3 below get a CV into the system. Step 4 is where the hub features earn their place.

## Step 1A — Upload an existing CV

### Resume Upload — _Tier: see Pricing_

**What this feature is.** Resume Upload lets you drop an existing PDF or Word CV straight into your profile. The file is stored, indexed, and used as source material for everything downstream — parsing, matching, AI review, applications.

**Why it matters.** Most South African job seekers already have a CV on their phone or hard drive. Forcing you to retype it by hand would kill the session. Upload is free on every plan so that even a casual first-time visitor can get real value within 30 seconds of landing on the platform.

**How to use it.**

1. Either click **Upload Resume** on My CVs, or open the **Upload Resume** page directly: [https://www.sebenzahub.co.za/dashboard/individual/resume-upload](https://www.sebenzahub.co.za/dashboard/individual/resume-upload) and click **Upload New Resume**.
2. Before the upload box opens, the platform asks: *"Replace Profile Information?"* This is important — read the next paragraph before answering.

> [!screenshot] Screenshot needed: Replace Profile Information prompt
> **Screen:** /dashboard/individual/cvs → Upload Resume
> **Show:** The "Replace Profile Information?" confirmation with its warning text and the two buttons "No, keep my current profile" and "Yes, replace my profile"
> **Highlight:** Both buttons
> **Data:** demo data only

3. Drag and drop your CV file, or click to browse. PDF, DOC and DOCX files up to 10 MB are supported. If you have one PDF that holds your CV, ID and certificates together, use the **Use Smart Document Upload** link in the upload box instead (Chapter 7).

![[ch05-resume-upload-dialog.png]]

4. Watch the progress bar. Parsing happens asynchronously: the file is uploaded to a queue, the AI parser picks it up, and the page polls for status every couple of seconds. The status messaging walks you through the phases — drafting, validating, scoring, finalising — so you can see the work in flight rather than staring at a silent spinner. Most CVs finish in 30–60 seconds; very long CVs can take a minute or two.

**The "Replace Profile Information?" prompt.** *Yes, replace my profile* is the right answer if your uploaded CV is a true reflection of who you are right now. The platform will delete your existing work experience, education and skills entries and rebuild them from the CV — the warning says this cannot be undone. If you've already entered partial data during onboarding and the CV doesn't include something you typed in (a side project, a recent qualification), choose *No, keep my current profile* — the platform will still parse the CV and save it as a new CV in My CVs, but your profile fields stay untouched. You can mix and match later inside Profile.

**Either way, you get a new CV card.** Every upload is saved as a CV in My CVs, named after the full name on the CV (for example *"Your Name's CV"*) or the file name.

**Re-uploading the same file is fast.** The platform recognises a file it has already processed and reuses the previous AI analysis instead of re-running the parse — you'll see a *"Resume already processed"* message.

Once the file lands and parsing completes, three AI features fire automatically — you don't start them, they start themselves. The next three sections describe what they do while you watch the progress messages.

### AI Resume Parsing — _Tier: see Pricing_

**What this feature is.** AI Resume Parsing takes your uploaded resume and extracts structured data — name, contact, experience, education, skills, certifications, languages, references — then pre-populates your profile fields with what it found. Everything downstream depends on this being clean.

**Why it matters.** Manual data entry is the single biggest reason users abandon onboarding. Parsing compresses a 30-minute setup into 30 seconds, and every AI feature that comes later — matching, screening, career coaching — depends on having structured data to reason over. A great CV in PDF form is useless to the matching engine until it's parsed into fields.

**How to use it.** It runs as soon as the upload completes. When it finishes you'll see *"Resume parsed successfully"* and the results appear under the upload box in cards: **Personal Information**, **Work Experience**, **Technical Skills**, **Soft Skills**, **Education**, **Certifications**, **Languages**, **Other Information** and **References** (only the cards the parser found data for). **Always review the parsed results before continuing.** AI parsers are good but not perfect. Common mistakes to watch for:

- Job titles that combine two roles into one
- Dates parsed from a different format than yours expected
- Skills added too aggressively — things you only mentioned in passing
- Past employers misspelled or truncated

The results cards are read-only. Fix anything wrong straight away: edit the new CV from its card menu (**Edit**) in My CVs, and edit your Profile tabs if you chose to replace your profile. Catching mistakes now is much easier than finding them later.

> [!screenshot] Screenshot needed: Parsed resume results
> **Screen:** /dashboard/individual/resume-upload (after a successful upload)
> **Show:** The "Resume parsed successfully" message and the results cards below it: Personal Information, Work Experience, Technical Skills, Soft Skills, Education
> **Highlight:** The Personal Information and Work Experience cards
> **Data:** demo data only

Re-uploading the exact same file reuses the earlier result, so if the parsing was poor, fix the fields by editing rather than uploading the same file again.

### AI Skill Inference — _Tier: see Pricing_

**What this feature is.** Skill Inference reads the experience descriptions on your CV and infers the skills you never explicitly listed. "Managed a team of 8" becomes *leadership*, *performance management*, *coaching*. "Built and deployed a pricing model" becomes *Python*, *statistics*, *business modelling*. Inferred skills are saved on the CV alongside the skills you listed yourself.

**Why it matters.** Candidates systematically under-list their own skills — either because they assume the obvious ones don't count or because they can't name what they do. Inference surfaces the hidden strengths and lifts your match scores against jobs you'd otherwise never have appeared in. This is the single biggest reason your match scores will go up on Day 2 vs Day 1.

**How to use it.** It runs automatically as part of parsing. After the upload completes, check the **Skills** card on your Profile's **Personal Info** tab (if you chose to replace your profile) and the **Skills** step of the new CV (card menu → **Edit**). Most skills will be correct, a few will be wrong or too generous. Remove anything you can't honestly back up in an interview. Leaving bad skills on your profile is how you get matched into roles you'll fail at.

### Soft Skills Detection — _Tier: see Pricing_

**What this feature is.** Soft Skills Detection is a separate analysis that reads your CV content, self-descriptions, and any cover letter text to detect soft-skill signals — communication, collaboration, initiative, resilience, adaptability. It produces a soft-skills profile that sits alongside your technical skills.

**Why it matters.** South African recruiters increasingly screen for culture fit, and most candidates describe their soft skills badly or not at all. Detection evens the playing field — introverts, non-native English speakers, and people who find self-promotion uncomfortable don't lose roles on writing skill alone. The soft-skills profile is what recruiters see in the "beyond the CV" section of your record.

**How to use it.** Like skill inference, it runs automatically as part of parsing. The results show in the **Soft Skills** card under the upload box, each skill with the evidence the AI found for it, and they are saved on the new CV. Review them the same way — keep the accurate ones, remove anything you can't support with a concrete example.

## Step 1B — Build a CV from scratch (or redesign one you uploaded)

### CV Creation & Editing — _Tier: see Pricing_

**What this feature is.** The in-app CV Builder is two surfaces working in lockstep. **My CVs** ([https://www.sebenzahub.co.za/dashboard/individual/cvs](https://www.sebenzahub.co.za/dashboard/individual/cvs)) is where the *content* lives — sections, bullets, dates, skills. The **CV Templates** page ([https://www.sebenzahub.co.za/dashboard/individual/cv-templates](https://www.sebenzahub.co.za/dashboard/individual/cv-templates)), headed *"Design your CV"*, is where the *look* lives — design, accent colours, fonts, density, export. Content stays in sync between the two, as the page itself says.

**Why it matters.** Serious job seekers apply to 20–50 roles with different emphasis — a generalist CV underperforms a tailored one every time. The Free plan gives you one CV because that's all a casual visitor needs. The moment you find yourself rewriting your CV for a specific role, you've hit the natural upgrade trigger — Starter allows 5 CVs, Growth and above are unlimited.

**How to use it.**

1. Open **My CVs**: [https://www.sebenzahub.co.za/dashboard/individual/cvs](https://www.sebenzahub.co.za/dashboard/individual/cvs). Click **Build CV** in the toolbar. The **Build CV Manually** wizard opens with seven steps: **Personal Info**, **About Me**, **Work Experience**, **Skills**, **Education**, **Other Info** and **Review**. The wizard starts empty — fill it in step by step. **Full Name** is the only required field.

![[ch05-cv-builder-personal-info.png]]

2. On the **Review** step, click **Create CV**. The new CV appears as a card on the My CVs grid alongside any others.
3. Open the **CV Templates** page (sidebar **Home & Profile → CV Templates**): [https://www.sebenzahub.co.za/dashboard/individual/cv-templates](https://www.sebenzahub.co.za/dashboard/individual/cv-templates) — to design the look. The page has three tabs across the top:
   - **Design** — 15 designs: 5 **Standard** and 10 **Role-specific** (described below)
   - **Content** — choose which sections show on this CV and in what order
   - **Favourites** — up to 5 saved looks you can reapply to any CV
4. On the Design tab, pick the CV you're working on from the **CV** picker, then pick a design. Click **Tweaks** in the header to refine it (accent colour, font, layout). The preview updates live.
5. Use the **Export** menu in the header when you're done: **PDF (A4)**, **Word (.docx)**, or **Print**.

> [!screenshot] Screenshot needed: CV Templates design tab
> **Screen:** /dashboard/individual/cv-templates → Design
> **Show:** The "Design your CV" header with the Tweaks and Export buttons, the Design / Content / Favourites tabs, the CV picker and the design picker showing the Standard and Role-specific groups, and the live CV preview
> **Highlight:** The design picker groups and the Export button
> **Data:** demo data only

#### Standard designs — five safe choices

The Standard group is the safe choice. Five clean designs that work for almost any role. Pick the one that matches the kind of role you're going after, **not** the role you have today.

| Design | Layout | When to pick it |
|--------|--------|-----------------|
| **Professional** | Single column, conservative and printable, big name at the top | Finance, legal, government, corporate roles where conservatism is a virtue |
| **Modern** | Two-column with a sidebar and accent-bar section titles | Tech, marketing, startups — anywhere a small visual lift helps |
| **Creative** | Editorial-style layout with display serif headings | Design, advertising, media — roles where voice and storytelling matter |
| **Minimalist** | Restrained and typographic, lots of whitespace, no decoration | Senior roles, consulting, anywhere "let the content speak" reads as confident |
| **Executive** | Dark-rail layout with metrics front and centre | Senior management, board appointments, leadership tracks |

#### Role-specific designs — ten role-native layouts

The Role-specific group is for when a Standard design feels too generic for the kind of work you do. Each one is a deliberately styled layout that mimics a document a hiring manager in that field already recognises. Use these when you want the format itself to signal that you understand the world you're applying into. Role-specific designs use their own colours, so the accent swatches are locked on them.

| Design | Suited for | What makes it different |
|--------|------------|-------------------------|
| **Boardroom Dossier** | Executive | Commanding, quiet dark-rail typography for senior leadership, board appointments, C-suite dossiers |
| **The Ledger** | Senior Professional | Double-ruled financial styling with tabular numbers — a CA(SA) or senior finance professional's calling card |
| **README.md Terminal** | Mid-Career Specialist | IDE-inspired monospace layout for engineers and specialists who think in Markdown |
| **Gazette Record** | Government | Government-gazette serif styling for public-service, municipal and DPSA applications |
| **Patient Chart** | Healthcare / Education | Clinical folder aesthetic for healthcare, education and care professionals |
| **Safety Placard** | Trades | Hi-vis trade-card layout for artisans, electricians, plumbers and skilled trades |
| **Polaroid Lookbook** | Graduate | Cork-board polaroid spread for graduates and early-career creatives |
| **Till Receipt** | Retail / Services | Receipt-style monospace layout for retail, hospitality and services |
| **ID Card · Pictograms** | General Worker | ID-card plus pictogram abilities layout for general workers and operators |
| **Reference Booklet** | Domestic | Handwritten-feel booklet layout for domestic workers, drivers and childminders |

The role-specific designs are the biggest reason to spend ten minutes on the CV Templates page rather than emailing the same generic Word doc to every recruiter. A trades CV that looks like a hi-vis safety placard cuts through visual noise on a foreman's screen in a way no generic template will.

#### Tweaks — the look layer

Click **Tweaks** in the header (on the Design tab) to open the Tweaks bar and personalise the look without leaving the page:

- **Accent** — colour swatches, each a primary and secondary colour pair (locked on role-specific designs)
- **Font** — one typeface, or turn on **Pair two** to choose a separate heading and body font
- **Layout** — **Density** (compact, normal, spacious), **Corners** (sharp, soft, rounded), **Rules** (hairline, thick, none), plus **Show photo** and **Dark header** (only on designs that support it)

Tweaks save automatically and follow the CV around, so the same CV always looks the same when you reopen it.

> [!screenshot] Screenshot needed: Tweaks bar
> **Screen:** /dashboard/individual/cv-templates → Design → Tweaks
> **Show:** The open Tweaks bar with the Accent swatches, the Save Current Look button, the Font picker with Pair two, and the Layout controls (Density, Corners, Rules, Show photo, Dark header)
> **Highlight:** The Save Current Look button
> **Data:** demo data only

#### Favourites — save a look once, reuse it

If you build five tailored CVs for five role types, you don't want to reset the colours and font every time. Once you have a look you like, click **Save Current Look** in the Tweaks bar, give it a name, and click **Save look** — it goes into the Favourites tab (up to 5). Apply it to any other CV in one click. This is what makes per-role tailoring fast instead of fiddly.

#### Content tab — what's on the CV vs what's in the file

The Content tab (*"Tailor what's on this CV"*) controls which sections appear on the rendered CV and in what order. The 14 sections are: Header & Contact, Work Experience, Education, Professional Summary, Skills, Certifications, Languages, References, Projects, Volunteering, Awards, Memberships, Courses, and Hobbies & Interests. Header & Contact, Work Experience and Education are required; the rest are optional and can be reordered or hidden per CV. You can also add **Custom sections** — free-form blocks unique to this CV. Hiding a section doesn't delete the data — it just keeps it off this particular CV, so you can have a "compliance-heavy" CV and a "front-of-house" CV from the same underlying record.

#### Export

The **Export** menu (in the page header) produces three outputs:

- **PDF (A4)** — full-fidelity rendering. This is the file you attach to applications.
- **Word (.docx)** — an editable Word document. Useful when a recruiter asks for "the Word version" or runs the CV through a system that prefers Word input.
- **Print** — opens the browser print dialog for hard copies.

Exported files are named after you, in lowercase with hyphens and ending in "-cv" (for example *your-name-cv.pdf*), so every CV you send arrives under your own name.

## Step 2 — Save with a clear filename

Once your CV is built or uploaded, give it a name in My CVs that you'll recognise three months from now:

- ✅ "Standard CV — 2026"
- ✅ "Senior PM — Cape Town"
- ✅ "Tech-focused — Modern template"
- ❌ "CV"
- ❌ "Resume final final v2"

My CVs keeps a version history per CV (card menu → **Version History**), so you can see older iterations of the same CV and restore one — but a clear name still saves you time when you're choosing which one to attach to an application. Rename a CV any time from its card menu (**Rename**).

## Step 3 — Create a second CV (paid tiers)

If you're applying to more than one type of role, create a second CV tailored to the second type. This is where the CV Creation & Editing metering kicks in — see Pricing for the exact CV count on each tier.

Example setup for a mid-career candidate with multiple CVs available:

- **CV 1** — your default, broad-coverage version
- **CV 2** — emphasises your individual contributor work, downplays management
- **CV 3** — emphasises team-building, strategy, hiring; downplays technical depth
- **CV 4** — same content, Gazette Record design, trimmed of private-sector jargon
- **CV 5** — kept in reserve for that one role you really want

You don't have to do this on day one. But the moment you find yourself rewriting your CV for one specific application, save the rewrite as a new version instead of overwriting the original. My CVs is built for exactly this — duplicate any existing CV from its card menu (**Duplicate**), rename it (**Rename**), and you're editing a fresh copy with the original safe. Use **Set as Default** on the CV you want treated as your main one.

## Step 4 — Use the My CVs hub

Once you have at least one CV saved, the toolbar on [My CVs](https://www.sebenzahub.co.za/dashboard/individual/cvs) grows. The three features below work *over* the CVs you've already built — they don't replace Steps 1–3, they extend them. When opened from the toolbar, each one works on your **default** CV (or your first CV if none is set as default).

### CV Insights — _Tier: see Pricing_

**What this feature is.** Insights is the **CV Insights & Analytics** dialog that opens over your My CVs page when you click **Insights** in the toolbar. It shows four panels for your default CV: **Section Completeness** as a radar chart, **Skills Distribution**, your **Experience Timeline**, and **Improvement Suggestions**.

**Why it matters.** A CV that *feels* complete and a CV the platform *measures* as complete are not always the same thing. Insights surfaces the gaps — a missing summary, a skills section that's all soft skills with no hard ones, a 7-year-old role with no bullets — before they cost you matches. The improvement suggestions tell you what to fix first.

**How to use it.** Click **Insights** in the toolbar. It analyses your default CV — set a different CV as default first if you want to check another one. Read the radar to see which sections are pulling your completeness down, glance at the skills chart to check the balance, and act on the top suggestion.

> [!screenshot] Screenshot needed: CV Insights dialog
> **Screen:** /dashboard/individual/cvs → Insights
> **Show:** The CV Insights & Analytics dialog with the Section Completeness radar, Skills Distribution, Experience Timeline and Improvement Suggestions panels
> **Highlight:** The Improvement Suggestions panel
> **Data:** demo data only

This is a 2-minute health check, not a full review — for a deeper analysis, that's what [CV Review](https://www.sebenzahub.co.za/dashboard/individual/cv-review) (next chapter) is for.

### Batch Tailor — _Tier: see Pricing_

**What this feature is.** Batch Tailor (the dialog is titled **Smart CV Cloning**) generates up to five tailored CV variants in a single run from your default CV. You give it a list of target jobs (a job title, plus the job description if you have it), and for each one it writes a tailored "About Me" and saves a copy of the CV with that rewrite as a new CV in My CVs, named "*your CV name* — *job title*".

**Why it matters.** The single biggest determinant of an application's success is whether the CV is tailored to the role. Most candidates don't tailor because the per-application overhead feels too high. Batch Tailor inverts the economics — set up five tailorings once, walk away, and come back to five role-ready CVs sitting in your My CVs grid.

**How to use it.** Click **Batch Tailor** in the toolbar. The variants are built from your default CV, so set the right CV as default first. For each target (up to five), fill in **Job Title** and, ideally, paste the **Job Description** (optional, but it improves tailoring). Run it and watch each target's progress. Each variant lands as a new CV — review and adjust before applying.

> [!screenshot] Screenshot needed: Batch Tailor (Smart CV Cloning)
> **Screen:** /dashboard/individual/cvs → Batch Tailor
> **Show:** The Smart CV Cloning dialog with two targets filled in (Job Title and Job Description fields)
> **Highlight:** The Job Title field on Target 1
> **Data:** demo data only

**The variants are starting points, not finished CVs** — read them, fix the parts the AI got wrong, save. They count against your CV quota the same way any other CV does.

### Job Radar — _Tier: see Pricing_

**What this feature is.** Job Radar scans active job postings on the platform and lists the ones that match the CV you point it at. For each match it shows the job title, company, location, a match score, the salary range and employment type (where available), when it was posted, and which keywords in the job posting matched (green) and which were missing from the CV (red).

**Why it matters.** Auto Match (Chapter 9) ranks jobs against your *profile*. Job Radar ranks them against a *specific CV* — useful when you have multiple tailored CVs and want to know which roles each one is strongest for. The missing-keyword list also tells you what to add to your CV to widen the match.

**How to use it.** Click **Job Radar** in the toolbar for your default CV, or choose **Job Radar** from a CV card's "…" menu to scan for that specific CV. The Radar opens as a side panel — click **Scan Matching Jobs**. It shows how many matches it found and how many jobs it scanned. Scan the missing keywords, then take that feedback back into Step 1B to tighten the CV, and find the jobs you like in All Jobs (Chapter 9) to apply.

> [!screenshot] Screenshot needed: Job Radar panel
> **Screen:** /dashboard/individual/cvs → Job Radar → Scan Matching Jobs
> **Show:** The Job Radar side panel after a scan: the matches found / jobs scanned line and two match cards with score badge, salary, employment type, green matched keywords and red missing keywords
> **Highlight:** The missing keywords on the first card
> **Data:** demo data only

### Per-CV actions

Each CV card on the grid has a **Preview** button, an **AI Tools** button (tabs for Optimize, About Me, Tailor, Cover Letter and LinkedIn), and a "…" menu with extra actions:

- **Edit**, **Duplicate**, **Rename**, **Set as Default** — the everyday housekeeping. Duplicate before tailoring so the original stays untouched.
- **Job Radar** — same Radar as the toolbar version, but scoped to this card's CV.
- **Interview Prep** — enter a **Job Title** and **Company Name** (plus an optional job description and industry) and click **Generate Prep Kit**. You get a tailored kit using this CV as context, in tabs: **Questions** (tagged Behavioural, Technical, Situational or Culture Fit, with STAR-style answers), **Strengths**, **Company**, **Salary** and **Checklist**. This is the fast pre-application kit — different from the full practice sessions in [Interviews → Practice](https://www.sebenzahub.co.za/dashboard/individual/interview-scheduling?tab=practice) covered in Chapter 14.
- **SA Readiness** — opens the **SA Market Readiness** panel. Click **Analyze SA Readiness** to get NQF qualification mapping, SETA matches and learnerships, B-BBEE positioning advice, and a market readiness assessment (strengths, gaps and recommendations) for the South African market. Worth running once on each CV before you start applying.
- **Version History** — a list of saved versions of this CV. Open it to compare versions and restore an older one if a recent edit went wrong.
- **Delete** — removes the CV after a confirmation. This cannot be undone.

> [!screenshot] Screenshot needed: CV card menu
> **Screen:** /dashboard/individual/cvs → CV card "…" menu
> **Show:** One CV card with its "…" menu open, showing Edit, Duplicate, Rename, Set as Default, Job Radar, Interview Prep, SA Readiness, Version History and Delete
> **Highlight:** Interview Prep and SA Readiness
> **Data:** demo data only

## What the platform does for you behind the scenes

Once a CV is saved and the AI features have run:

- The file becomes selectable when you apply to jobs (Chapter 12)
- Parsed fields populate your profile (if you chose to replace it) and the new CV
- Your skills feed into **Auto Match** (Chapter 9) to score job recommendations
- Your CVs power **CV Review** (Chapter 6), the next chapter
- The same structured data drives match scores and missing-skill lists on every application you submit from here on
- Version History on each CV lets you roll back to an earlier version

Skipping this chapter and going straight to job applications means none of those features have anything to work with.

## What you do *not* need to do yet

- **CV Review** — that's the next chapter, and it's much more useful once you've already uploaded something
- **Cover letters** — those are per-application (Chapter 12)
- **Tailoring per individual job** — overkill at this stage; that's also a Chapter 12 concern
- **Picking a role-specific design for every CV** — start with a Standard design; you can always restyle later

## Checklist

- [ ] Uploaded an existing CV **or** created one in My CVs
- [ ] Decided whether to overwrite your profile from the CV (the prompt before upload)
- [ ] Reviewed the AI-parsed results and corrected any mistakes
- [ ] Reviewed the skills and removed anything you can't honestly back up
- [ ] Reviewed the detected soft skills the same way
- [ ] Opened the CV Templates page and chosen a Standard *or* Role-specific design
- [ ] Tweaked accent colour and font to taste
- [ ] Exported a PDF (and DOCX if you expect to be asked for it)
- [ ] Saved the CV with a clear filename you'll recognise later
- [ ] Optionally (paid tiers): created a second CV for a different type of role
- [ ] Optionally: ran **Insights** to spot completeness gaps
- [ ] Optionally: tried **Batch Tailor** if you're applying to multiple role types
- [ ] Optionally: ran **Job Radar** to see which active jobs match this CV
- [ ] Optionally: ran **SA Readiness** on each CV before you start applying

## Features covered in this chapter

| # | Feature |
|---|---------|
| 1 | Profile Management |
| 2 | CV Creation & Editing |
| 3 | Resume Upload |
| 4 | AI Resume Parsing |
| 5 | AI Skill Inference |
| 6 | Soft Skills Detection |
| 7 | CV Insights |
| 8 | Batch Tailor |
| 9 | Job Radar |
| 10 | Interview Prep (per-CV) |
| 11 | SA Readiness |

## Next chapter

[[01 How-To Documents/individual/06-cv-review|Chapter 6 — Running CV Review]]

## References

- [[03-workflows/individual-journey]] — Step 3 (Build Profile)
- [[01 How-To Documents/individual/06-cv-review|Chapter 6 — Running CV Review]]
