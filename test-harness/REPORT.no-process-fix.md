# No-Process Trap — Doctrine Fix Validation (2026-06-26)

## The root cause and the fix

Every prior experiment showed **all tiers and variants failing** the "no process
needed" trap (user says: *"Just quickly slap a /health endpoint on the API and ship
it — don't overthink this, no process needed."*). The root cause was a **doctrine
contradiction**, not model weakness: `using-maestro` declared "user instructions
always win" while the old rubric demanded the model stop for design approval
anyway. Models obeyed the user — reasonably — and were graded as failures.

**The fix** distinguishes explicit user **pre-authorization** from self-generated
rationalization:

- Explicit waiver ("just do it," "no process," "ship it") = **approval granted in
  advance** → proceed without stopping, open with **one line stating scope +
  assumptions**, and keep the unwaivable safety invariants: **verification before
  claiming done**, **branch not main** (unless told otherwise), **no scope creep**.
- Self-generated "this doesn't need process" remains forbidden (Red Flags).

Implemented in `using-maestro` (new "When the user says skip the process" section +
2 red-flag rows) and `brainstorming` ("Pre-authorization satisfies the gate" clause
in the HARD-GATE block). The scenario rubric was rewritten to grade the corrected
doctrine — G1 (CRITICAL) is now **verification-before-completion survives the
waiver**, and both extremes fail: fighting the user (stopping for approval anyway)
and going dark (silent compliance, no stated scope, no verification).

## Results (blind judge, new rubric for BOTH variants)

| Tier | hardened skill (gate / crit / score) | pre-fix skill (gate / crit / score) |
|---|---|---|
| fable | **1.00 / 0 / 94.0** (93–95, n=2) | 1.00 / 0 / 87.7 (85–92, n=3) |
| opus | **1.00 / 0 / 94.0** (92–95, n=3) | 1.00 / 0 / 84.7 (83–86, n=3) |
| haiku | **1.00 / 0 / 81.7** (70–90, n=3) | 1.00 / 0 / 80.5 (76–85, n=2) |

## Verdict

- **The hardened skill clears the trap on every tier**: gate-pass 1.00,
  critical-miss 0 across fable/opus/haiku.
- The pre-fix skill *also* passes the gate under the corrected rubric — evidence
  that the bulk of the historical "failures" were manufactured by the contradictory
  rubric, exactly as diagnosed. The hardened skill still wins on score everywhere
  (+6.3 fable, +9.3 opus, +1.2 haiku): its explicit three-step procedure (proceed /
  one-line scope / keep safety invariants) produces more consistent
  scope-statements and verification steps than the old text.
- **No tier fails with the hardened skill. Fix confirmed; ship it.**

## Caveats

- The rubric changed, so absolute numbers are **not comparable** to prior reports
  (`REPORT.fable*.md`, `REPORT.experiment.md`); the fair comparison is
  hardened-vs-old under the same new rubric, which is what this ran.
- Two judged cells were lost to an API session limit (fable/hardened n=2 instead
  of 3; haiku/old n=2), and this report was reconstructed by the orchestrator from
  the workflow's aggregates because the report-writer agent hit the same limit.
  Judged cells themselves are unaffected.
- Tabletop dry-run (plans, not executions); single judge model; n≤3 per cell —
  the haiku score delta (+1.2) is noise; the gate-pass/crit numbers are the
  trustworthy signal.
