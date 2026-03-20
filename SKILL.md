---
name: long-horizon-setup
description: >
  Transforms a developer braindump into a complete long-horizon agent task scaffold.
  Creates docs/prompt.md (spec), docs/plans.md (milestones), docs/implement.md (runbook),
  and docs/documentation.md (status log) — then outputs a ready-to-use kickoff prompt.
  Use when starting a long-running autonomous coding session with Codex or similar agents.
license: MIT
metadata:
  author: msiatrak
  version: '1.0.0'
  tags: long-horizon, codex, agentic, planning, scaffold, autonomous, milestones
---

# Long-Horizon Task Setup

Transform a developer braindump into a complete autonomous agent scaffold: four structured docs files plus a ready-to-paste kickoff prompt.

## Overview

This skill follows the long-horizon Codex methodology: durable project memory in markdown files that an agent can revisit repeatedly. The four files prevent drift, scope creep, and lost context across long runs.

- **docs/prompt.md** — Frozen spec: goals, constraints, deliverables, "done when"
- **docs/plans.md** — Milestone roadmap with acceptance criteria and verification commands
- **docs/implement.md** — Runbook: how the agent must operate, scope rules, validation loop
- **docs/documentation.md** — Live status log: current milestone, decisions, how to run

## Process

### Step 1: Gather the braindump

If the user invoked the skill with their braindump text, use it directly. Otherwise, ask:

> "Describe the project you want to build. Include what it does, the tech stack (if known), key requirements, and anything you already know about the architecture or constraints. A rough brain-dump is fine."

### Step 2: Ask targeted clarifying questions

Use `AskUserQuestion` to ask **all of these at once** (one multi-question call):

1. **Tech stack** — What language/framework/runtime? (e.g. TypeScript + React, Python + FastAPI, etc.)
2. **Verification commands** — How will the agent verify quality? (e.g. `npm run test`, `npm run lint`, `npm run typecheck`, `pytest`, `cargo test`)
3. **Hard constraints** — Any non-negotiables? (e.g. "must work offline", "no external APIs", "must run in Docker", "must use PostgreSQL")
4. **Milestone granularity** — How many milestones? (suggest 8–16; smaller is safer for long runs)
5. **Done criteria** — What does "finished" look like? A smoke test? A demo flow? A specific command output?

If the braindump already answers some questions clearly, skip those and only ask what's missing.

### Step 3: Generate the four docs files

Create the `docs/` directory if it does not exist. Write all four files.

---

#### docs/prompt.md — Spec File

This file freezes the target so the agent does not "build something impressive but wrong."

Template structure:
```
# [Project Name]: Specification

> This file is the single source of truth for what we are building.
> The agent must treat this as immutable. Do not change scope without updating this file.

## Goals

[What the project must accomplish. Be specific.]

## Non-Goals

[What is explicitly out of scope for this run.]

## Tech Stack

[Language, framework, runtime, key libraries]

## Hard Constraints

[Performance, platform, behavioral, security constraints — anything non-negotiable]

## Deliverables

[Concrete artifacts that must exist when the run is done: files, endpoints, commands that work, features that function]

## Done When

[A specific, verifiable definition of done. Include the exact commands to run and what their output must look like.]

## Demo Flow

[Optional: a 2–3 minute walkthrough a non-technical person could follow to see the project working]
```

Fill in all sections from the braindump and clarifying answers. Be specific and concrete. Avoid vague language like "the app should be fast" — write "LCP under 2s on localhost" or leave performance out if it was not specified.

---

#### docs/plans.md — Milestone Plan

This file turns open-ended work into a sequence of checkpoints the agent can finish and verify independently.

Template structure:
```
# [Project Name]: Implementation Plan

> This is the execution roadmap. The agent works milestone by milestone.
> Do NOT skip ahead. Do NOT start a new milestone until the current one passes all validations.

## Guiding Principles

- [e.g. "Correctness over cleverness: stable types, tested operations"]
- [e.g. "Demo-ready at every milestone: keep a runnable state after each step"]
- [e.g. "Diffs stay scoped: don't expand scope inside a milestone"]

## Verification Commands (run after every milestone)

- [ ] [command 1]
- [ ] [command 2]
- [ ] [command 3]

## Milestones

### Milestone 01 — [Name] [ ]

**Scope**: [One sentence describing what this milestone achieves]

**Key files to create/modify**:
- [file paths]

**Acceptance criteria**:
- [Specific, binary criterion 1]
- [Specific, binary criterion 2]

**Verification**:
```
[exact commands to run]
```

**Stop-and-fix rule**: If any verification command fails, repair before proceeding to Milestone 02.

---

[Repeat for each milestone]

## Risk Register

| Risk | Likelihood | Mitigation |
|------|-----------|------------|
| [risk] | High/Med/Low | [mitigation] |

## Architecture Overview

[Brief description of the intended architecture: key modules, data flow, folder structure]
```

Generate milestones that are:
- Small enough to complete in one coherent agent loop (not too broad)
- Each one leaves the codebase in a working, verifiable state
- Ordered so early milestones build the foundation later ones depend on
- Last milestone is always a final verification sweep

Generate 8–16 milestones based on project complexity and the user's preference from Step 2.

---

#### docs/implement.md — Runbook

This file is how the agent must operate. It is the behavioral contract, not the what (that is prompt.md) or the sequencing (that is plans.md).

Template structure:
```
# [Project Name]: Execution Instructions

> You are implementing the project described in docs/prompt.md.
> docs/plans.md is the source of truth for milestone sequencing and acceptance criteria.
> This file tells you HOW to operate.

## Operating Rules

1. **Read before acting**: Before starting any milestone, re-read docs/prompt.md and the current milestone in docs/plans.md.

2. **One milestone at a time**: Complete Milestone N fully before starting Milestone N+1. Do not batch milestones.

3. **Validate after every milestone**: After completing a milestone, run ALL verification commands listed in docs/plans.md. Do not mark a milestone complete until all pass.

4. **Stop-and-fix**: If a verification command fails, fix the failure before moving on. Do not skip. Do not defer.

5. **Keep diffs scoped**: Do not expand scope beyond the current milestone. If you notice a problem outside the current milestone's scope, log it in docs/documentation.md under "Known Issues" and continue.

6. **Update docs/documentation.md continuously**: After completing each milestone, update the status section. Log decisions and why they were made.

7. **No silent assumptions**: If the spec is ambiguous on a point that affects implementation, pick the simpler interpretation, implement it, and log the decision in docs/documentation.md.

8. **Do not change docs/prompt.md**: The spec is frozen. If scope must change, stop and surface it.

## Milestone Loop (repeat for every milestone)

1. Read the milestone scope and acceptance criteria in docs/plans.md
2. Implement the milestone
3. Run all verification commands
4. If any fail: fix, re-run, repeat until all pass
5. Mark the milestone complete in docs/plans.md (`[ ]` → `[x]`)
6. Update docs/documentation.md: milestone status, decisions, known issues
7. Proceed to the next milestone

## Quality Commands

Run these commands (adapt to the project's actual tech stack):

```bash
[verification command 1]   # e.g. npm run lint
[verification command 2]   # e.g. npm run typecheck
[verification command 3]   # e.g. npm run test
[verification command 4]   # e.g. npm run build
```

## When You Are Done

After the final milestone passes all verifications:
1. Run the full verification suite one final time
2. Update docs/documentation.md status to "Complete"
3. Write a brief summary of what was built in docs/documentation.md
4. Output: "All milestones complete. Final verification passed."
```

Fill in the quality commands with the actual commands from Step 2.

---

#### docs/documentation.md — Status Log

This file is the shared memory and audit trail. It answers "what happened while I was away."

Template structure:
```
# [Project Name]: Documentation

> This file is updated continuously as milestones complete.
> It is the live record of project status, decisions, and how to run the project.

## Status

**Current milestone**: Milestone 01 (not started)
**Last updated**: [today's date]
**Overall**: In progress

| Milestone | Name | Status |
|-----------|------|--------|
| 01 | [name] | Not started |
| 02 | [name] | Not started |
[... all milestones ...]

## How to Run

```bash
[install command]
[start command]
[expected output / URL]
```

## Verification Commands

```bash
[all quality commands]
```

## Decisions

[Empty — agent fills this in as it works]

## Known Issues / Follow-ups

[Empty — agent fills this in as it works]

## Architecture Notes

[Brief description copied from plans.md — agent updates as implementation diverges from plan]
```

Fill in the milestone table from plans.md and the run/verify commands from the user's stack.

---

### Step 4: Output the kickoff prompt

After creating all four files, output the following kickoff prompt as a formatted code block for the user to copy and paste directly into Codex (or their agent of choice):

```
Read docs/prompt.md as the full project specification.
Read docs/plans.md as the milestone-by-milestone implementation plan.
Read docs/implement.md as your execution instructions — this is how you must operate.
Read docs/documentation.md to understand current status.

Your job: implement the project milestone by milestone, exactly as described in docs/implement.md.

Start with Milestone 01. Do not begin coding until you have read all four files.
```

Then add a short summary of what was created and remind the user:
- They can open `docs/plans.md` to review and adjust milestones before starting
- They can add constraints or deliverables to `docs/prompt.md` before kicking off
- The `docs/documentation.md` file is how they track what happened during a long run

## Notes

- Always create `docs/` relative to the user's current working directory (the project root)
- If a `docs/` directory already exists, check for conflicts before overwriting
- Milestone count: default to 10–12 for medium projects, 14–18 for large ones; ask if unclear
- Tech stack inference: if the user's braindump mentions framework files (package.json, Cargo.toml, go.mod, pyproject.toml), use those to infer verification commands
- If the braindump already contains a list of features, use those as the basis for milestone scoping — don't invent scope
