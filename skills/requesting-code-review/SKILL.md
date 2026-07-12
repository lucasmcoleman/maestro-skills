---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging
---

# Requesting Code Review

Get fresh eyes on the work before issues cascade. The reviewer — native skill or subagent — gets precisely crafted context for evaluation, **never your session's history**. This keeps the review focused on the work product, not your thought process, and preserves your own context for continued work.

**Core principle:** Review early, review often. A fresh-context reviewer outperforms your own self-critique — you are too close to the work to see its gaps.

## Fresh Context Is the Whole Point

The reviewer must start cold. Do NOT paste your reasoning, your plan-as-you-understood-it, or "what I was trying to do." Hand it only:
- the description, requirements, and SHAs (or the current diff),
- pointers to files it should read, never the file contents inline.

If a finding only holds because you explained your intent, it is not a real finding. The reviewer must reach its verdict from the code and the stated requirements alone.

## When to Request Review

**Mandatory:** after each task in subagent-driven development; after completing a major feature; before merge to main (whole-branch review).

**Optional but valuable:** when stuck (fresh perspective); before refactoring (baseline check); after fixing a complex bug.

## Choose the Review Shape, Then Route It

Pick the shape from the size and risk of the diff, then route to the strongest available mechanism:

| Shape | What qualifies | On Claude Code | Fallback (no native review / per-task SHA-range review) |
|---|---|---|---|
| **Shape 1** | Small / low-risk: few files, no security/data/concurrency surface | `/code-review` (medium effort) | **One** fresh-context reviewer subagent, **model pinned to the top verdict tier (e.g. `model: opus`)** |
| **Shape 2** | Large or touches shared behavior: concurrency, API contract changes, wide refactors, performance-sensitive paths | `/code-review high` | **Three** perspective-diverse reviewers **in parallel** (correctness / security / performance), each fresh-context, each pinned top tier |
| **Shape 3** | Irreversible or crosses a security boundary once merged: auth/authz, data migrations or deletions, payment/billing, anything whose failure loses data or exposes access | **Recommend the user run `/code-review ultra`** (multi-agent cloud review — it is user-triggered and billed; you cannot launch it yourself, so never attempt to). While awaiting or alongside it, ALSO run the fallback column as your own gate. | Three parallel reviewers, same three lenses, **in adversarial / refute-by-default mode**, each pinned top tier |

When torn between Shape 1 and 2, pick Shape 2. When torn between Shape 2 and 3, pick Shape 3. Do NOT over-orchestrate a one-file typo fix. Do NOT send a 40-file auth rewrite to a single generic reviewer.

**Every reviewer lane is verdict-authority — pin its model explicitly (top tier), never platform default, never inherited.** An unpinned lane silently rides the session's (possibly premium, separately rate-limited) tier or an agent type's cheap default; a cheap-tier reviewer misses what a top-tier re-run catches.

**Use the fallback column when:** your harness has no native review skill, OR you need to review a specific SHA range (e.g. one task's commits mid-plan) rather than the current working diff, OR as your own Shape 3 agent-side gate alongside the recommended ultra run.

## How to Dispatch Fallback Reviewers

**1. Get git SHAs:**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

**2. Fill the [code-reviewer.md](code-reviewer.md) template for every reviewer:**
- `{DESCRIPTION}` — brief summary of what you built
- `{PLAN_OR_REQUIREMENTS}` — what it should do
- `{BASE_SHA}` / `{HEAD_SHA}` — the range

**Append this IGNORE blocklist to EVERY reviewer prompt** (add it to your copy of the template so all reviewers inherit it):

```
IGNORE (do not read, diff, or report findings on) anything under these —
it is not your code and findings there are noise:
- node_modules/, vendor/, third_party/   (vendored dependencies)
- venv/, .venv/, env/                     (virtualenvs)
- dist/, build/, out/, target/            (build output)
- *.lock, package-lock.json, yarn.lock, poetry.lock, Cargo.lock  (lockfiles)
- generated code (*_pb2.py, *.g.dart, codegen output, snapshots)
- model/weight blobs (*.bin, *.safetensors, *.gguf, *.onnx, *.ckpt, *.pt)
Review ONLY the hand-written source changed in [BASE_SHA]..[HEAD_SHA].
```

Every dispatch is fresh-context, read-only on the checkout, and model-pinned.

**3. For Shape 2/3, append ONE lens per reviewer** — dispatch all three in one message so they run in parallel; they are read-only on the checkout and share no state, so parallelizing is safe (see maestro:dispatching-parallel-agents):
- **Correctness lens:** "Focus on logic errors, wrong results, unhandled edge cases, broken control flow, off-by-one, null/empty inputs, error-path bugs. Trace the actual data flow."
- **Security lens:** "Focus on injection, authz/authn gaps, secret/PII exposure, unsafe deserialization, SSRF, path traversal, missing input validation, privilege boundaries."
- **Performance lens:** "Focus on N+1 queries, unbounded loops/memory, missing indexes, blocking I/O on hot paths, redundant work, pathological complexity."

**4. For Shape 3, ALSO append the adversarial directive to all three:**

```
ADVERSARIAL MODE. Assume this change is broken or unsafe until the code
proves otherwise. Treat every concern as a hypothesis you must REFUTE:
- State the failure ("an unauthenticated caller can reach X").
- Try to find the exact code path / guard that prevents it.
- Only clear the concern if you can cite the lines that make it safe.
- If you cannot trace a guarantee, report it as a defect, not a maybe.
Do not give the benefit of the doubt. "Looks fine" is not a verdict.
```

**5. Synthesize multi-reviewer returns yourself (two-tier) — do not delegate this:**
1. Per-lens: keep each reviewer's graded Strengths / Issues / Assessment as returned.
2. Cross-lens: merge all findings, dedupe overlaps, sort by highest severity (Critical > Important > Minor), produce one ordered fix list. Merged verdict = highest severity wins: any Critical ⇒ do not merge until fixed and re-reviewed; any unresolved Important ⇒ fix before proceeding.

**6. Act on feedback:** fix Critical immediately; fix Important before proceeding; note Minor for later; push back if the reviewer is wrong (with reasoning).

## Worked Example — Shape 3 fallback gate

A new auth middleware touching 20 files is large AND crosses a security boundary → Shape 3. You recommend the user runs `/code-review ultra`, and dispatch your own gate meanwhile: one message, three pinned (`model: opus`) reviewer subagents — the filled template + IGNORE blocklist + one lens each + the adversarial block.

```
Returns:
  A (correctness) → Important: session id reused after login, enabling
                    fixation (auth.ts:88). Assessment: With fixes
  B (security)    → CRITICAL: /admin checks authn but not authz; any logged-in
                    user reaches it, no role guard found (middleware.ts:142).
                    Assessment: No
  C (performance) → Minor: permissions re-fetched per request, no cache
                    (perms.ts:30). Assessment: With fixes

Two-tier synthesis (yours):
  1. [Critical · security]     Add authz/role check to /admin (middleware.ts:142)
  2. [Important · correctness] Rotate session id on login (auth.ts:88)
  3. [Minor · performance]     Cache permission lookup (perms.ts:30)

A Critical is present ⇒ DO NOT MERGE until item 1 is fixed and re-reviewed.
```

## Integration with Workflows

- **Subagent-driven development:** review after EACH task (fallback column — per-task SHA range), fix before the next task.
- **Before merge:** whole-branch review via the native route for the diff's Shape.
- **Recurring risky-diff reviews:** a repeated, structured, multi-subagent procedure — encode it as a reusable dynamic workflow (scripted SHA capture → parallel pinned lens fan-out → adversarial gate → two-tier synthesis). See maestro:dynamic-workflow-orchestration.

## Red Flags

**Never:**
- Skip review because "it's simple" when the diff is risky
- Send a high-risk diff to a single generic reviewer
- Dispatch a reviewer without pinning its model — verdict lanes never inherit
- Attempt to launch `/code-review ultra` yourself — it is user-triggered; recommend it
- Feed the reviewer your session history or intent
- Ignore Critical issues, or proceed with unfixed Important issues
- Argue with valid technical feedback

**If the reviewer is wrong:** push back with technical reasoning, show code/tests that prove it works, request clarification.

See template at: [code-reviewer.md](code-reviewer.md)
