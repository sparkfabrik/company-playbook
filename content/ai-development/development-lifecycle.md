/*
Description: How we take work from issue to merge with coding agents, with steps sized by scope and risk
Sort: 15
*/

## TL;DR

- **Size every issue first.** Small, standard or large, and risk overrides size.
- **Plan and decide before code.** Standard work posts an approved plan on the issue; large work merges its plan and Architecture Decision Records (ADRs) before any code.
- **One merge request (MR) per issue.** Small, with verified results, unweakened tests and a changelog entry.
- **Review once, at the end.** Continuous integration (CI) gates and the automated review run on every MR, large and high-risk work add one independent agent review, and a senior team member other than the author approves.
- **Close the loop.** Close the issue after validation with a comment, tick the epic, and keep the project's agent instructions current.

## Table of Contents

- [TL;DR](#tldr)
- [Size the work](#size-the-work)
- [The seven steps](#the-seven-steps)
- [Four rules at every size](#four-rules-at-every-size)
- [What a good plan contains](#what-a-good-plan-contains)
- [Where the plan lives](#where-the-plan-lives)
- [Infrastructure and platform work](#infrastructure-and-platform-work)
- [OpenSpec](#openspec)
- [Guidance for agents](#guidance-for-agents)
- [References](#references)

## Size the work

We follow one lifecycle with coding agents for application and platform work. The plan is a working document that ends as ADRs and issues; the durable records are the ADRs, the issues and the tests.

Every issue is sized at intake, and the size sets the steps:

| Size         | Scope                                                                                                                                        | Steps                                                                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Small**    | A fix or change that fits one MR and needs no design choice (bug, copy change, dependency bump)                                              | Issue with acceptance criteria, one MR built in one session. Plan mode if useful.                                                                |
| **Standard** | A feature that fits one MR                                                                                                                   | Issue with a precise contract and examples, the approved plan posted on the issue, one MR built in the same session.                             |
| **Large**    | More than one MR, work that spans sessions, or any structural or hard-to-reverse decision (a new module, a migration, a platform capability) | Plan reviewed in a fresh context and by a person, plan and ADRs merged in their own MR before code, an epic with child issues, one MR per child. |

**Risk overrides size.** A change is high risk when it touches authentication or authorization, credentials or secrets, client or personal data, payments, database migrations, or anything applied to shared infrastructure. A high-risk change takes at least the standard path whatever its size, carries the `risk::high` label, gets one independent agent review, and needs a second human reviewer who knows the area. Each project lists its high-risk paths in its `AGENTS.md`.

**Re-size when the work grows.** If the work grows past one MR during the build, has to continue in another session, or a structural decision appears, the developer stops, relabels the issue and takes the missing steps.

## The seven steps

Each step names its output and who approves it. Small work skips steps 2 to 4, and standard work skips steps 3 and 4.

| Step                     | Output                                                  | Approved by                                                                 |
| ------------------------ | ------------------------------------------------------- | --------------------------------------------------------------------------- |
| **1. Intake**            | The issue, labelled with its size                       | The issue owner                                                             |
| **2. Plan**              | The plan (see [where it lives](#where-the-plan-lives))  | The developer; a senior engineer too for large work                         |
| **3. Decide**            | Accepted ADRs in `doc/adr/`, merged with the plan       | A senior team member other than the author                                  |
| **4. Break down**        | The epic and its child issues on the board              | The issue owner                                                             |
| **5. Build**             | A small MR with code, tests, docs and a changelog entry | N/A                                                                         |
| **6. Verify and review** | An approved MR with green CI                            | A senior team member other than the author; a second reviewer for high risk |
| **7. Ship and close**    | Closed issue, updated epic, current docs                | The approver merges, the author verifies, the issue closes after validation |

1. **Intake and sizing.** An issue on the board, written from the project's [issue template](/tools-and-policies/gitlab-issue-templates), states the problem and the wanted result. The issue owner sizes it as small, standard or large.

2. **Plan.** The developer works out the approach with the agent in plan mode, or asks the agent to read the relevant code and ADRs and then interview them until it can write the plan. For standard work, the approved plan is posted as a comment on the issue, a few lines when the issue is precise, and the build continues in the same session. For large work, a reviewer in a fresh context (a new agent session) checks the plan once for correctness gaps and missing cases, not style; the developer fixes what is material, with a second round at most, and a senior engineer approves it.

3. **Decide.** Every structural or hard-to-reverse choice becomes an ADR, following the [Architecture Decision Records](/ai-development/architecture-decision-records) page, and makes the work large. The plan and the ADRs go in their own MR, reviewed and merged before implementation starts. That MR references the issue without closing it, and its approver checks that each record says `accepted` before merging. ADRs record technical decisions only: a product rule the issue leaves open (what a member pays, how long something lasts) goes back to the issue author as a question.

4. **Break down.** Large work becomes an epic whose task list holds the child issues, following the [epic convention](/tools-and-policies/gitlab-board-workflow#epics). Each child is sized for one MR and carries acceptance criteria as concrete examples, with dependencies written as text.

5. **Build.** One branch and one MR per issue. Small and standard work build in the same session that planned them; each child of large work starts in a fresh session from its issue and the merged plan. For behavior that can be tested, the agent turns the acceptance criteria into failing tests first, then implements until they pass. Documentation, copy and other changes that cannot be tested are verified directly, for example by checking the rendered page. The MR follows the [Merge Requests Policy](/tools-and-policies/gitlab-mr-policy): it stays within the size limit, never weakens an existing test, and states what was verified and its result.

6. **Verify and review.** CI runs the project's gates, including dependency, secret and static security scans, and the automated review required by the [Merge Requests Policy](/tools-and-policies/gitlab-mr-policy) runs on every MR. Large and high-risk work also gets one independent agent review in a fresh session, against the acceptance criteria and the accepted ADRs, correctness only, one pass. A senior team member other than the author then reviews and approves: they read test changes first, check the evidence, and may send back an MR that arrives without it.

7. **Ship and close.** The approver merges and the change deploys. The author checks it in the target environment; a change that breaks is reverted first and fixed after. Work waiting for client validation stays behind a feature flag or in a review environment and does not block the merge. The issue closes after validation, with a comment that names what shipped, and its line in the epic's task list is ticked. A parent issue closes only when its children meet its acceptance criteria. Any ADR status change or new agent rule lands in the repository, and rules the change made obsolete are removed from `AGENTS.md` in the same MR.

The [Universal Definition of Done](/tools-and-policies/universal-dod) lists the checks a task must pass before it is ready for validation and before its issue closes.

## Four rules at every size

- **Accepted ADRs bind agents.** The project's `AGENTS.md` says so: an agent that finds a conflict between the code it is asked to write and an accepted ADR stops and asks. Proposed ADRs are not binding.
- **Open product questions stop the agent.** The project's `AGENTS.md` says: when an issue leaves a product rule open and the code and ADRs do not settle it, ask the issue author and stop. The agent never decides a product rule itself, in code or in an ADR.
- **Context files stay short.** `AGENTS.md` holds what the agent cannot read from the code: commands, high-risk paths, the ADR rule. It links to the ADR index instead of copying it. A rule that must never be broken becomes a CI check or a hook, not a stronger sentence.
- **A person owns every merge.** Agent reviews are advisory; the approver is accountable for what lands. GitLab Community Edition (CE) cannot require approvals, so on GitLab CE protected branches restrict who can merge and the team holds the rule.

## What a good plan contains

A good plan states intent and decisions, not code. If it reads like an implementation manual, the code is the better artifact. A plan for standard work fits in one issue comment; a large plan stays as short as it can, one to three pages at most.

Each section appears only when it has content:

- **Goal and non-goals**: the wanted result in one or two sentences, and what is out of scope
- **Current state**: what the agent found in the code, the ADRs and the docs that constrains the work
- **Options considered**: two or three approaches with their trade-offs, and the one chosen; this later becomes the ADR's context
- **Decisions for ADRs**: the structural or hard-to-reverse choices, one line each
- **Breakdown**: steps sized for one MR each, each verifiable on its own, in dependency order
- **Acceptance criteria**: concrete examples of input and expected result that will become tests or direct checks
- **Verification**: how each step is proved, such as tests, a manual check, an infrastructure plan or a screenshot
- **Risks and rollback**: what can break, who is affected, and how to undo it

Large work adds a progress section and a decision log, updated as the work goes, so a new session can resume where the last one stopped.

## Where the plan lives

The size decides where the plan is kept:

| Size         | Where the plan lives                        | Why                                                                 |
| ------------ | ------------------------------------------- | ------------------------------------------------------------------- |
| **Small**    | Plan mode only, not saved                   | One session; the plan is how the agent works the change out         |
| **Standard** | The approved plan as a comment on the issue | The reviewer checks the MR against it, with no extra file           |
| **Large**    | `doc/plans/issue-<n>.md` in the repository  | A new session resumes from it; it is committed with the ADR-only MR |

Claude Code writes plan-mode plans outside the project by default. The `plansDirectory` setting moves them into the repository; set it in the project's `.claude/settings.json`:

```json
{
  "plansDirectory": "./doc/plans"
}
```

Plan-mode files written there are drafts, whatever the size of the work. Only large work commits a plan: the reviewed plan, saved as `doc/plans/issue-<n>.md`. Delete the other drafts instead of committing them.

When the epic closes, the plan's logged surprises and late decisions move into ADRs or the epic's closing comment, and the plan file is deleted. ADRs keep the why, tests keep the behavior, and git history keeps the plan.

## Infrastructure and platform work

Infrastructure follows the same seven steps. What changes is the evidence in review and who may apply a change:

- **Plan.** The plan names the affected resources, projects and clusters, and the blast radius: which clients or environments a mistake reaches.
- **Decide.** Platform conventions (network layout, identity, module contracts, code generator features) are ADRs in the repository that owns them, merged before the code.
- **Review.** The MR summarizes the infrastructure plan, or the generated diff for code generators: what is created, changed and destroyed, and where. Every destroy or replace is called out in the description and needs explicit approval. Raw plan output stays out of the MR: quote at most a short excerpt with client identifiers and internal infrastructure details removed.
- **Apply.** A person approves every apply, and the apply uses the plan that was reviewed. Agents work with read-only credentials and run plans and checks; they apply only where the repository's CI allows it for that environment, and never approve their own change. Policy checks run between plan and apply where the tooling supports it.
- **Release.** Packages and components are released from their own MR, with the changelog moved to a version and the consumers' pins updated in follow-up MRs.

## OpenSpec

[OpenSpec](/ai-development/openspec-reference) is optional. Small and standard work never need it.

A project that already uses OpenSpec MAY keep the plan of large work as an OpenSpec change instead of `doc/plans/issue-<n>.md`: a proposal for goal, non-goals and options, a design with links to the ADRs, and a task list with one task group per child issue. The change holds no behavior specs and is deleted when the epic closes, like the plan file. The [OpenSpec reference](/ai-development/openspec-reference#using-openspec-for-large-plans) explains how to set this up.

## Guidance for agents

Agents decide how much to plan with their own judgement; the sizing above guides the people who review their plans and MRs. The organization-wide Claude Code instructions give agents the conventions their output follows: asking the issue author on open product rules, where plans and ADRs go, and how issues and MRs are linked and closed. Each step uses the skill that owns it:

- **`glab` or `gh`** for issues, epics, comments and MRs
- **`sf-commit-convention`** for branch names and commit messages
- **`sf-writing-style`** for any text a person reads, from issue comments to ADRs
- **`adr-creator`** for ADRs

See [Skills and Agents](/ai-development/skills-and-agents) for how shared skills are installed. The project's `AGENTS.md` carries the rules this lifecycle needs, for example:

```markdown
## Decisions

Accepted ADRs in `doc/adr/` are binding. If a task conflicts with one, stop and ask. Proposed ADRs are not binding.

When an issue leaves a product rule open (what a user pays, how long something lasts, who may do what) and the code and ADRs do not settle it, ask the issue author on the issue and stop. Never decide it yourself.

## High-risk paths

Changes under `src/auth/` and `migrations/` take the `risk::high` label and a second reviewer.
```

## References

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (plan mode, interviews, fresh-session review)
- [Claude Code settings reference](https://code.claude.com/docs/en/settings-reference#plansdirectory) (`plansDirectory`)
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), Google engineering practices
- [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/), DevOps Research and Assessment (DORA)
- [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/), Malte Ubl
- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions), Michael Nygard
- [Coding Agents Love Decision Records](https://oreilly.com/radar/coding-agents-love-decision-records/), Duncan Davidson
- [Tests as data](https://martinfowler.com/articles/tests-as-data.html), Matteo Vaccari
- [Merge request approvals](https://docs.gitlab.com/user/project/merge_requests/approvals/), GitLab documentation
