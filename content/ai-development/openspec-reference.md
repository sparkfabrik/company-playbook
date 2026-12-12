/*
Description: OpenSpec concepts, commands, and project file structure
Sort: 45
*/

> **Note**: OpenSpec is optional since 2026-12-12. The default way of working with coding agents is the [Development Lifecycle](/ai-development/development-lifecycle). A project that already uses OpenSpec MAY keep the plan of large work as an OpenSpec change instead of `doc/plans/issue-<n>.md`, with no behavior specs and deleted at close, as described in [Using OpenSpec for large plans](#using-openspec-for-large-plans). The spec and archive workflow on the rest of this page applies only to projects that choose full Spec-Driven Development.

## TL;DR

| What you need            | Where to look                                                                |
| ------------------------ | ---------------------------------------------------------------------------- |
| Workflow commands        | `/opsx:explore`, `/opsx:propose`, `/opsx:ff`, `/opsx:apply`, `/opsx:archive` |
| Step-by-step alternative | `/opsx:new` + `/opsx:continue`                                               |
| Check progress           | `openspec status --change <name>`                                            |
| Validate before archive  | `openspec validate <name>`                                                   |
| Main specs               | `openspec/specs/`                                                            |
| Active changes           | `openspec/changes/`                                                          |
| New to OpenSpec?         | Start with `/opsx:onboard` in a chat session                                 |
| Plans without specs      | [Using OpenSpec for large plans](#using-openspec-for-large-plans)            |

## Table of Contents

- [TL;DR](#tldr)
- [Overview](#overview)
- [The core flow](#the-core-flow)
- [Key concepts](#key-concepts)
- [Commands](#commands)
- [Project files reference](#project-files-reference)
- [Using OpenSpec for large plans](#using-openspec-for-large-plans)

## Overview

[OpenSpec](https://github.com/Fission-AI/OpenSpec) is an open-source, tool-agnostic framework for Spec-Driven Development. We use it with [Claude Code](/ai-development/tools-and-setup#claude-code). It also supports [other AI coding assistants](https://github.com/Fission-AI/OpenSpec#supported-tools), which matters when a project is shared with people outside the company.

For the methodology behind OpenSpec (why specs help, and a complete walkthrough of a feature implementation), see **[Spec-Driven Development](/ai-development/spec-driven-development)**. For where OpenSpec fits in our way of working, see the **[Development Lifecycle](/ai-development/development-lifecycle#openspec)**.

## The core flow

```
  explore ──────► create ──────► apply ──────► archive
     │               │              │              │
   understand      proposal       implement      merge specs
   the problem     specs          the tasks      into main
                   design                        specs
                   tasks
```

1. **Explore**: Understand the problem. Investigate the codebase, compare approaches, surface trade-offs. No code or artifacts are created yet.
2. **Create**: Define the change. OpenSpec generates a proposal, delta specs, design, and task list. Use `/opsx:ff` to create everything at once, or `/opsx:new` + `/opsx:continue` for step-by-step control.
3. **Apply**: Work through the implementation tasks, checking them off as you go.
4. **Archive**: When complete, delta specs merge into the main spec library and the change moves to the archive for audit history.

The flow is a recommendation, not a mandate. You can skip straight to `/opsx:ff` if you already understand the problem, or run `/opsx:explore` multiple times before creating anything. The only hard dependency is that you create a change before applying it, and apply before archiving.

## Key concepts

**Specs** (`openspec/specs/`) are the main specs: they describe how the system currently behaves, organized by domain. You can inspect them with the command-line interface (CLI):

```
$ openspec list --specs
Specs:
  auth-session     requirements 2
```

A spec contains structured requirements with concrete scenarios:

```markdown
# Auth Session Specification

## Purpose

Manage user session lifecycle including creation, validation, and authentication state.

## Requirements

### Requirement: Session Creation

The system SHALL create a session token upon successful authentication.

#### Scenario: Successful login

- GIVEN a user with valid credentials
- WHEN the user submits the login form
- THEN a session token is issued
- AND the user is redirected to the dashboard
```

**Changes** (`openspec/changes/`) are proposed modifications. Each change is a self-contained folder with everything needed to understand and implement it:

```
openspec/changes/add-session-timeout/
├── proposal.md           # Why and what (intent, scope, approach)
├── design.md             # How (technical decisions, architecture)
├── tasks.md              # Implementation checklist
└── specs/                # Delta specs
    └── auth-session/
        └── spec.md       # What's changing in the auth-session spec
```

You can check the status of a change with the CLI:

```
$ openspec status --change add-session-timeout
Change: add-session-timeout
Schema: spec-driven
Progress: 4/4 artifacts complete

[x] proposal
[x] design
[x] specs
[x] tasks

All artifacts complete!
```

**Delta specs** describe what's changing relative to the current specs, using `ADDED`, `MODIFIED`, and `REMOVED` sections. This is what makes OpenSpec work well for brownfield development: you specify the change, not the entire system:

```markdown
# Delta for Auth Session

## ADDED Requirements

### Requirement: Session Expiration

The system SHALL expire sessions after a configured duration of inactivity.

#### Scenario: Idle timeout

- GIVEN an authenticated user session
- WHEN 30 minutes pass without activity
- THEN the session token is invalidated
- AND the user is redirected to the login page
```

**Artifacts** are the documents within a change (proposal, specs, design, tasks). They build on each other but can be updated at any time as understanding deepens.

When a change is archived, its delta specs merge into the main specs. You can validate a change before archiving:

```
$ openspec validate add-session-timeout
Change 'add-session-timeout' is valid
```

And when you archive, the delta is applied to the main specs:

```
$ openspec archive add-session-timeout --yes
Specs to update:
  auth-session: update
Applying changes to openspec/specs/auth-session/spec.md:
  + 2 added
Totals: + 2, ~ 0, - 0, → 0
Specs updated successfully.
Change 'add-session-timeout' archived as '2026-03-09-add-session-timeout'.
```

The spec now describes the new behavior (4 requirements instead of 2), and the next change builds on the updated specs.

**Who maintains the specs?** The team that owns the domain owns its specs. Specs stay current naturally through the archive flow, since every change that touches a domain updates the relevant spec as part of its merge. If you notice a spec has drifted from reality (e.g., after a refactor that didn't use OpenSpec), update it directly or create a small change to realign it.

## Commands

Type these slash commands in a Claude Code session. Each command maps to a file in your repository under `.claude/commands/opsx/` that instructs the agent what to do. You can read or customize them like any other file.

**Workflow commands**, the full cycle from idea to archived specs:

| Command                  | What it does                                                                       |
| ------------------------ | ---------------------------------------------------------------------------------- |
| `/opsx:explore`          | Think through ideas, investigate the codebase, compare approaches; no code written |
| `/opsx:propose "<idea>"` | Describe what you want and get a complete proposal with every artifact ready       |
| `/opsx:ff <name>`        | Create a change with all artifacts at once (proposal, specs, design, tasks)        |
| `/opsx:apply`            | Implement tasks from the current change                                            |
| `/opsx:archive`          | Archive a completed change, merging delta specs into the main specs                |

**Step-by-step alternative**: use `/opsx:new` + `/opsx:continue` instead of `/opsx:ff` when you want to review and refine each artifact before moving to the next:

| Command            | What it does                                                     |
| ------------------ | ---------------------------------------------------------------- |
| `/opsx:new <name>` | Scaffold a change directory and show the first artifact template |
| `/opsx:continue`   | Create the next artifact (one at a time)                         |

**Additional commands:**

| Command              | What it does                                                               |
| -------------------- | -------------------------------------------------------------------------- |
| `/opsx:verify`       | Check that implementation matches the specs before archiving               |
| `/opsx:sync`         | Sync delta specs to main specs without archiving                           |
| `/opsx:bulk-archive` | Archive multiple completed changes at once                                 |
| `/opsx:onboard`      | Guided walkthrough of the full OpenSpec workflow; start here if you're new |

**CLI commands**: the `openspec` CLI complements the slash commands with direct operations you run in your terminal:

| Command                           | What it does                                                                                                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `openspec list`                   | List active changes                                                                                                                              |
| `openspec list --specs`           | List the main specs                                                                                                                              |
| `openspec status --change <name>` | Show artifact progress for a change                                                                                                              |
| `openspec validate <name>`        | Check that a change is valid before archiving                                                                                                    |
| `openspec show <name>`            | Display change details and artifacts                                                                                                             |
| `openspec archive <name>`         | Archive a change, merging delta specs into the main specs                                                                                        |
| `openspec schemas`                | List available workflow schemas. A schema defines which artifacts a change contains (e.g. `spec-driven` includes proposal, specs, design, tasks) |

These are especially useful in CI pipelines (e.g. `openspec validate` as a pre-merge check) and for quick inspections without opening an AI chat session.

Between creating and applying, review and refine the artifacts. They're just Markdown files. Edit them directly if needed. You can also run `openspec status --change <name>` at any point to check progress.

## Project files reference

`openspec init --tools claude` creates the following files. **Commit all of them**: there is nothing to `.gitignore`.

```text
your-project/
│
├── openspec/                          # Spec-driven development root
│   ├── config.yaml                    # Workflow schema and optional project context
│   ├── specs/                         # Main specs (empty at init, grows as you archive)
│   └── changes/                       # Active changes live here
│       └── archive/                   # Archived changes, dated
│
└── .claude/                           # Claude Code integration
    ├── commands/opsx/                 # Slash commands, one file per /opsx: command
    │   ├── propose.md
    │   ├── new.md
    │   ├── continue.md
    │   ├── ff.md
    │   ├── explore.md
    │   ├── apply.md
    │   ├── verify.md
    │   ├── sync.md
    │   ├── archive.md
    │   ├── bulk-archive.md
    │   └── onboard.md
    └── skills/                        # Skills (one folder each, with a SKILL.md)
        ├── openspec-propose/
        ├── openspec-new-change/
        ├── openspec-continue-change/
        ├── openspec-ff-change/
        ├── openspec-explore/
        ├── openspec-apply-change/
        ├── openspec-verify-change/
        ├── openspec-sync-specs/
        ├── openspec-archive-change/
        ├── openspec-bulk-archive-change/
        └── openspec-onboard/
```

To generate the integration for another assistant as well, pass it to the same flag (`openspec init --tools claude,cursor`); see the [supported tools list](https://github.com/Fission-AI/OpenSpec#supported-tools). You can initialize multiple tools at once.

## Using OpenSpec for large plans

In the [Development Lifecycle](/ai-development/development-lifecycle), a project that already uses OpenSpec MAY keep the plan of large work as an OpenSpec change instead of `doc/plans/issue-<n>.md`. The change carries no behavior specs: the Architecture Decision Records (ADRs) keep the why and the tests keep the behavior.

**Set up a schema without specs.** Create a project-local schema with only the proposal, design, and tasks artifacts, and make it the project default:

```bash
openspec schema init plan --artifacts proposal,design,tasks --default
```

Schema commands are marked experimental in the OpenSpec CLI, so check `openspec schema --help` after an upgrade.

**Write the plan as a change:**

- **`proposal.md`**: goal, non-goals, and the options considered
- **`design.md`**: the decisions, with links to the ADRs that record them
- **`tasks.md`**: one task group per child issue, ending with a short log of surprises and decisions updated as the work goes

The change is reviewed and merged with the ADRs, in their own merge request, before implementation starts. That merge request references the issue without closing it. An agent that resumes the work reads the change folder and the ticked task list and continues where the last session stopped.

**Close it without archiving.** When the epic closes, move each logged surprise or decision into an ADR or the epic's closing comment, note the last commit that held the change, and delete the change folder.

Projects without OpenSpec keep the plan in `doc/plans/issue-<n>.md`, as described in [Where the plan lives](/ai-development/development-lifecycle#where-the-plan-lives).
