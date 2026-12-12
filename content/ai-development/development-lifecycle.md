/*
Description: How we take work from issue to merge with coding agents
Sort: 15
*/

## TL;DR

- **Decide before code.** Structural or hard-to-reverse choices become Architecture Decision Records (ADRs), merged before the code that depends on them.
- **One merge request (MR) per issue.** Small, with verified results, unweakened tests and a changelog entry.
- **A person owns every merge.** CI gates and the automated review run on every MR, and a team member other than the author approves.
- **Close the loop.** Close the issue after validation with a comment, tick the epic, and keep the project's agent instructions current.

## Table of Contents

- [TL;DR](#tldr)
- [How work flows](#how-work-flows)
- [Large work](#large-work)
- [High-risk changes](#high-risk-changes)
- [Plans](#plans)
- [Infrastructure and platform work](#infrastructure-and-platform-work)
- [OpenSpec](#openspec)
- [Guidance for agents](#guidance-for-agents)
- [References](#references)

## How work flows

We follow one lifecycle with coding agents for application and platform work. The developer and the agent choose how much to plan; the steps below say what each piece of work leaves behind.

1. **Issue.** An issue on the board, written from the project's [issue template](/tools-and-policies/gitlab-issue-templates), states the problem, the wanted result and acceptance criteria as concrete examples. The issue author owns its product rules.
2. **Plan.** The developer works out the approach with the agent, in plan mode or by having the agent read the relevant code and ADRs and interview them. When a reviewer needs to see the plan, it goes on the issue as a comment.
3. **Build.** One branch and one MR per issue. For behavior that can be tested, the agent turns the acceptance criteria into failing tests first, then implements until they pass. Changes that cannot be tested, such as documentation or copy, are checked directly.
4. **Review.** The MR follows the [Merge Requests Policy](/tools-and-policies/gitlab-mr-policy): CI gates and the automated review, evidence in the description, and approval by a team member other than the author.
5. **Ship and close.** The approver merges, and the author checks the change in the target environment. A change that breaks is reverted first and fixed after. The issue closes after validation, with a comment that names what shipped.

Work waiting for client validation stays behind a feature flag or in a review environment and does not block the merge. The [Universal Definition of Done](/tools-and-policies/universal-dod) lists the checks a task passes before validation and before its issue closes.

## Large work

Work is large when it needs more than one MR, continues across sessions, or carries a structural or hard-to-reverse decision such as a new module, a migration or a platform capability. Work that grows into this during the build stops and takes the steps below.

- **The plan is reviewed.** A reviewer in a fresh context (a new agent session) checks it once for correctness gaps and missing cases, then a person reads it.
- **Decisions are merged first.** The plan and the ADRs go in their own MR, merged before implementation. That MR references the issue without closing it, and its ADRs are written as `accepted`, because the MR itself is the proposal. See [Architecture Decision Records](/ai-development/architecture-decision-records).
- **The work becomes an epic.** Its task list holds child issues sized for one MR each, following the [epic convention](/tools-and-policies/gitlab-board-workflow#epics). Each child starts in a fresh session from its issue and the merged plan.
- **The MRs get one independent agent review**, in a fresh session, against the acceptance criteria and the accepted ADRs.

A parent issue closes only when its children meet its acceptance criteria.

## High-risk changes

A change is high risk when it touches authentication or authorization, credentials or secrets, client or personal data, payments, database migrations, or anything applied to shared infrastructure. Each project lists its high-risk paths in its `AGENTS.md`.

A high-risk change carries the `risk::high` label, posts its plan on the issue before the build, and gets one independent agent review on its MR.

## Plans

A plan states intent and decisions, not code. A plan posted on an issue fits in one comment; a committed plan stays within one to three pages. Each section appears only when it has content:

- **Goal and non-goals**: the wanted result, and what is out of scope
- **Current state**: what the code, the ADRs and the docs constrain
- **Options considered**: two or three approaches with their trade-offs, and the one chosen
- **Decisions for ADRs**: the structural choices, one line each
- **Breakdown**: steps sized for one MR each, in dependency order
- **Acceptance criteria**: concrete examples of input and expected result
- **Verification and rollback**: how each step is proved, and how to undo it

Only large work commits its plan, as `doc/plans/issue-<n>.md` with a progress section and a decision log, so a new session can resume from it. Other plan files are drafts: delete them instead of committing them. When the epic closes, late decisions move into ADRs or the epic's closing comment, and the plan file is deleted.

Claude Code writes plan-mode files outside the project by default. To keep them in the repository, set `plansDirectory` in the project's `.claude/settings.json`:

```json
{
  "plansDirectory": "./doc/plans"
}
```

## Infrastructure and platform work

Infrastructure follows the same flow, with these additions:

- **Plan.** The plan names the affected resources and the blast radius: which clients or environments a mistake reaches.
- **Decide.** Platform conventions (network layout, identity, module contracts, code generator features) are ADRs in the repository that owns them.
- **Review.** The MR summarizes the infrastructure plan, or the generated diff for code generators, and calls out every destroy or replace. Raw plan output stays out of the MR.
- **Apply.** A person approves every apply, and the apply uses the reviewed plan. Agents run plans and checks with read-only credentials, apply only where the repository's CI allows it, and never approve their own change.
- **Release.** Packages and components are released from their own MR, and consumers update their pins in follow-up MRs.

Cloud resources are requested with a merge request to the platform team's code generator, never created by hand.

## OpenSpec

[OpenSpec](/ai-development/openspec-reference) is optional. A project that already uses it MAY keep the plan of large work as an OpenSpec change instead of `doc/plans/issue-<n>.md`, with no behavior specs, deleted when the epic closes. See [Using OpenSpec for large plans](/ai-development/openspec-reference#using-openspec-for-large-plans).

## Guidance for agents

The organization-wide Claude Code instructions give every agent the shared conventions: where plans and ADRs go, how issues and MRs are linked and closed, and when to stop and ask. When the issue and the accepted ADRs leave a product rule open (what a user pays, how long something lasts, who may do what), the agent asks the issue author. Current behavior and proposed ADRs do not settle a new rule.

Each step uses the skill that owns it:

- **`glab` or `gh`** for issues, epics, comments and MRs
- **`sf-commit-convention`** for branch names and commit messages
- **`sf-writing-style`** for any text a person reads
- **`adr-creator`** for ADRs

See [Skills and Agents](/ai-development/skills-and-agents) for how shared skills are installed. The project's `AGENTS.md` holds only what is specific to the project and cannot be read from the code, for example:

```markdown
## Decisions

ADRs in `doc/adr/` are binding unless superseded, deprecated or rejected. If a task conflicts with one, stop and ask.

## High-risk paths

Changes under `src/auth/` and `migrations/` take the `risk::high` label.
```

`AGENTS.md` links to the ADR index instead of copying it. A rule that must never be broken becomes a CI check or a hook, not a stronger sentence.

## References

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (plan mode, interviews, fresh-session review)
- [Claude Code settings reference](https://code.claude.com/docs/en/settings-reference#plansdirectory) (`plansDirectory`)
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), Google engineering practices
- [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/), DevOps Research and Assessment (DORA)
- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions), Michael Nygard
- [Coding Agents Love Decision Records](https://oreilly.com/radar/coding-agents-love-decision-records/), Duncan Davidson
