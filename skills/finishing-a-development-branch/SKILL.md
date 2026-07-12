---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work
---

# Finishing a Development Branch

## Overview

Guide completion of development work by presenting clear options and handling the chosen workflow.

**Core principle:** Verify evidence → Detect environment → Present options → Execute choice → Clean up.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## Step 1: Confirm the Tests-Pass Evidence

maestro:verification-before-completion owns the gate: you may only be here if tests pass. Confirm you hold **fresh evidence from this session** — the message where the full suite ran green. If you cannot point to it, run the suite now:

```bash
# Project's test suite
npm test / cargo test / pytest / go test ./...
```

**If tests fail:** report the failures and stop. Cannot proceed to options until tests pass.

## Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
```

| State | Menu | Cleanup |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON` (normal repo) | Standard 4 options | No worktree to clean up |
| `GIT_DIR != GIT_COMMON`, named branch | Standard 4 options | Provenance-based (see Step 6) |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Reduced 3 options (no merge) | No cleanup (externally managed) |

## Step 3: Determine Base Branch

```bash
git merge-base HEAD main 2>/dev/null || git merge-base HEAD master 2>/dev/null
```

Or ask: "This branch split from main - is that correct?"

## Step 4: Present Options

Use your harness's structured question tool (e.g. `AskUserQuestion`) when it has one — the options below map one-to-one; fall back to the plaintext menu otherwise. Don't add explanation — keep options concise.

**Normal repo and named-branch worktree — exactly these 4 options:**

```
Implementation complete. What would you like to do?

1. Merge back to <base-branch> locally
2. Push and create a Pull Request
3. Keep the branch as-is (I'll handle it later)
4. Discard this work

Which option?
```

**Detached HEAD — present exactly these 3 options:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)
3. Discard this work

Which option?
```

## Step 5: Execute Choice

#### Option 1: Merge Locally

```bash
# Get main repo root for CWD safety
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# Merge first — verify success before removing anything
git checkout <base-branch>
git pull
git merge <feature-branch>

# Verify tests on merged result
<test command>
```

Then: cleanup worktree (Step 6), then delete branch:

```bash
git branch -d <feature-branch>
```

#### Option 2: Push and Create PR

```bash
git push -u origin <feature-branch>
gh pr create --title "<concise title>" --body "<summary of what and why>"
```

The option says "create a Pull Request" — pushing alone does not deliver it; `gh pr create` does (use your platform's PR mechanism if not GitHub). Report the PR URL.

**Do NOT clean up worktree** — the user needs it alive to iterate on PR feedback.

#### Option 3: Keep As-Is

Report: "Keeping branch <name>. Worktree preserved at <path>." **Don't cleanup worktree.**

#### Option 4: Discard

**Confirm first:**
```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait for exact confirmation. If confirmed:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

Then: cleanup worktree (Step 6), then force-delete branch: `git branch -D <feature-branch>`.

## Step 6: Cleanup Workspace

**Only runs for Options 1 and 4.** Options 2 and 3 always preserve the worktree.

Re-detect state and capture the worktree path BEFORE changing directory:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

Provenance decides who cleans up:

- **Normal repo (`GIT_DIR == GIT_COMMON`):** no worktree to clean up. Done.
- **Harness-provided worktree** (you entered it via a native tool, or its path is outside `.worktrees/`/`worktrees/`): the harness owns it — exit via the native tool (e.g. `ExitWorktree`). Never `git worktree remove` a workspace the harness created; that leaves phantom state it can't see.
- **Maestro-created worktree** (path under `.worktrees/` or `worktrees/` — created by maestro:using-git-worktrees):

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
git worktree remove "$WORKTREE_PATH"
git worktree prune  # Self-healing: clean up any stale registrations
```

## Quick Reference

| Option | Merge | Push+PR | Keep Worktree | Cleanup Branch |
|--------|-------|---------|---------------|----------------|
| 1. Merge locally | yes | - | - | yes |
| 2. Create PR | - | yes | yes | - |
| 3. Keep as-is | - | - | yes | - |
| 4. Discard | - | - | - | yes (force) |

## Common Mistakes

- **Skipping the evidence check** → merging broken code. Confirm a fresh green run first.
- **Pushing without creating the PR** → Option 2 under-delivered; the user chose "create a Pull Request," not "push."
- **Open-ended questions** → "What should I do next?" is ambiguous. Present exactly the structured options.
- **Cleaning up the worktree for Option 2** → the user needs it for PR iteration. Only Options 1 and 4 clean up.
- **Deleting the branch before removing the worktree** → `git branch -d` fails while a worktree references it. Merge, remove worktree, then delete.
- **Running `git worktree remove` from inside the worktree** → fails; `cd` to the main repo root first.
- **Raw-removing a harness-owned worktree** → phantom state; exit via the native tool instead.
- **No confirmation for discard** → accidental deletion; require the typed "discard".

## Red Flags

**Never:**
- Proceed with failing tests, or on evidence older than this session
- Merge without verifying tests on the merged result
- Delete work without typed confirmation
- Force-push without explicit request
- Remove a worktree before confirming merge success
- `git worktree remove` a workspace you didn't create — provenance check, native exit tool for harness-owned ones
- Report Option 2 complete without a PR URL

**Always:**
- Confirm fresh test evidence before offering options
- Detect environment before presenting the menu
- Present exactly 4 options (or 3 for detached HEAD)
- Get typed confirmation for Option 4
- Clean up worktrees for Options 1 & 4 only, per provenance
- `cd` to the main repo root before worktree removal, and `git worktree prune` after
