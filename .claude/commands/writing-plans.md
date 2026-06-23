---
description: Use after brainstorming to create a detailed implementation plan before writing code
---

# Writing Plans

## Overview

Create thorough implementation plans for multi-step tasks before coding.

**Start with:** "I'm using the writing-plans skill to create the implementation plan."

**Save to:** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`

## Core Values

- Write plans assuming the engineer has zero context for this codebase
- Each task is the smallest unit that carries its own test cycle
- Follow DRY, YAGNI, and TDD principles
- Frequent commits after each task

## Plan Document Header

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** Follow superpowers:executing-plans or superpowers:subagent-driven-development

**Goal:** [Single sentence describing what this implements]

**Architecture:** [2-3 sentences on the approach]

**Tech Stack:** [Key technologies used]

## Global Constraints

[Project-wide requirements with exact values]

---
```

## Scope Check

If the feature spans multiple independent subsystems, break it into separate plans — each producing independently testable software.

## File Structure

Map all files to modify before defining tasks:
- One clear responsibility per file
- Well-defined interfaces between files
- Follow established codebase patterns
- Group files that change together

## Task Right-Sizing

Each task should:
- Include its own test cycle (write test → verify fails → implement → verify passes → commit)
- Represent a meaningful, independently reviewable unit
- Take roughly 15-30 minutes

## Bite-Sized Step Granularity

Each step within a task takes 2-5 minutes:
1. Write failing test
2. Verify failure (run test, see red)
3. Implement minimal code
4. Verify passing (run test, see green)
5. Commit with clear message

## Task Structure

Every task must include:
- **Exact file paths** (no ambiguity — no "the config file" or "the main module")
- **Complete code samples** for every step (not summaries or "similar to above")
- **Precise commands** with expected output
- **Interface definitions** (what this task consumes and produces)

## No Placeholders

Never use:
- "TBD" or "TODO"
- "Add error handling" (vague)
- "Similar to Task N"
- "See above"

Every step must show HOW, not just WHAT.

## Self-Review Checklist

Before finalizing the plan:

- [ ] Every requirement from the spec maps to a task
- [ ] No placeholder language (TBD, TODO, "similar to")
- [ ] Type and signature consistency across task boundaries
- [ ] Each task has a complete test cycle
- [ ] File paths are exact and unambiguous
- [ ] No tasks that do two independent things

## Execution Handoff

After saving the plan, offer:

> "Plan complete at `docs/superpowers/plans/<filename>.md`. How would you like to execute?
>
> **1. Subagent-Driven (recommended)** — Fresh agent per task, reviewed between iterations
>
> **2. Inline Execution** — Execute tasks in this session with checkpoints after each task"

Wait for the user's choice before proceeding.
