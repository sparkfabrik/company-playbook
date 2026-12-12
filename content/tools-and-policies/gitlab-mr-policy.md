/*
Title: Merge Requests Policy
Description: How merge requests are prepared, reviewed, approved and closed
Sort: 0
*/

## TL;DR

- **One merge request (MR) per issue**, small, linked to the issue, with tests and a changelog entry.
- **Evidence in the description.** What you verified and its result, plus a screenshot or review environment link for user interface (UI) work.
- **Automated review first.** Run the PR Agent with `/review` and address every finding before asking a person.
- **One independent agent review** against the acceptance criteria and the accepted Architecture Decision Records (ADRs) for large and high-risk work.
- **A senior team member other than the author approves and merges.** High-risk changes need a second reviewer who knows the area.
- **Close the issue after validation**, with a comment that names what shipped.

## Preparing the merge request

When a team member works on a task, they may create a merge request and set it to _Draft_. The merge request should be linked to the corresponding card on the project board by including the card's reference (refs) in the title. Each issue gets one MR; the [Development Lifecycle](/ai-development/development-lifecycle) explains how work is sized and split into issues.

Before requesting review, the author MUST make sure the MR meets these requirements:

- **Small enough to review.** Aim for 100 to 400 changed lines, not counting generated files. When an MR grows past 1,000 changed lines, stop, propose the split as follow-up issues, and re-size the work.
- **Tests not weakened.** No existing test is deleted, skipped or weakened to make the change pass. A test that must change is listed in the description with the reason.
- **Evidence included.** The description states what was verified and its result, with a short excerpt of output when it helps, plus a screenshot or a review environment link for UI work. Never paste raw output that contains client identifiers or internal infrastructure details: redact the excerpt. For infrastructure changes, summarize the plan and call out every destroy or replace.
- **Changelog updated.** The change has its entry in the project's changelog.

## Automated review

When the work on the issue is complete, the author MUST run the PR Agent (using `/review`) and review its findings. The PR Agent is a mandatory, automated step and MUST be executed before requesting a human review.

The bot posts its findings on the merge request; the author must address each one either by applying it or by leaving a comment explaining why it is not applicable. The author must keep the merge request updated and use the `/review` command to indicate the current status to reviewers. Addressing PR Agent findings and ensuring the MR is up-to-date with `/review` are prerequisites for requesting a human review.

To re-run the automated review, comment with `/review` in the MR discussion; this will retrigger the PR Agent.

Large and `risk::high` work also gets one **independent agent review**: a fresh agent session checks the MR against the issue's acceptance criteria and the project's accepted ADRs. It reports correctness gaps only, not style, and runs once per MR. The author addresses its findings the same way as the PR Agent's.

## Human review

After these prerequisites are met, the author assigns the merge request to a senior team member other than the author for human review. The reviewer reads test changes first, checks the evidence, and then checks the code for correctness, completeness, and adherence to coding standards, leaving comments if necessary. The reviewer MAY send back an MR that arrives without evidence. The author must address reviewer comments before the review is approved.

Agent reviews are advisory: the person who approves is accountable for what lands. The author never approves or merges their own MR.

A change labelled `risk::high` (authentication or authorization, credentials or secrets, client or personal data, payments, database migrations, or anything applied to shared infrastructure) needs a **second human reviewer** who knows the area.

Once the reviewer is satisfied, they approve the merge request. The author then updates the merge request description, using the `/describe` PR Agent command as a starting point.

Note on `/describe` (optional but useful): `/describe` can be invoked multiple times to refresh the MR description. It preserves any manual description previously written by humans, so it's safe to run again later in the review lifecycle (for example to summarise fixes introduced during review).

## After the merge

The approver merges the MR, and the author checks the change in the target environment. A change that breaks is reverted first and fixed after.

The issue is closed after validation, with a comment that names what shipped. When the issue belongs to an epic, its entry in the epic's task list is ticked.

The MR that delivers the plan and the ADRs of large work references the issue without closing it, for example with `Refs: group/project#123` instead of `Closes`. A parent issue closes only when its children meet its acceptance criteria.
