---
title: "Chapter 59 — Create email templates"
type: concept
created: 2026-04-09
updated: 2026-12-21
tags: [how-to, recruiter, templates, email, snippets, ab-testing, ai-studio]
status: active
user-types: [recruiter]
part: "Part 9 — Communication and automation"
plan-chapter: 59
dashboard-path: /dashboard/recruiter/email-templates
---

# Chapter 59 — Create email templates

Most recruiter messages are variations on the same ten. A good template library saves you hours a week and keeps every message on-brand. In this chapter you build email templates, save reusable **Snippets**, let **AI Studio** draft and polish your wording, and use **A/B Testing** to find out which version works better.

## Where it lives

Open **Templates** in the side menu (Communication & Automation): [https://www.sebenzahub.co.za/dashboard/recruiter/email-templates](https://www.sebenzahub.co.za/dashboard/recruiter/email-templates). The page is headed **Email Templates**.

At the top right are **Template Library** (ready-made templates) and **Create Template**. Four counters show your **Templates**, **Categories in use**, **Favorites** and **A/B tests**.

The tabs are **Templates**, **A/B Testing**, **Snippets**, **AI Studio**, **Analytics** and **Sequences**. Sequences are covered in [[01 How-To Documents/recruiter/60-set-up-email-sequences|Chapter 60 — Set up email sequences]].

![[r-ch22-email-templates-library.png]]

> [!screenshot] Screenshot needed: Email Templates page (r-ch22-email-templates-library.png)
> **Screen:** /dashboard/recruiter/email-templates → **Templates**
> **Show:** The Email Templates header with **Template Library** and **Create Template**, the four counters (Templates, Categories in use, Favorites, A/B tests), the tab strip (Templates, A/B Testing, Snippets, AI Studio, Analytics, Sequences) and a few templates in the library.
> **Highlight:** The **Create Template** button and the tab strip.
> **Data:** demo data only

## The 10 templates every recruiter needs

| # | Template | When you'll use it |
|---|---|---|
| 1 | **Application acknowledgement** | Thank you, and what happens next |
| 2 | **Screening invitation** | "Your CV looks promising, let's chat" |
| 3 | **Interview invitation** | The confirmed interview details |
| 4 | **Interview reminder** | 24 hours before |
| 5 | **Rejection (early stage)** | A kind "we've gone with other candidates" |
| 6 | **Rejection (late stage)** | More personal, with feedback where it's right |
| 7 | **Offer cover note** | The personal note with the formal offer |
| 8 | **Follow-up nudge** | "Just checking in. Any questions?" |
| 9 | **Reference request** | Asking the candidate for referees |
| 10 | **Re-engagement** | Reaching a past candidate about a new role |

These cover about 80% of your messages. The rest is personal and shouldn't be templated.

## Step 1 — Build a template

1. Click **Create Template** to start from scratch, or open **Template Library** and click **Use** on a ready-made template.
2. Give it a clear **Template Name** ("Interview invite — Sandton office" beats "Template 7") and a **Category**, such as Application Received, Interview Invite, Offer, Rejection or Follow Up.
3. Choose **Applies to**: both dashboards, the recruiter dashboard only, or the business dashboard only. Leave it on both if you're not sure.
4. Write the **Subject Line**. **AI Subject Ideas** can suggest subject lines once you've written the body.
5. Write the **Email Body** using merge fields from the list beside it, such as `{{candidate_first_name}}`, `{{job_title}}`, `{{client_name}}`, `{{interview_date}}`, `{{interview_time}}`, `{{interview_location}}`, `{{calendar_link}}` and `{{recruiter_name}}`. Click a field to drop it into the body.
6. Use the buttons above the body for help: **AI Generate** writes a first draft, **AI Rewrite** changes the tone, **IF/ELSE Block** shows different text depending on a merge field (for example, one line for senior roles and another for the rest), and **Snippet** inserts a saved snippet.
7. Before saving, click **Compliance** to check the wording for fair, inclusive language, or **Persona Fit** for writing tips.
8. Click **Create Template** at the bottom of the window to save it.

![[r-ch23-template-variable-editor.png]]

> [!screenshot] Screenshot needed: Create New Template editor (r-ch23-template-variable-editor.png)
> **Screen:** /dashboard/recruiter/email-templates → **Create Template**
> **Show:** The **Create New Template** window with Template Name, Category, Applies to, Subject Line (with **AI Subject Ideas**), Email Body (with **AI Generate**, **AI Rewrite**, **IF/ELSE Block** and **Snippet**), and the list of merge fields beside the body.
> **Highlight:** The merge-field list and the **AI Subject Ideas** button.
> **Data:** demo data only

### Look after your templates

Each template card has a star to mark it as a favourite, and a menu with **Preview**, **Edit**, **Duplicate**, **Thread Simulator**, **Persona Predictor**, **Compliance Check** and **Delete**. **Preview** fills the merge fields with sample data and shows the email on a desktop or phone.

The menu beside the search box lets you **Import** and **Export** templates, and **Compare Templates** side by side.

### The assessment result notice

At the top of the **Templates** tab sits the **Assessment result notice**. This is the email a candidate gets when someone proposes not to move them forward because of a test result. Click **Edit wording** to write it in your agency's own voice, and insert placeholders such as their first name and the test title. The reply-by date and the candidate's right to be heard by a person are always added after your wording. Leave it empty and the approved wording is sent; **Use the approved wording** puts it back. Tests are covered in [[01 How-To Documents/recruiter/36-send-a-test-and-read-the-results|Chapter 36 — Send a test and read the results]].

## Step 2 — Save snippets

Snippets are short blocks of text you reuse inside many templates: a greeting, your sign-off, office directions, a line about benefits.

1. Open the **Snippets** tab (the **Snippet Library**) and click **New Snippet**.
2. Give it a **Name** (such as "Warm Greeting"), pick a **Category** (Greetings, Value Props, Calls to Action, Closings, Signatures, Social Proof, Benefits, Urgency or Custom) and write the **Content**. You can use `{{variables}}` in snippets too.
3. Click **Create Snippet**.
4. In the template editor, click **Snippet** above the body to insert it.

Snippets are kept in the browser you made them in, so they won't show on another computer or for your colleagues. Put text the whole team needs into a template instead.

> [!screenshot] Screenshot needed: Snippet Library
> **Screen:** /dashboard/recruiter/email-templates → **Snippets**
> **Show:** The Snippet Library with a few demo snippets in different categories, the search box, the **All Types** filter and the **New Snippet** button.
> **Highlight:** The **New Snippet** button.
> **Data:** demo data only

## Step 3 — Let AI Studio help

Open the **AI Studio** tab:

- **AI Template Generator** drafts a template from a description ("Describe the email you want to create..."). Pick a **Tone** (Professional, Friendly, Casual, Empathetic, Enthusiastic, Concise or Persuasive) and a **Category**, then click **Generate Template**. Check the result, then click **Edit & Save**.
- **AI Quick Tools** work on a template you choose: rewrite it as **Professional**, **Friendlier**, **Shorter** or **Persuasive**, get **Subject Ideas**, or run a **Compliance** check. Click **Apply** to use the result.
- **Smart Pipeline Recommender** — pick where a candidate is in your pipeline and it suggests the right template, with writing tips for that stage.
- **Translation** translates a template into another language, including Afrikaans, isiZulu, isiXhosa, Sesotho and Setswana. Merge fields are kept as they are.
- **Persona Fit Guide** gives a quick read on how well a template suits different kinds of candidates, with writing tips. Click **Check Persona Fit**.

Always read AI wording before you save it. It's a first draft, not the final word.

> [!screenshot] Screenshot needed: AI Studio
> **Screen:** /dashboard/recruiter/email-templates → **AI Studio**
> **Show:** The AI Template Generator card with a demo description, the Tone picker and **Generate Template**, and the AI Quick Tools card beside it.
> **Highlight:** The **Generate Template** button.
> **Data:** demo data only

## Step 4 — Test two versions with A/B Testing

Not sure which subject line works better? Test it.

1. Make two templates: the one you use today and the one you want to try.
2. Open the **A/B Testing** tab (the **A/B Test Laboratory**) and click **New A/B Test**.
3. Give it a **Test name**. Pick **Version A (the one in use today)** and **Version B (the one you want to try)**.
4. Set the **Traffic split** between A and B, then create the test.
5. Each version shows how many were **Sent**, **Opened** and **Clicked**. When one is clearly ahead, click **Stop test and keep this one**. You can also click **Stop** at any time.

The page won't call a winner too early: until both versions have at least 30 sends, it says there aren't enough sends yet.

> [!screenshot] Screenshot needed: A/B test results
> **Screen:** /dashboard/recruiter/email-templates → **A/B Testing**
> **Show:** A running demo A/B test with Version A and Version B side by side, each with its traffic share and Sent, Opened and Clicked figures, and the **Stop test and keep this one** button.
> **Highlight:** The **Stop test and keep this one** button.
> **Data:** demo data only

## Step 5 — Check the Analytics tab

The **Analytics** tab shows how many templates you have, how many categories you use, your A/B tests, and **Templates by Category**. The **Engagement** card shows **Sent**, **Open rate**, **Click rate**, **Reply rate** and **Bounce rate**. These fill in as template emails go out and people open, click, reply or bounce. Until then it says **No engagement recorded yet**.

## Template hygiene

- **Sound human.** Add a line you personalise before sending.
- **Preview with real data.** A misspelled merge field shows up as `{{candidate_first_name}}` to the candidate.
- **Review every quarter.** Remove templates that no longer fit.
- **Don't keep 50 templates.** Past 15 to 20, nobody can find the right one.

## Templates and your plan

Starter includes email templates, up to 10 templates. Growth and above have unlimited email sequences with A/B testing. See [[01 How-To Documents/recruiter/04-understand-plans-seats-and-credits|Chapter 4 — Understand plans, seats and credits]].

## Pro tips

- **Templates first.** Sequences ([[01 How-To Documents/recruiter/60-set-up-email-sequences|Chapter 60]]), the chatbot ([[01 How-To Documents/recruiter/65-set-up-your-chatbot|Chapter 65]]) and automation ([[01 How-To Documents/recruiter/67-automate-your-daily-tasks|Chapter 67]]) all build on them.
- **Name templates for the moment you'll use them.** "Interview invite — video" is easy to find in a hurry.
- **Use one snippet for your sign-off.** Update it once and every template you build from then on is right.

## Checklist

- [ ] You've built at least 5 of the 10 essential templates
- [ ] Your merge fields show correctly in a preview
- [ ] You've saved at least one snippet
- [ ] You've drafted or rewritten a template with AI Studio and checked the wording
- [ ] You've started an A/B test on a template you send often
- [ ] You've reviewed the assessment result notice wording

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Email templates, library and merge fields | Templates → Templates |
| 2 | Assessment result notice | Templates → Templates |
| 3 | Snippets | Templates → Snippets |
| 4 | AI drafting, rewriting and translation | Templates → AI Studio |
| 5 | A/B tests | Templates → A/B Testing |
| 6 | Template counts and engagement | Templates → Analytics |

## Next chapter

[[01 How-To Documents/recruiter/60-set-up-email-sequences|Chapter 60 — Set up email sequences]]

## References

- [[02-concepts/ai-features]] — AI drafting
- [[01 How-To Documents/recruiter/58-use-your-inbox|Chapter 58 — Use your inbox]]
- [[01 How-To Documents/recruiter/60-set-up-email-sequences|Chapter 60 — Set up email sequences]]
- [[01 How-To Documents/recruiter/28-contact-and-re-engage-your-pools|Chapter 28 — Contact and re-engage your pools]]
- [[01 How-To Documents/recruiter/30-run-outreach-and-referrals|Chapter 30 — Run outreach and referrals]]
- [[01 How-To Documents/recruiter/index|Recruiter Training Manual]]
