---
title: "Chapter 3 — Setting up your organisation"
type: concept
created: 2026-04-20
updated: 2026-12-21
tags: [how-to, corporate, team, rbac, sso, branding, white-label, notifications, settings]
status: active
user-types: [business]
---

# Chapter 3 — Setting up your organisation

You've created the owner account in Chapter 2 and landed on the Corporate dashboard. Before you post a single requisition, spend an hour wiring up the organisation properly: invite the team, set permissions, lock down access with SSO, brand your candidate experience, and tune notifications. Skip this and you'll spend the next six months apologising to hiring managers, security, and brand.

This chapter covers six features in the order you should set them up. The **Team** page lives in the **Organization** sidebar group at the top of the dashboard (next to Overview). **Billing**, **Verify domain**, **Settings**, **SSO & SCIM** and **API & Webhooks** live in the **Account** sidebar group at the bottom — they're admin pages you set up once and rarely revisit, not part of the recurring hiring journey.

One housekeeping note before you start: the plan belongs to the organisation, and one person's saved card pays for it. The **Team** page ([https://www.sebenzahub.co.za/dashboard/business/team](https://www.sebenzahub.co.za/dashboard/business/team)) shows a **Who pays for this account** card. Until someone is chosen, it defaults to the account owner. If your finance contact is a different person, invite them first, then click **Change** on that card and pick them — they'll need a saved card before the next renewal. Team members who are covered by the organisation's plan see "Managed by … owner" on the **Billing** page and can't change the plan themselves. Plans are covered in [[01 How-To Documents/corporate/04-trial-and-billing-lifecycle|Chapter 4]].

## Why this order matters

Each feature in this chapter assumes the previous one is done:

1. **Team Members** — there's nothing to permission until people exist in the system.
2. **RBAC** — there's nothing to brand against until permissions are clear.
3. **SSO** — you can only enforce SSO once permissions exist for the SSO-provisioned users to land into.
4. **Company Branding** — branding lifts apply rates immediately and applies to everything downstream.
5. **White-Label Branding** — only relevant for customers who need to remove Sebenza branding from the candidate journey entirely.
6. **Notifications and @-mentions** — turn the right channels on once people are in, so the team gets useful signal from day one.

## Add your team

### Team Members — _Tier: Metered — the seat limit depends on your plan_

**What this feature is.** Team Members lets you add other users to your organisation with their own logins, profiles, and permissions. Recruiters, hiring managers, HR business partners, interviewers — anyone who needs to see candidates, run pipelines, or score interviews has their own seat.

**Why it matters.** Corporate hiring is a multi-stakeholder activity. Sharing a single login is how candidate data gets leaked, how audit trails become useless, and how POPIA accountability evaporates. Metered seats align cost with the actual size of your hiring team in a predictable way: each plan includes a set number of seats, and the bigger plans are unlimited. The **Plans** tab on the **Billing** page shows the seat count for each plan.

**How to use it.**

1. Go to **Team** in the **Organization** sidebar group: [https://www.sebenzahub.co.za/dashboard/business/team](https://www.sebenzahub.co.za/dashboard/business/team). Next to **Team Members** you'll see how many seats you've used, for example "2 of 3 seats used".
2. Click **Invite Member**.
3. Enter their **Email address** and pick a **Role** from the dropdown (the default is **Member**; the other choices are **Recruiter**, **Hiring Manager** and **Admin**).
4. Click **Send Invite**. They receive an email invite. Until they accept, they show under **Pending invitations** with the date the invite expires, and you can **Resend** or **Revoke** it from there.
5. Repeat for every recruiter, hiring manager, and HRBP who needs access. Don't invite occasional interviewers as full team members if you can avoid it, to keep your seat count clean.

![[c-ch03-team-members-invite-dialog.png]]

> [!screenshot] Screenshot needed: Invite Team Member dialog (c-ch03-team-members-invite-dialog.png)
> **Screen:** /dashboard/business/team → Invite Member
> **Show:** The Team page with the "x of y seats used" chip next to Team Members, and the open **Invite Team Member** dialog: Email address, the Role dropdown (Member, Recruiter, Hiring Manager, Admin), Cancel and **Send Invite**
> **Highlight:** The Role dropdown
> **Data:** demo data only

**People who ask to join.** If a colleague signs up on their own and types your company name, they can ask to join your team instead of creating a second organisation. Their request shows at the top of the Team page under **Requests to join your team**, with a note saying whether their email domain matches yours. They have no access until you click **Approve**. Click **Decline** if you don't know them.

When you reach your plan's seat limit, the **Invite Member** button changes to **Upgrade to invite**, and an invite that goes over the limit is refused with "Seat limit reached". Upgrade from the **Billing** page before you add the next person. If you're close to the limit, decide whether each new person is a recurring user (give them a seat) or a one-off contributor.

## Lock down who can do what

### Role-Based Access Control — _Tier: Free basic roles · Starter and up granular permissions_

**What this feature is.** Every team member has a role, and the role decides what they can see and do. You pick the role when you invite someone. On top of the role, **Settings → Team & Roles** lets you tick individual permissions for each person. The plan cards describe Free as "Basic" role-based permissions and Starter and up as "Granular". See [[02-concepts/rbac]] for the underlying model.

**Why it matters.** Enterprise hiring touches sensitive data: candidate demographics, salary bands, references, and disciplinary history of internal applicants. Even the basic role model gives you a workable control posture; per-permission control is the upgrade for listed or regulated companies whose Risk and Audit committees expect to see separation of duties.

**How to use it.**

1. Open **Settings** in the **Account** group and click the **Team & Roles** tab: [https://www.sebenzahub.co.za/dashboard/business/settings?tab=team](https://www.sebenzahub.co.za/dashboard/business/settings?tab=team).
2. Read the **Role Definitions** card. It explains the three roles used on this tab:
   - **Admin** — full access to all features, billing, and settings. Can manage team members and permissions.
   - **Member** — can create jobs, manage candidates, schedule interviews, and send offers. Cannot access billing or team settings.
   - **Viewer** — read-only access to jobs, candidates, and reports. Cannot make changes or take actions.
3. You can also invite from here: click **Invite Member**, fill in **Full Name**, **Email** and **Role** (Member, Admin or Viewer), then click **Send Invite**.
4. To change someone's access later, click the **Edit role** icon on their row. The **Edit Role & Permissions** dialog lets you change their **Role** and tick **Granular Permissions** grouped under Jobs, Candidates, Pipeline, Interviews, Offers, Reports and Settings (for example create, edit, publish, export, approve).
5. To take someone off the team, click the **Remove member** icon on their row and confirm. The organisation owner's row has no edit or remove buttons.

![[c-ch03-rbac-permissions-matrix.png]]

> [!screenshot] Screenshot needed: Edit Role & Permissions (c-ch03-rbac-permissions-matrix.png)
> **Screen:** /dashboard/business/settings?tab=team → Edit role
> **Show:** The **Edit Role & Permissions** dialog with the Role dropdown and the Granular Permissions checkboxes grouped as Jobs, Candidates, Pipeline, Interviews, Offers, Reports, Settings
> **Highlight:** The Granular Permissions groups
> **Data:** demo data only

Document the resulting permission model and share it with Risk/Audit before go-live. RBAC is only as good as the discipline you bring to assigning permissions.

## Enforce single sign-on

### SSO Configuration — _Tier: Starter (Google) · Growth and up (Azure AD, Okta)_

**What this feature is.** SSO Configuration lets you connect Sebenza Hub to your corporate identity provider (Azure AD, Okta, Google Workspace). Once it's set up, team members can sign in with their corporate identity instead of a magic link. The same page also lets you set up **SCIM 2.0 Provisioning**, so your identity provider can add and remove users automatically.

**Why it matters.** Any serious enterprise above ~500 employees mandates SSO for security and offboarding. Without it, every Sebenza user is a separate offboarding task that someone has to remember. With SSO and SCIM, the day someone leaves the company, your identity provider can remove their Sebenza access too. For most enterprise procurement processes, no SSO means no deal.

**How to use it.**

1. Talk to IT first. You'll need an admin in your identity provider (Azure AD / Okta / Google Workspace) to create an application for Sebenza Hub and give you its client ID.
2. Open **SSO & SCIM** in the **Account** sidebar group: [https://www.sebenzahub.co.za/dashboard/business/sso-config](https://www.sebenzahub.co.za/dashboard/business/sso-config). The page is called **SSO Configuration**. The **SSO Status** card at the top says "Not configured" until you save a setup.
3. Under **SSO Provider Settings**, pick the **Identity Provider**: **Azure AD (Microsoft Entra)**, **Okta**, or **Google Workspace**.
4. Paste the **Client ID** from IT.
5. Enter your **Domain** (for example company.com). This is the email domain used to match employees when they sign in.
6. Click **Save Configuration**. Then click **Test Connection**. The status card shows the test result next to **Active** or **Inactive**.
7. Optional: under **SCIM 2.0 Provisioning**, copy the **SCIM endpoint**, type a **New token name**, and issue a token. Copy the token straight away — it can't be shown again. Give the endpoint and token to IT so your identity provider can create and remove users automatically. You can revoke a token from the same list.

![[c-ch03-sso-configuration-form.png]]

> [!screenshot] Screenshot needed: SSO Configuration page (c-ch03-sso-configuration-form.png)
> **Screen:** /dashboard/business/sso-config
> **Show:** The SSO Status card, the SSO Provider Settings form (Identity Provider, Client ID, Domain, Save Configuration, Test Connection) and the SCIM 2.0 Provisioning card with the SCIM endpoint and Copy button
> **Highlight:** The Identity Provider dropdown
> **Data:** demo data only

Only the organisation owner or an Admin can save SSO settings or issue SCIM tokens. Keep one **break-glass owner account** that can still sign in by magic link. If your identity provider goes down, you'll need a way back in.

## Brand the candidate experience

### Company Branding — _Tier: Starter and up_

**What this feature is.** Company Branding lets you customise how your company looks to candidates — your tagline, About Us text, brand colours, font, social links, values and benefits on your career pages, job posts, and candidate communications.

**Why it matters.** Candidates are roughly twice as likely to apply to a branded page than an unbranded one. Branding is low effort and high yield — a baseline expectation for any corporate that takes its employer brand seriously. Skipping it sends candidates a signal that you're not really invested in the role.

**How to use it.**

1. Go to **Settings → Organization** first. Enter your **Website** and save: the logo is pulled from your website automatically. If it isn't, click **Fetch from website** next to **Company logo**.
2. Go to **Settings → Branding**: [https://www.sebenzahub.co.za/dashboard/business/settings?tab=branding](https://www.sebenzahub.co.za/dashboard/business/settings?tab=branding).
3. Under **Brand Identity**, fill in your **Tagline** and **About Us**.
4. Set your **Brand Colors**: **Primary Color**, **Secondary Color** and **Accent Color**. Use the same hex codes as your corporate brand guidelines.
5. Pick a **Font Family**. If your corporate font isn't available, pick the closest match. The **Preview** box shows your name, colours and an **Apply Now** button as candidates will see them.
6. Fill in **Social & Career Links** (LinkedIn, Glassdoor, your Career Page URL and so on), then add your **Company Values** and **Employee Benefits**.
7. Click **Save All Branding**.

> **If the save is refused,** look for the marked fields. Links must start with `https://`, colours must be hex codes like `#6366f1`, the tagline can be up to 255 characters and About Us up to 5 000. Fix the marked fields, then save again.

![[c-ch03-company-branding-upload-preview.png]]

> [!screenshot] Screenshot needed: Branding tab (c-ch03-company-branding-upload-preview.png)
> **Screen:** /dashboard/business/settings?tab=branding
> **Show:** The Brand Identity card: Tagline, About Us, the three Brand Colors pickers, Font Family and the Preview box with the Apply Now button
> **Highlight:** The Preview box
> **Data:** demo data only

Your public career pages have their own builders: **Public Brand Page** and **Career Site** in the **Communication & Automation** sidebar group. Re-do your branding if your brand refreshes. Outdated branding on a job listing is more damaging than no branding at all.

## Remove Sebenza branding entirely

### White-Label Branding — _Tier: Growth and up_

**What this feature is.** White-labelling takes Company Branding further: your own brand name and logo in place of Sebenza Hub's, a custom domain (for example `careers.yourcompany.co.za`), candidate emails from your own name and address, and custom CSS on candidate-facing pages. You set it up yourself on the **White Label** tab in Settings.

**Why it matters.** Large corporates and brand-sensitive employers refuse to let third-party branding appear in their candidate journey. White-labelling is the threshold requirement for many enterprise deals — without it, the brand team blocks procurement. If you don't have the issue, you don't need this feature.

**How to use it.**

1. Go to **Settings → White Label**: [https://www.sebenzahub.co.za/dashboard/business/settings?tab=white-label](https://www.sebenzahub.co.za/dashboard/business/settings?tab=white-label).
2. Turn on **Enable White Labelling** ("Replace Sebenza Hub branding with your own").
3. Under **Brand Identity**, fill in your **Brand Name** and **Logo URL**, and set the **Primary Color** and **Secondary Color**. Check the **Brand Preview**.
4. Under **Custom Domain**, type your domain (for example `careers.yourcompany.co.za`). The page shows the DNS record IT needs to add: a **CNAME** with your domain as the name and `cname.sebenzahub.co.za` as the value.
5. Under **Email Branding**, fill in the **From Name** and **From Email** candidates will see.
6. Under **Send From Your Own Domain**, verify your domain so candidate email goes out from your From Email address, signed for your domain, instead of a sebenzahub.co.za address. Work with IT on the DNS records it asks for.
7. Optional: add **Custom CSS** for candidate-facing pages.
8. Click **Save White Label Settings**.
9. Test by applying to a draft job from outside the network — check the domain in the URL bar, the lack of Sebenza branding, and the sender address on the confirmation email.

![[c-ch03-white-label-custom-domain.png]]

> [!screenshot] Screenshot needed: White Label tab (c-ch03-white-label-custom-domain.png)
> **Screen:** /dashboard/business/settings?tab=white-label
> **Show:** The Enable White Labelling switch, the Brand Identity fields (Brand Name, Logo URL, colours) and the Custom Domain card showing the CNAME record (Type CNAME, Name, Value cname.sebenzahub.co.za)
> **Highlight:** The CNAME record box
> **Data:** demo data only

Keep the original Sebenza-domain URLs working as fallbacks during the transition. Once everyone is on your own domain, the originals can be retired quietly.

## Turn on team notifications and @-mentions

### Notifications and @-mentions — _Tier: All plans_

**What this feature is.** Sebenza Hub already captures the hiring conversation against each candidate record — comments, status changes, scorecard feedback, offer decisions. The piece you control here is **how the team gets notified**: which events reach you, and on which channel. Mentions and tags in notes and comments are one of those events.

**Why it matters.** Hiring decisions today happen in Slack DMs and email threads, with the rationale lost the moment the channel scrolls. Keeping the conversation against the candidate record means that six months later, when someone asks "why did we pass on this person?", the answer is right there. Tuned notifications make sure the right person sees the @-mention without drowning the rest of the team in noise.

**How to use it.**

1. Open **Settings → Notifications**: [https://www.sebenzahub.co.za/dashboard/business/settings?tab=notifications](https://www.sebenzahub.co.za/dashboard/business/settings?tab=notifications). Each event has a row with an **Email** switch; **New application received** also has **Push** and **Slack** switches.
2. Review the groups: **Application Notifications** (new application, stage changed, withdrawn), **Interview Notifications** (scheduled, reminder, feedback due, no-show), **Offer Notifications** (accepted, declined, expiring soon), and **Team & Collaboration** (team member joined, **Mentions & tags**, task assigned to you). Most organisations keep mentions, interviews, and offers on, and turn off low-signal events.
3. Under **Digest & Quiet Hours**, choose a **Daily digest** or **Weekly report**, and set **Quiet hours** to pause non-urgent notifications overnight.
4. To send hiring notifications to a Slack channel, connect Slack on the **Integrations** tab.
5. The **Unified Inbox** ([https://www.sebenzahub.co.za/dashboard/business/unified-inbox](https://www.sebenzahub.co.za/dashboard/business/unified-inbox), covered in [[01 How-To Documents/corporate/11-communication-and-automation|Chapter 11]]) is where candidate conversations land. Train recruiters to leave hiring rationale as comments on the candidate record rather than in side-channel chat.

![[c-ch03-team-collaboration-feed.png]]

> [!screenshot] Screenshot needed: Notifications tab (c-ch03-team-collaboration-feed.png)
> **Screen:** /dashboard/business/settings?tab=notifications
> **Show:** The Email / Push / Slack legend at the top, the Application and Team & Collaboration notification cards, and the Digest & Quiet Hours card
> **Highlight:** The Mentions & tags row
> **Data:** demo data only

Notifications and @-mentions become useful once there's a few weeks of decisions in the system. Don't expect day-one signal — the discipline takes a sprint to form, then it compounds.

## Checklist

- [ ] You've invited every recurring team member from the Team page
- [ ] Every team member has the right role, and anyone who needs tighter or wider access has had their Granular Permissions set in **Settings → Team & Roles**
- [ ] The right person is set under **Who pays for this account** on the Team page
- [ ] SSO is configured and tested (with a break-glass owner account preserved)
- [ ] Company Branding is set with current logo, colours, and links
- [ ] If brand-sensitive: White Label is switched on and IT has added the CNAME and email domain records
- [ ] Notifications are tuned, mentions are on, and the team has agreed to leave hiring rationale on the candidate record rather than side channels

## Features covered in this chapter

| # | Feature | Tier |
|---|---------|------|
| 1 | Team Members | Metered — seat limit depends on your plan |
| 2 | Role-Based Access Control | Free basic roles · Starter and up granular permissions |
| 3 | SSO Configuration | Starter (Google) · Growth and up (Azure AD, Okta) |
| 4 | Company Branding | Starter and up |
| 5 | White-Label Branding | Growth and up |
| 6 | Notifications and @-mentions | All plans |

## Next chapter

[[01 How-To Documents/corporate/04-trial-and-billing-lifecycle|Chapter 4 — Trial and billing lifecycle]]

## References

- [[02-concepts/rbac]] — How role-based access control is modelled
- [[02-concepts/authentication]] — Magic-link and SSO authentication
- [[02-concepts/multi-tenancy]] — How organisation isolation works
- [[01 How-To Documents/corporate/04-trial-and-billing-lifecycle|Chapter 4 — Trial and billing lifecycle]]
- [[01 How-To Documents/corporate/05-posting-jobs|Chapter 5 — Posting jobs]]
