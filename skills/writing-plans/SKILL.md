---
name: writing-plans
description: Use when you have a spec or requirements for a multi-step task, before touching code
---

# Writing Plans

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

**Announce at start:** "I'm using the writing-plans skill to create the implementation plan."

**Context:** If working in an isolated worktree, it should have been created via the `maestro:using-git-worktrees` skill at execution time.

**Save plans to:** `docs/maestro/plans/YYYY-MM-DD-<feature-name>.md`
- (User preferences for plan location override this default)

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle and is worth a
fresh reviewer's gate. When drawing task boundaries: fold setup,
configuration, scaffolding, and documentation steps into the task whose
deliverable needs them; split only where a reviewer could meaningfully
reject one task while approving its neighbor. Each task ends with an
independently testable deliverable.

## Dispatch Tagging (required on every task)

Every task MUST carry a `Dispatch:` tag. The executor reads it to decide what
can run in parallel, so the rule is mechanical and derived from the task's
**Files** and **Interfaces** blocks — not a judgment call.

- **`Dispatch: INDEPENDENT`** — the task's file set is disjoint from every
  other task's file set AND it consumes no other task's outputs. Independent
  tasks are safe to fan out to parallel subagents (ideally in isolated
  worktrees).
- **`Dispatch: DEPENDS-ON Task N[, Task M]`** — the task shares one or more
  files with those tasks, OR consumes their interfaces (their **Produces**).
  It must run after every task it lists.

**How to assign it:** after the **Files** blocks are written, compare every
task's file set against every other's — any shared path is a dependency edge.
Then check each **Interfaces → Consumes** block — a consumed output is a
dependency edge. Tag `INDEPENDENT` only when a task has no edges; otherwise
list the task ids it depends on. When unsure, tag `DEPENDS-ON` (sequential is
always safe; wrongly parallel is a merge conflict).

This reconciles "never parallelize coupled implementers" with parallel speed:
the executor (maestro:subagent-driven-development) fans out the
`INDEPENDENT` tasks concurrently and runs the rest in dependency order. When the
`INDEPENDENT` set is large, or many tasks repeat the same shape, the executor
should stop hand-sequencing dispatches and author a reusable fan-out with
maestro:dynamic-workflow-orchestration instead — so tag generously, since a
clean dependency graph is exactly what makes that workflow possible.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes).** The default rhythm is five beats,
and it is domain-agnostic — "test" means whatever observable check proves the
step in this domain:

- "Write the failing check" — a failing unit test where a test framework
  covers the change; the exact command + expected-failure output where none
  does (a script, a systemd unit, a compose stack)
- "Run it to make sure it fails"
- "Implement the minimal change to make it pass"
- "Run the check and make sure it passes"
- "Commit"

This rhythm exists to remove ambiguity, not as ceremony. Where two adjacent
actions are genuinely unambiguous you may state them together — but never
collapse away the exact check, signatures, commands, expected output, or
literal values. Those are guarantees, not steps (see No Placeholders below).

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use maestro:subagent-driven-development (recommended) or maestro:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking; if your harness has a native task system, mirror one task per plan task there as well — the plan file remains the durable record.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

## Global Constraints

[The spec's project-wide requirements — version floors, dependency limits,
naming and copy rules, platform requirements — one line each, with exact
values copied verbatim from the spec. Every task's requirements implicitly
include this section.]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Dispatch:** INDEPENDENT   (or: DEPENDS-ON Task 2, Task 5)

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `tests/exact/path/to/test.py`

**Interfaces:**
- Consumes: [what this task uses from earlier tasks — exact signatures]
- Produces: [what later tasks rely on — exact function names, parameter
  and return types. A task's implementer sees only their own task; this
  block is how they learn the names and types neighboring tasks use.]

- [ ] **Step 1: Write the failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/path/test.py::test_name -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pytest tests/path/test.py::test_name -v`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

**Infra/ops-shaped task — same contract, verification-shaped checks.** When the
deliverable is a script, service, or config with no test framework, the five
beats keep their meaning; the "test" is the exact command + expected output:

````markdown
### Task N: vLLM compose service for the AWQ model

**Dispatch:** INDEPENDENT

**Files:**
- Create: `compose/ai/docker-compose.vllm.yml`

**Interfaces:**
- Produces: OpenAI-compatible endpoint on :8000 (later tasks point clients at it)

- [ ] **Step 1: Capture the failing check**

Run: `curl -sf http://localhost:8000/v1/models`
Expected: FAIL — connection refused (service doesn't exist yet)

- [ ] **Step 2: Write the compose service**

```yaml
services:
  vllm:
    image: rocm/vllm:latest
    ports: ["8000:8000"]
    command: ["--model", "/models/Qwen3.5-27B-AWQ-4bit", "--quantization", "compressed-tensors"]
    volumes: ["/server/ai/models:/models:ro"]
```

- [ ] **Step 3: Bring it up and verify the check passes**

Run: `docker compose -f compose/ai/docker-compose.vllm.yml up -d && sleep 30 && curl -sf http://localhost:8000/v1/models`
Expected: JSON listing the model id

- [ ] **Step 4: Commit**

```bash
git add compose/ai/docker-compose.vllm.yml
git commit -m "feat: add vLLM AWQ service"
```
````

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write tests for the above" (without actual test code)
- "Similar to Task N" (repeat the code — the engineer may be reading tasks out of order)
- Steps that describe what to do without showing how (code blocks required for code steps)
- References to types, functions, or methods not defined in any task

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it. This is a checklist you run yourself — not a subagent dispatch.

**1. Spec coverage:** Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

**2. Placeholder scan:** Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks? A function called `clearLayers()` in Task 3 but `clearFullLayers()` in Task 7 is a bug.

**4. Dispatch consistency:** Does every task carry a `Dispatch:` tag? For each `DEPENDS-ON`, do the named tasks actually exist and produce what this task consumes? Does any pair of `INDEPENDENT` tasks secretly share a file? Fix mismatches.

If you find issues, fix them inline. No need to re-review — just fix and move on. If you find a spec requirement with no task, add the task.

## Optional: fresh-context plan review

Self-review above is yours and is always required. For a large, high-stakes,
or unusually long plan, *additionally* dispatch a separate fresh-context
reviewer to refute its completeness — a verifier with no memory of writing the
plan catches gaps that self-review's familiarity hides.

**How to dispatch it (do exactly this):**

1. Dispatch a fresh subagent with no memory of writing the plan — do not run
   this review in your own context. It is verdict-authority: pin it to the top
   model tier explicitly, never the session default by omission.
2. Build the subagent's prompt from the
   [plan-document-reviewer-prompt.md](plan-document-reviewer-prompt.md) template.
3. Pass the plan file path and the spec file path (absolute paths — the
   verifier reads both and checks the plan against the spec).
4. When it returns, treat every "Issues Found" item as a gap to fix in the plan
   before handoff.

## Capability / Roadmap (optional)

After the committed plan, you MAY append a clearly separated
`## Capability / Roadmap` section: high-value extensions beyond the current
spec — what would make this dramatically better. For each entry give:

- **Value** — one line on why it matters.
- **Approach** — the concrete way you'd build it (not a vague aspiration).
- **Feasibility** — does the codebase support it today, and roughly what would
  it cost? Drop anything you cannot actually substantiate.

This section is forward-looking only. It is **not** part of the plan to
execute, it must never leak into the committed tasks, and YAGNI still gates
what ships now. Keep it disciplined — three entries at most — and omit the
section entirely if nothing clears the bar.

## Execution Handoff

After saving the plan, offer the execution choice (via the native question tool if your harness has one):

**"Plan complete and saved to `docs/maestro/plans/<filename>.md`. Three execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task with a two-verdict review (spec + quality) between tasks; tasks tagged `INDEPENDENT` fan out in parallel, `DEPENDS-ON` tasks run in dependency order.

**2. Workflow fan-out** — when the `INDEPENDENT` set is large or many tasks repeat the same shape, I author a reusable scripted fan-out instead of hand-sequencing dispatches.

**3. Inline execution** — I execute tasks in this session with batch checkpoints.

**Which approach?"**

- Choice 1 → **REQUIRED SUB-SKILL:** maestro:subagent-driven-development
- Choice 2 → **REQUIRED SUB-SKILL:** maestro:dynamic-workflow-orchestration
- Choice 3 → **REQUIRED SUB-SKILL:** maestro:executing-plans
