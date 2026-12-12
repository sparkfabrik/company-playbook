/*
Description: Architecture Decision Records: recording the choices that shape a system
Sort: 50
*/

## TL;DR

An Architecture Decision Record (ADR) is a short markdown file that captures one architecturally significant decision: the context that forced it, what was decided, and its consequences. ADRs live in the project repository under `doc/adr`, numbered chronologically, and each carries a YAML frontmatter block so tooling and coding agents can index them. You write one when you make a choice that shapes the system; you read them before contradicting one.

ADRs are part of the [Development Lifecycle](/ai-development/development-lifecycle): the plan of a piece of work ends as ADRs and issues, and accepted ADRs bind both people and coding agents. Any work that needs an ADR is large work, and its ADRs are merged before any code.

## Why we record decisions

A codebase shows what was built, never why. Six months after a choice, the context is gone: the constraint that ruled out the obvious alternative, the incident that motivated the workaround, the trade-off that was accepted on purpose.

Recording decisions pays off three ways:

- **Nobody re-litigates settled questions.** When a record says "we moved away from X because Y", the team (and its AI agents) stops proposing X every quarter. The choice was conscious, and the record proves it.
- **Changes happen with the context in hand.** A decision made under constraints that no longer hold can be reversed deliberately, with a new record superseding the old one. The old record stays: knowing what _was_ decided, and why, is part of the system's history.
- **Coding agents stop guessing.** An agent that can read "layouts are built with component A, not framework B" does not generate framework B code. Without the record, it guesses from the code and sometimes guesses against a deliberate choice. We have seen an agent "fix" a cache bug by disabling the module that implemented the caching, because nothing told it the module was a decision.

## When to write one (and when not to)

An ADR records an **architecturally significant** decision: one that affects structure, non-functional characteristics, dependencies, interfaces, or construction techniques.

Good ADR material: which frontend framework, which CSS strategy, how configuration is deployed, which module owns a cross-cutting concern, why a platform service was adopted or abandoned.

Not ADR material: a button color, a refactoring that changes no contract, anything a linter already enforces, feature-level requirements (those are the issue's acceptance criteria).

**ADRs record technical decisions only.** A product rule the issue leaves open (what a member pays, how long something lasts) goes back to the issue author as a question. Neither a person nor an agent settles it in an ADR.

If the team would want to know about the choice a year from now before changing it, write the record. If it only matters until the merge request is merged, it belongs in the MR description.

## The format

We follow [Michael Nygard's format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions): Title, Status, Context, Decision, Consequences. One or two pages, full sentences, written as a conversation with a future developer.

Records live in `doc/adr/`, named `NNNN-short-noun-phrase.md` and numbered chronologically. A record is written with the status **accepted** from the start: its merge request is the proposal, and the record is in force once it merges, so no status needs changing after the review. Records whose status still says proposed on the main branch predate this rule; update them to accepted when you touch them. Numbers are never reused, and an accepted record is never edited to change the decision: a reversed decision is marked **superseded** by the record that replaces it, and both stay in the repository.

On top of the Nygard body, every record carries a **YAML frontmatter block**:

```markdown
---
title: 12. Use paragraphs for editorial layouts
description: >-
  A short, self-contained summary of the decision, at most 1024 characters:
  what was decided and the one reason that matters most.
status: accepted
date: 2026-08-20
---

# 12. Use paragraphs for editorial layouts

Date: 2026-08-20

## Status

Accepted

## Context

...
```

The frontmatter mirrors the body (`title` is the H1, `status` and `date` match the Status and Date sections) and adds the `description`: one to three plain sentences, understandable without opening the file, capped at 1024 characters, the same spirit as an AI skill description. The description is what makes the record discoverable at scale.

## How agents discover ADRs

The frontmatter exists because machines read it:

- **The generated `AGENTS.md` lists the records in force.** On Firestarter projects, the SparkFabrik Composer plugin scans `doc/adr` on every package run and adds every record except superseded, deprecated and rejected ones to the generated `AGENTS.md`, each as a linked title and one line; a status other than accepted shows next to the title. An agent entering the codebase sees the decisions in its very first context load without filling its context with every record.
- **Packages ship base decision sets.** Infrastructure packages contribute the standing decisions of their stack (one subfolder per package under `doc/adr`), so a new project starts with its foundational choices already recorded instead of an empty folder.
- **The `adr-creator` skill writes the standard.** The shared [sf-agents-harness](https://github.com/sparkfabrik/sf-agents-harness) skill walks you through creating a record conversationally, writes the frontmatter, backfills it on legacy records, and keeps the index current.

## Accepted ADRs bind agents

Every project's `AGENTS.md` states the rule: the ADRs on the main branch are binding unless superseded, deprecated or rejected, and an agent that finds a conflict between the code it is asked to write and an accepted ADR stops and asks. The same holds for people: to work against a decision, write a superseding record first.

## ADRs in the development lifecycle

The [Development Lifecycle](/ai-development/development-lifecycle) decides when a record is written and merged:

- **ADRs before code.** A structural or hard-to-reverse decision makes the work large. Its ADRs go in their own merge request, together with the plan, reviewed and merged before implementation starts. That merge request references the issue without closing it. A throwaway spike may come before it to test an option.
- **A decision found during the build stops the build.** The work becomes large work, and the ADR is merged before the build continues.
- **Decisions that fail are superseded.** A decision that fails during the work gets a new record that supersedes it; the accepted record is not edited.

If you are choosing _between technologies or structures_, it is an ADR; if you are describing _what a feature must do_, it is an acceptance criterion on the issue.

## Getting started on a project

1. Create `doc/adr/` (Firestarter projects get it scaffolded, along with `doc/how-to/` and `doc/reference/`).
2. Make the first record the meta-decision "Record architecture decisions" (the `adr-creator` skill or `adr init` creates it).
3. Add the rule that accepted ADRs bind agents to the project's `AGENTS.md`.
4. Write a record whenever a significant choice is made, in its own merge request, merged before the code that depends on it.
5. Before working against an existing decision, read its record; to change it, write a superseding one rather than editing history.
