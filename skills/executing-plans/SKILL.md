---
name: executing-plans
description: Use when you have a written implementation plan to execute
---

# Executing Plans

## Overview

Route the plan to the right executor, review it critically, execute every task, report when done.

**Announce at start:** "I'm using the executing-plans skill to implement this plan."

## Step 1: Load and Review the Plan (always, before anything runs)

1. Read the plan file (produced by maestro:writing-plans).
2. Review it critically — identify questions or concerns about the plan.
3. If concerns: raise them with your human partner before starting.
4. If the plan is sound: create a todo per task and route per Step 2.

## Step 2: Route to the Right Executor

In a harness with subagents (this one), execution goes through subagents — the decision is *which shape*, keyed to the plan's `Dispatch:` tags you just read:

| Plan shape | Executor |
|---|---|
| Tasks need per-task review, or are coupled/sequential (`DEPENDS-ON` chains) | **maestro:subagent-driven-development** — the default |
| The `INDEPENDENT` set is **large (more than ~4 subagents), structured (2+ coordinated stages), OR repeated (3+ similar units)** — any one is enough | **maestro:dynamic-workflow-orchestration** — author a reusable fan-out |
| Subagents genuinely unavailable (rare, degraded environment) | The inline fallback below |

## Inline Fallback (only when subagents are unavailable)

For each task:
1. Mark the todo `in_progress`.
2. Follow each step exactly — the plan is written in bite-sized steps by design.
3. Run the verifications the step specifies.
4. Reference any skill the plan names at the point it names it.
5. Mark the todo `completed`.

**Run continuously.** Do not pause to check in between tasks, and do not post "should I continue?" or progress summaries. Stop only for: a blocker you cannot resolve, genuine ambiguity that prevents progress, or all tasks complete.

## When to Stop and Ask

**Stop executing immediately when:**
- You hit a blocker (missing dependency, failing test, an instruction you don't understand).
- The plan has a critical gap that prevents starting.
- Verification fails repeatedly.

Ask for clarification rather than guessing. Don't force through blockers. Return to Step 2 when your partner updates the plan or the fundamental approach needs rethinking.

## Invariants (whichever executor runs)

- Review the plan critically first; follow its steps exactly; never skip verifications.
- Reference any skill the plan names at the point it names it.
- No completion claim without a fresh tool-result from this session — **maestro:verification-before-completion** owns this gate.
- **Never start implementation on main/master without explicit user consent** — **maestro:using-git-worktrees** owns workspace isolation.
- After all tasks are complete and verified: **REQUIRED SUB-SKILL:** maestro:finishing-a-development-branch.
