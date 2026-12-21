---
title: "Chapter 21 — Set up and run approvals"
type: concept
created: 2026-12-21
updated: 2026-12-21
tags: [how-to, recruiter, approvals, approval-workflows, job-approval, delegations, governance]
status: active
user-types: [recruiter]
part: "Part 4 — Jobs"
plan-chapter: 21
dashboard-path: /dashboard/recruiter/approval-workflows
---

# Chapter 21 — Set up and run approvals

Some things need a second pair of eyes before they happen. A junior recruiter's job post should be checked before it goes live. An offer commits your client and your agency, so the right people should sign it off. Approvals give you that check, and a record of who said yes.

In this chapter you'll turn on approval for job posts, approve or send back the posts waiting for you, work your **My Queue**, and set up **Templates**, **Policy Rules** and **Delegations** so approvals run smoothly even when you're away.

## Where it lives

Open **Approvals** in the side menu (Compliance & Governance): [https://www.sebenzahub.co.za/dashboard/recruiter/approval-workflows](https://www.sebenzahub.co.za/dashboard/recruiter/approval-workflows).

The page is called **Approval Governance Center**. Across the top are counts: **My Queue**, **Approved**, **Rejected**, **Cancelled**, **Overdue**, **Critical** and **Total**. Click a count to jump to those approvals. If anything is overdue or critical, a red banner says so, with a **View All** button.

The tabs are **Job posts**, **My Queue**, **All**, **Intelligence**, **Templates**, **Policy Rules**, **Analytics**, **Compliance**, **Audit** and **Delegations**.

Approval workflows are on Starter (3 levels) and above.

> [!screenshot] Screenshot needed: Approval Governance Center
> **Screen:** /dashboard/recruiter/approval-workflows
> **Show:** The Approval Governance Center with the seven count cards (My Queue, Approved, Rejected, Cancelled, Overdue, Critical, Total), the ten tabs and the From Template and New Workflow buttons
> **Highlight:** The My Queue count and the New Workflow button
> **Data:** demo data only

## Step 1 — Turn on approval for job posts

By default, a team member's job goes live as soon as they publish it. To have a manager check it first:

1. Open **Settings** in the side menu (Account), then the **Approvals** tab: [https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=approvals](https://www.sebenzahub.co.za/dashboard/recruiter/settings?tab=approvals).
2. On the **Job approval workflow** card, switch on **Require approval before job posts go live**.
3. Under **Approvers**, tick anyone else who should be able to approve job posts. Owners and admins can always approve.
4. Set the **Reminder frequency (hours)**. Approvers are reminded about a waiting job this often, anywhere from 1 to 720 hours.

Only organisation owners and admins can change these settings. If your team list is empty, invite your team first ([[01 How-To Documents/recruiter/07-invite-your-team|Chapter 7]]).

When this is on, a job published by a member who isn't an approver waits until a manager approves it. The person who posted it sees it as **Awaiting approval** on the Jobs page's **Held** tab, where they can **Nudge the approver** ([[01 How-To Documents/recruiter/19-manage-your-live-jobs|Chapter 19]]).

> [!screenshot] Screenshot needed: Job approval workflow setting
> **Screen:** /dashboard/recruiter/settings?tab=approvals
> **Show:** The Job approval workflow card with Require approval before job posts go live switched on, the Approvers list with two demo team members ticked, and the Reminder frequency (hours) field
> **Highlight:** The Require approval before job posts go live switch
> **Data:** demo data only

## Step 2 — Approve or send back job posts

Open the **Job posts** tab. It lists **Job posts awaiting approval**. Each card shows the job title, who posted it and when, the location, the salary if one was given, and a **Preview** link that opens the job as candidates will see it.

- Click **Approve** to let the job go live.
- Click **Request changes** if something needs fixing. Type your reason, for example "The salary range is missing — please add it before this goes live", then click **Send back to maker**. The person who posted the job sees your reason, and can edit it and submit it again.

If nothing is waiting, the tab says **Nothing waiting for approval**.

> [!screenshot] Screenshot needed: Job posts awaiting approval
> **Screen:** /dashboard/recruiter/approval-workflows?tab=jobposts
> **Show:** The Job posts tab with two demo job cards marked Awaiting approval, each with the poster's name, date, location, salary, the Preview link and the Approve and Request changes buttons
> **Highlight:** The Approve and Request changes buttons
> **Data:** demo data only

## Step 3 — Work your queue

Approvals other than job posts, such as offers, run as **workflows**: a chain of steps, each with an approver. **My Queue** lists the ones waiting on you, most urgent first.

Each workflow card shows its name, what it's for, its priority (**Critical**, **High**, **Medium** or **Low**), its due date and which step it's on (for example "Step 2 of 3"). On a card you can:

- **Approve** it.
- **Reject** it. Give a **Rejection Reason**, then click **Confirm Rejection**.
- **Escalate** it if it's stuck. Give an **Escalation Reason**, then click **Confirm Escalation**. That flags it for senior approvers.
- **Cancel** it. Give a **Cancellation Reason**, or click **Keep Workflow** to back out.
- Open **Comments** to discuss it in the **Workflow Discussion** thread.

Use the search box and the **Priority** filter to find one fast. Tick several and click **Bulk Action** to approve, reject or cancel them together, with one reason.

A workflow moves through **Pending**, **In Progress**, **Approved**, **Rejected** or **Cancelled**. The **All** tab lists every workflow, with filters for status, type and priority, as cards, a table or a board you can drag between columns.

> [!screenshot] Screenshot needed: My Queue
> **Screen:** /dashboard/recruiter/approval-workflows?tab=queue
> **Show:** My Queue with two demo workflow cards (one offer, one budget request), their priority and due date badges, Step 1 of 2, and the Approve, Reject, Escalate, Cancel and Comments buttons
> **Highlight:** The Escalate button
> **Data:** demo data only

## Step 4 — Start a workflow

Click **New Workflow** at the top of the page. In **Create Approval Workflow**, fill in:

- **Workflow Name**, for example "Senior Developer Offer Approval".
- **Entity Type**: **Offer Letter**, **Job Posting**, **Hiring Decision**, **Budget Request**, **Policy Exception**, **Contract**, **Promotion**, **Termination** or **Salary Change**.
- **Priority** and **Due Date**.
- **Entity / Reference Name**, for example the candidate and role.
- **Approval Steps**, one per line, written as "Step Name | Approver Role".
- **Notes** for the approvers.

Click **Create Workflow**.

Offers also have their own **Approvals** tab on the **Offers** page ([[01 How-To Documents/recruiter/52-approve-negotiate-and-check-an-offer|Chapter 52]]).

## Step 5 — Save chains you reuse as templates

If you approve the same kind of thing often, save the chain once.

1. Open the **Templates** tab and click **New Template**.
2. In **Create Workflow Template**, give it a **Template Name** (for example "Standard Offer Approval"), a **Description**, an **Entity Type** and a **Default Priority**.
3. Under **Approval Steps**, give each step a name, an approver role and its SLA hours. Click **Add Step** for more steps.
4. Click **Create Template**.

To use one, click **Use Template** on its card, or **From Template** at the top of the page (it appears once you have a template). In **Create Workflow from Template**, pick the template, add the reference name, priority, due date and notes, then click **Create from Template**.

> [!screenshot] Screenshot needed: Create Workflow Template
> **Screen:** /dashboard/recruiter/approval-workflows?tab=templates → New Template
> **Show:** The Create Workflow Template window with a demo template name, entity type Offer Letter, and two approval steps with approver roles and SLA hours, plus the Add Step button
> **Highlight:** The Add Step button
> **Data:** demo data only

## Step 6 — Set policy rules

Policy rules decide when extra approval kicks in, so you don't have to remember. The tab gives examples such as "If salary > R500 000 then require Board approval".

1. Open the **Policy Rules** tab and click **New Rule**.
2. In **Create Policy Rule**, give it a **Rule Name**, a **Description**, an **Entity Type** and an **Execution Priority**.
3. Set the **Condition**: a **Field** (**Salary**, **Department**, **Seniority Level**, **Budget Amount** or **Headcount**), an **Operator** (**Greater Than**, **Less Than**, **Equals**, **Not Equals** or **Contains**) and a **Value**.
4. Choose the **Action Type**: **Add Approval Step**, **Require Additional Approval**, **Send Notification**, **Block Workflow** or **Escalate to Manager**. For a new step, add its **Step Name** and **Approver Role**.
5. Click **Create Rule**.

Each rule shows as **Active** or **Disabled**. Use the buttons on a rule to switch it on or off, or delete it.

> [!screenshot] Screenshot needed: Create Policy Rule
> **Screen:** /dashboard/recruiter/approval-workflows?tab=policy → New Rule
> **Show:** The Create Policy Rule window with a demo rule: Field Salary, Operator Greater Than, Value 500000, Action Type Require Additional Approval
> **Highlight:** The Condition row
> **Data:** demo data only

## Step 7 — Hand over your approvals while you're away

Before you go on leave, give someone else your approval authority so nothing waits for you.

1. Open the **Delegations** tab and click **New Delegation**.
2. In **Create Delegation**, fill in **Delegate To (Name)**, **Delegate User ID**, **Start Date**, an optional **End Date** and a **Reason**, such as annual leave.
3. Click **Create Delegation**.

The delegation shows as **Active**, with its dates. With no end date, it runs until you stop it. Click **Revoke** to end it early.

## The other tabs

| Tab | What it's for |
|---|---|
| **Intelligence** | Smart insights, bottleneck detection and approval speed by day of the week |
| **Analytics** | Total workflows, approval rate, average turnaround and SLA breaches |
| **Compliance** | A governance grade and score for the firm, with recommendations |
| **Audit** | Every approval action, for when a client asks who signed off. Filter by action |

## Pro tips

- **Turn on job post approval for new team members.** It catches mistakes before candidates see them.
- **Keep chains short.** Two or three steps is enough for most offers. Long chains get stuck.
- **Set SLA hours on template steps** so overdue approvals show up in red.
- **Always set a delegation before leave.** An offer waiting a week for you can lose the candidate.
- **Use Request changes, not silence.** A clear reason gets a better job post back fast.

## Checklist

- [ ] You've decided whether job posts need approval, and set it in Settings → Approvals
- [ ] You've ticked the right approvers and set a reminder frequency
- [ ] You check the Job posts tab and My Queue daily
- [ ] You give a clear reason when you reject or request changes
- [ ] You've saved your common chains as templates
- [ ] You've set policy rules for high-value approvals
- [ ] You set a delegation before you go on leave

## Features covered in this chapter

| # | Feature | Where |
|---|---------|-------|
| 1 | Job approval workflow setting | Settings → Approvals |
| 2 | Approve and Request changes for job posts | Approvals → Job posts |
| 3 | Approve, Reject, Escalate, Cancel, Comments | Approvals → My Queue |
| 4 | Bulk Action | Approvals → My Queue |
| 5 | New Workflow | Approvals → top of the page |
| 6 | Workflow templates | Approvals → Templates |
| 7 | Policy rules | Approvals → Policy Rules |
| 8 | Delegations | Approvals → Delegations |
| 9 | Intelligence, Analytics, Compliance, Audit | Approvals → those tabs |

## Next chapter

[[01 How-To Documents/recruiter/22-publish-to-job-boards|Chapter 22 — Publish to job boards]]

## References

- [[01 How-To Documents/recruiter/07-invite-your-team|Chapter 7 — Invite your team]]
- [[01 How-To Documents/recruiter/18-create-and-publish-a-job|Chapter 18 — Create and publish a job]]
- [[01 How-To Documents/recruiter/19-manage-your-live-jobs|Chapter 19 — Manage your live jobs]]
- [[01 How-To Documents/recruiter/52-approve-negotiate-and-check-an-offer|Chapter 52 — Approve, negotiate and check an offer]]
