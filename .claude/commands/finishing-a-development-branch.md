---
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completion of development work by presenting structured options for merge, PR, or cleanup
---

# Finishing a Development Branch

## Overview

Guide completion of development work by presenting clear options and handling the chosen workflow.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

**Core principle:** Verify tests → Detect environment → Present options → Execute choice → Clean up.

## The Process

### Step 1: Verify Tests

Before presenting options, verify tests pass:

```bash
npm test   # or cargo test / pytest / go test ./... as appropriate
```

**If tests fail:**
- Show failures
- State: "Cannot proceed with merge/PR until tests pass."
- Stop. Fix tests before continuing.

**If tests pass:** Continue to Step 2.

### Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
```

| State | Options | Cleanup |
|-------|---------|---------|
| `GIT_DIR == GIT_COMMON` (normal repo) | 4 options | No worktree to clean up |
| `GIT_DIR != GIT_COMMON`, named branch | 4 options | Provenance-based |
| `GIT_DIR != GIT_COMMON`, detached HEAD | 3 options (no merge) | No cleanup |

### Step 3: Present Options

**Normal repo / named-branch worktree — exactly 4 options:**

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

**Detached HEAD — exactly 3 options:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)
3. Discard this work

Which option?
```

### Step 4: Execute Choice

#### Option 1: Merge Locally

```bash
git checkout <base-branch>
git pull
git merge <feature-branch>
# Verify tests on merged result
# If merge succeeds: clean up worktree, then delete branch
git branch -d <feature-branch>
```

#### Option 2: Push and Create PR

```bash
git push -u origin <feature-branch>
# Then create PR via GitHub tools
```

**Do NOT clean up worktree** — user needs it for PR iteration.

#### Option 3: Keep As-Is

Report: "Keeping branch `<name>`. No cleanup performed."

#### Option 4: Discard

**Confirm first:**
```
This will permanently delete:
- Branch <name>
- All commits not merged elsewhere
- Worktree at <path> (if applicable)

Type 'discard' to confirm.
```

Wait for exact `discard` typed confirmation before proceeding.

## Quick Reference

| Option | Merge | Push | Keep Worktree | Delete Branch |
|--------|-------|------|---------------|---------------|
| 1. Merge locally | yes | — | — | yes |
| 2. Create PR | — | yes | yes | — |
| 3. Keep as-is | — | — | yes | — |
| 4. Discard | — | — | — | yes (force) |

## Common Mistakes

**Never:**
- Proceed with failing tests
- Merge without verifying tests on the merged result
- Delete work without explicit confirmation
- Force-push without explicit request
- Clean up worktrees you didn't create
- Run `git worktree remove` from inside the worktree being removed

**Always:**
- Verify tests before offering options
- Detect environment before presenting menu
- Present exactly 4 options (or 3 for detached HEAD)
- Get typed "discard" confirmation for Option 4
- Clean up worktree ONLY for Options 1 and 4
- `cd` to main repo root before any `git worktree remove`
