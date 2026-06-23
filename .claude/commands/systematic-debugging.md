---
description: Use when something is broken - investigates root causes before attempting fixes through a four-phase methodology
---

# Systematic Debugging

## Core Principle

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

Attempting solutions before understanding the underlying problem wastes time and creates additional bugs.

## The Four Phases

### Phase 1: Root Cause Investigation

- Read error messages carefully and completely
- Reproduce the issue consistently before attempting any fix
- Review recent changes (git log, git diff)
- Gather diagnostic evidence
- For multi-component systems: add instrumentation at each boundary to identify WHERE failures occur
- Trace data flow backward through call stacks

### Phase 2: Pattern Analysis

- Locate similar working code in the codebase
- Compare working vs broken implementations completely
- Identify ALL differences (not just the obvious ones)
- Understand dependencies between components

### Phase 3: Hypothesis and Testing

Apply the scientific method:

- Form ONE specific hypothesis about the root cause
- Test with minimal changes — one variable at a time
- Verify results before proceeding to next hypothesis
- Acknowledge knowledge gaps honestly rather than guessing

### Phase 4: Implementation

1. Create a failing test case that reproduces the bug FIRST
2. Implement ONE focused fix addressing the root cause
3. Verify the solution works
4. Verify no regressions

## The Three-Strike Rule

**If three or more fix attempts fail sequentially: STOP.**

This signals the underlying architecture may be flawed. Reassess fundamentally rather than continuing to patch symptoms. Ask your human partner before proceeding.

## Red Flags — You're Violating the Process

- Proposing a fix before completing Phase 1
- Multiple simultaneous changes ("let me try a few things")
- Skipping the failing test creation
- Continuing fix attempts after two failures without architectural reassessment
- "Quick fix" without investigation
- Changing multiple things at once
- Assuming you know the cause without evidence

## Verification After Fix

After implementing the fix:

1. Run the failing test you wrote — it must now pass
2. Run the full test suite — no regressions
3. Manually verify the original symptom is gone
4. Only then claim the bug is fixed

## Common Investigation Commands

```bash
# See what changed recently
git log --oneline -20
git diff HEAD~5

# Find where an error originates
grep -r "error message" .

# Check system/process state
ps aux | grep process-name

# Network/file issues
lsof -p <pid>
strace -p <pid>
```

## When to Ask for Help

- Three fix attempts have failed
- You cannot reproduce the issue consistently
- The root cause requires knowledge you don't have
- The fix would require architectural changes beyond the current scope
