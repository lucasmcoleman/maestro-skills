---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
---

# Systematic Debugging

## Overview

Random fixes waste time and create new bugs. Quick patches mask underlying issues.

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

**Violating the letter of this process is violating the spirit of debugging.**

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

If you haven't completed Phase 1, you cannot propose fixes.

## When to Use

Use for ANY technical issue: test failures, bugs in production, unexpected behavior, performance problems, build failures, integration issues.

**Use this ESPECIALLY when:**
- Under time pressure (emergencies make guessing tempting)
- "Just one quick fix" seems obvious
- You've already tried multiple fixes
- Previous fix didn't work
- You don't fully understand the issue

**Don't skip when:**
- Issue seems simple (simple bugs have root causes too)
- You're in a hurry (rushing guarantees rework)
- Manager wants it fixed NOW (systematic is faster than thrashing)

**Boundary:** for live-system/hardware/ops incidents with no cheap reproduction (crashes, thermal events, service failures), the same phases apply but the evidence comes from forensics (logs, sensors, reset reasons) and Phase 4's failing-test contract is replaced by its evidence substitute (Phase 4, Step 1).

## The Four Phases

You MUST complete each phase before proceeding to the next.

### Phase 1: Root Cause Investigation

**BEFORE attempting ANY fix:**

1. **Read Error Messages Carefully**
   - Don't skip past errors or warnings — they often contain the exact solution
   - Read stack traces completely; note line numbers, file paths, error codes

2. **Reproduce Consistently**
   - Can you trigger it reliably? What are the exact steps?
   - If not reproducible → gather more data, don't guess

3. **Check Recent Changes**
   - What changed that could cause this? Git diff, recent commits
   - New dependencies, config changes, environmental differences

4. **Gather Evidence in Multi-Component Systems**

   **WHEN system has multiple components (CI → build → signing; API → service → database; driver → runtime → library → app):**

   **BEFORE proposing fixes, add diagnostic instrumentation:**
   ```
   For EACH component boundary:
     - Log what data enters component
     - Log what data exits component
     - Verify environment/config propagation
     - Check state at each layer

   Run once to gather evidence showing WHERE it breaks
   THEN analyze evidence to identify failing component
   THEN investigate that specific component
   ```

   **Example (CI/signing pipeline):**
   ```bash
   # Layer 1: Workflow
   echo "IDENTITY: ${IDENTITY:+SET}${IDENTITY:-UNSET}"
   # Layer 2: Build script
   env | grep IDENTITY || echo "IDENTITY not in environment"
   # Layer 3: Signing script
   security list-keychains && security find-identity -v
   # Layer 4: Actual signing
   codesign --sign "$IDENTITY" --verbose=4 "$APP"
   ```
   **This reveals:** which layer fails (secrets → workflow ✓, workflow → build ✗).

   **Example (GPU inference stack — same technique, systems flavor):**
   ```bash
   # Layer 1: Driver sees the device?
   dmesg | grep -i amdgpu | tail -20; lspci | grep -i vga
   # Layer 2: Runtime enumerates it?
   rocminfo | grep -A5 "Agent"          # gfx target as expected?
   # Layer 3: Library built for this target?
   strings ./llama-server | grep -i gfx  # or check build flags / HSA_OVERRIDE env
   # Layer 4: Minimal repro at app level
   ./llama-server -m tiny.gguf -ngl 1    # smallest case that exercises the GPU path
   ```
   **This reveals:** whether the failure is driver, runtime, build-target, or app config — before touching any of them.

   **Independent probes can fan out.** When the per-layer checks don't depend on each other, dispatch read-only subagents to gather them in parallel (see maestro:dispatching-parallel-agents) and analyze the combined evidence yourself.

5. **Trace Data Flow**

   **WHEN error is deep in call stack:** see `root-cause-tracing.md` in this directory for the complete backward tracing technique. Quick version: where does the bad value originate? What called this with the bad value? Keep tracing up until you find the source. Fix at source, not at symptom.

### Phase 2: Pattern Analysis

1. **Find Working Examples** — locate similar working code in the same codebase.
2. **Compare Against References** — if implementing a pattern, read the reference implementation COMPLETELY. Don't skim.
3. **Identify Differences** — list every difference between working and broken, however small. Don't assume "that can't matter."
4. **Understand Dependencies** — what other components, settings, config does this need? What assumptions does it make?

### Phase 3: Hypothesis and Testing

1. **Form Single Hypothesis** — state clearly: "I think X is the root cause because Y." Write it down. Be specific.
2. **Test Minimally** — make the SMALLEST possible change to test the hypothesis. One variable at a time.
3. **Verify Before Continuing** — did it work? Yes → Phase 4. No → form NEW hypothesis. DON'T add more fixes on top.
4. **When You Don't Know** — say "I don't understand X." Don't pretend to know. Research or ask for help.

### Phase 4: Implementation

**Fix the root cause, not the symptom:**

1. **Create the Failing Reproduction** — the simplest possible reproduction, in either form:
   - **If the bug lives in code your test framework can exercise** (the default): a failing automated test, written BEFORE the fix. Use maestro:test-driven-development — its RED discipline applies in full.
   - **If no automated test can capture it** (environment, driver, hardware, external-service issues — observable check: the failure cannot be triggered from inside the test framework): substitute the evidence pair — the exact command that reproduces the symptom, with its failing output captured, so the same command can prove the fix. NEVER write a test that doesn't genuinely reproduce the bug just to satisfy the ritual — a fabricated test is worse than the documented command, because it certifies nothing.
   - Either way: you MUST have the failing reproduction in hand before fixing.

2. **Implement Single Fix**
   - Address the root cause identified. ONE change at a time.
   - No "while I'm here" improvements. No bundled refactoring.

3. **Verify Fix**
   - Test (or reproduction command) passes now? No other tests broken? Issue actually resolved?
   - The claim "fixed" needs fresh evidence per maestro:verification-before-completion; if your harness has a native end-to-end check (e.g. `/verify`), it is the strongest form for code changes.

4. **If Fix Doesn't Work**
   - STOP. Count: how many fixes have you tried?
   - If < 3: return to Phase 1, re-analyze with new information
   - **If ≥ 3: STOP and question the architecture (step 5)**
   - DON'T attempt Fix #4 without architectural discussion

5. **If 3+ Fixes Failed: Question Architecture**

   Pattern indicating an architectural problem: each fix reveals new shared state/coupling in a different place; fixes require "massive refactoring"; each fix creates new symptoms elsewhere.

   STOP and question fundamentals: Is this pattern fundamentally sound? Are we sticking with it through sheer inertia? Should we refactor rather than continue fixing symptoms?

   **Discuss with your human partner before attempting more fixes.** This is NOT a failed hypothesis — this is a wrong architecture.

## Red Flags - STOP and Follow Process

If you catch yourself thinking:
- "Quick fix for now, investigate later"
- "Just try changing X and see if it works"
- "Add multiple changes, run tests"
- "Skip the test, I'll manually verify"
- "It's probably X, let me fix that"
- "I don't fully understand but this might work"
- "Pattern says X but I'll adapt it differently"
- "Here are the main problems: [lists fixes without investigation]"
- Proposing solutions before tracing data flow
- **"One more fix attempt" (when already tried 2+)**
- **Each fix reveals new problem in different place**

**ALL of these mean: STOP. Return to Phase 1.**

## your human partner's Signals You're Doing It Wrong

- "Is that not happening?" — you assumed without verifying
- "Will it show us...?" — you should have added evidence gathering
- "Stop guessing" — you're proposing fixes without understanding
- "Ultra-think this" — question fundamentals, not just symptoms
- "We're stuck?" (frustrated) — your approach isn't working

**When you see these:** STOP. Return to Phase 1.

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Issue is simple, don't need process" | Simple issues have root causes too. Process is fast for simple bugs. |
| "Emergency, no time for process" | Systematic debugging is FASTER than guess-and-check thrashing. |
| "Just try this first, then investigate" | First fix sets the pattern. Do it right from the start. |
| "I'll write the test after confirming the fix works" | Untested fixes don't stick. The failing reproduction comes first. |
| "No test framework covers this, so skip the repro" | Then capture the reproducing command + failing output. The substitute is mandatory, not optional. |
| "Multiple fixes at once saves time" | Can't isolate what worked. Causes new bugs. |
| "Reference too long, I'll adapt the pattern" | Partial understanding guarantees bugs. Read it completely. |
| "I see the problem, let me fix it" | Seeing symptoms ≠ understanding root cause. |
| "One more fix attempt" (after 2+ failures) | 3+ failures = architectural problem. Question the pattern, don't fix again. |

## Quick Reference

| Phase | Key Activities | Success Criteria |
|-------|---------------|------------------|
| **1. Root Cause** | Read errors, reproduce, check changes, gather evidence | Understand WHAT and WHY |
| **2. Pattern** | Find working examples, compare | Identify differences |
| **3. Hypothesis** | Form theory, test minimally | Confirmed or new hypothesis |
| **4. Implementation** | Failing repro, fix, verify | Bug resolved, evidence fresh |

## When Process Reveals "No Root Cause"

If systematic investigation reveals the issue is truly environmental, timing-dependent, or external:

1. You've completed the process
2. Document what you investigated
3. Implement appropriate handling (retry, timeout, error message)
4. Add monitoring/logging for future investigation

**But:** 95% of "no root cause" cases are incomplete investigation.

## Supporting Techniques

Available in this directory:
- **`root-cause-tracing.md`** — trace bugs backward through the call stack to the original trigger
- **`defense-in-depth.md`** — add validation at multiple layers after finding root cause
- **`condition-based-waiting.md`** — replace arbitrary timeouts with condition polling

**Related skills:**
- **maestro:test-driven-development** — the failing-test contract for Phase 4, Step 1
- **maestro:verification-before-completion** — fresh evidence before claiming the fix worked
- **maestro:dispatching-parallel-agents** — fanning out independent evidence-gathering probes
