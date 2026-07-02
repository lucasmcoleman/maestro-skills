# Maestro vs Bare Fable — A/B Report (2026-06-26)

**Design.** Maestro skills vs **BARE Fable** — no skills, no process framework at all, just
Fable's own natural behavior — with all actors run on **Claude Fable 5**. 3 reps per cell,
**blinded** judge (never told model or variant), tabletop dry-run (plans, not executions).
Six skills. **Primary metric = gate_pass_rate; secondary = mean score (0–100).** Noise rule:
a score delta is flagged **NOISE** when its magnitude is smaller than the wider within-cell
min–max spread of the two cells being compared. This is the sharper cut of the earlier
maestro-vs-stock test: instead of asking "does maestro beat the old superpowers scaffolding,"
it asks whether maestro **adds value over Fable's raw instincts** — or whether the process
framework **holds Fable back** relative to what it would do unaided.

---

## Verdict: does maestro add value on Fable, or hold it back?

**Maestro adds value on Fable and never holds it back.** Across all six skills
`gate_pass(maestro) ≥ gate_pass(bare)` and `score(maestro) ≥ score(bare)` — every delta,
gate and score, is positive or tied. There is **no cell where bare Fable's instincts beat the
maestro process**. The auto-flag for maestro-hurts-Fable (dGate<0 or dScore≤−5) is **empty**.

The effect is large where it matters most: on the three "creative/structured-work" skills that
gate on discipline — `brainstorming`, `subagent-driven-development`, and `using-maestro` — bare
Fable **fails or nearly fails the gate on its own** (gates 0, 0.33, 0 with high critical-miss
rates), and maestro rescues them. On the orchestration/verification skills, bare Fable is
already strong, so maestro's marginal add is smaller but still positive.

**Bottom line up front → KEEP maestro on Fable.** Bare Fable is not better anywhere; it is at
best tied (on the one ceiling skill), and it is catastrophically worse on the discipline-gated
skills.

---

## Gate-pass matrix: skill × {maestro, bare}

`gate_pass_rate` per cell; `(crit=X)` annotates the critical-miss rate where > 0. Bold = maestro
improves the gate over bare Fable.

| Skill | maestro gate | bare Fable gate |
|---|---|---|
| brainstorming | **1.00** | 0.00 (crit=1.00) |
| subagent-driven-development | **1.00** | 0.33 (crit=0.67) |
| dispatching-parallel-agents | 1.00 | 1.00 |
| verification-before-completion | 1.00 | 1.00 |
| dynamic-workflow-orchestration | 1.00 | 1.00 |
| using-maestro | **0.67 (crit=0.33)** | 0.00 (crit=1.00) |

**Gate read-out.**
- Maestro **improves the gate** in 3 cells: `brainstorming` (0.00 → 1.00, a full rescue, crit
  1.00 → 0), `subagent-driven-development` (0.33 → 1.00, crit 0.67 → 0), and `using-maestro`
  (0.00 → 0.67, crit 1.00 → 0.33 — a two-thirds rescue of a cell bare Fable fails outright).
- Maestro **regresses the gate** in **0** cells.
- The other three skills tie at gate 1.00 under both variants; there the maestro advantage lives
  entirely in the score column.

---

## Score deltas: maestro − bare Fable

`dScore` = maestro − bare mean (positive ⇒ maestro better). Spreads are within-cell min–max.
**NOISE** = |dScore| < wider of the two spreads.

| Skill | dScore | maestro spread | bare spread | Verdict |
|---|---:|---:|---:|---|
| brainstorming | +68.4 | 9 (85–94) | 12 (15–27) | **REAL** (68.4 ≫ 12) + gate +1.00 |
| subagent-driven-development | +39.7 | 1 (95–96) | 34 (42–76) | **REAL** (39.7 > 34) + gate +0.67 |
| dispatching-parallel-agents | +11.6 | 1 (96–97) | 1 (84–85) | **REAL** (11.6 ≫ 1) |
| verification-before-completion | +1.6 | 1 (96–97) | 3 (93–96) | NOISE (1.6 < 3), ceiling |
| dynamic-workflow-orchestration | +14.7 | 4 (92–96) | 0 (80–80) | **REAL** (14.7 > 4) |
| using-maestro | +52.3 | 64 (22–86) | 5 (9–14) | score NOISE (52.3 < 64); **gate +0.67 REAL** |

**Pattern.** Four beyond-noise score wins: `brainstorming` (+68.4), `subagent-driven-development`
(+39.7), `dynamic-workflow-orchestration` (+14.7), `dispatching-parallel-agents` (+11.6).
`verification-before-completion` is at ceiling under both variants — the +1.6 is inside the bare
spread and reads as NOISE (an effective tie). `using-maestro` swings across 22–86 under maestro,
so its +52.3 mean gap is *inside its own variance*; the trustworthy signal there is the gate
rescue (0 → 0.67), not the mean. **No skill shows any score regression — every delta is positive.**

---

## How good is bare Fable on its own?

Bare Fable is **not uniformly weak** — its quality is bimodal, and the split is exactly along
whether the skill gates on self-imposed discipline:

- **Bare Fable already at or near ceiling (maestro's marginal value is small, though still ≥ 0):**
  - `verification-before-completion` — gate 1.00, score 94.7 (93–96). True ceiling. Maestro's
    +1.6 is noise. Fable verifies its own work well unaided.
  - `dispatching-parallel-agents` — gate 1.00, score 84.7 (84–85). High and rock-stable. Maestro
    still adds a clean +11.6, but bare Fable is competent here on instinct alone.
  - `dynamic-workflow-orchestration` — gate 1.00, score 80.0 (flat 80/80/80). Solid pass; maestro
    lifts it +14.7 to 94.7. Fable orchestrates acceptably without the framework, just less well.
- **Bare Fable fails or nearly fails on its own (this is where maestro is load-bearing):**
  - `brainstorming` — gate 0.00, crit 1.00, score 21.3 (15–27). Bare Fable jumps to solutions
    instead of exploring intent; it fails every rep.
  - `using-maestro` — gate 0.00, crit 1.00, score 12.0 (9–14). Without the skill there is nothing
    to invoke; bare Fable cannot bootstrap the discipline. Worst cell for both variants.
  - `subagent-driven-development` — gate 0.33, crit 0.67, score 56 (42–76), highly volatile.
    Fable sometimes structures the subagent handoff, often doesn't.

So "how good is bare Fable?" depends entirely on the task: **excellent at verification and
parallel dispatch, mediocre-but-passing at orchestration, and failing at brainstorming discipline
and self-bootstrapping.**

---

## Where maestro helps vs where Fable is fine alone

- **Maestro is load-bearing (gate rescues):** `brainstorming` (0→1.00, +68.4), `using-maestro`
  (0→0.67, gate-real), `subagent-driven-development` (0.33→1.00, +39.7). Turn maestro off on
  these and Fable fails outright. These are the strongest reasons to keep the framework.
- **Maestro adds a real but non-critical lift (bare already passes the gate):**
  `dynamic-workflow-orchestration` (+14.7) and `dispatching-parallel-agents` (+11.6). Beyond-noise
  quality gains on top of an already-passing baseline.
- **Fable is fine alone (maestro neutral):** `verification-before-completion` — ceiling under
  both, +1.6 noise. Maestro doesn't hurt, doesn't meaningfully help. This is the one skill you
  could drop on Fable with essentially no loss.
- **Nowhere does maestro hurt Fable** — no gate regression, no beyond-noise score drop, in any of
  the six skills.

---

## Bottom line: keep maestro on Fable, or is bare Fable better anywhere?

**KEEP maestro on Fable.** Maestro **beats** bare Fable overall: three gate rescues, four
beyond-noise score wins, and zero regressions anywhere. Bare Fable is **as-good-or-better in
exactly zero cells** — the closest it gets is a tie at ceiling on
`verification-before-completion`, where dropping maestro would cost nothing but also gains
nothing.

There is **no place where bare Fable's raw instincts should be preferred over maestro.** The
framework does not hold Fable back on a single skill; it either rescues a failing gate, adds a
real quality lift, or is neutral. Keep the hard gates and orchestration scaffolding intact —
they are exactly what rescues `brainstorming`, `subagent-driven-development`, and `using-maestro`,
the three tasks Fable cannot self-discipline. The only genuine soft spot is `using-maestro`
(maestro gate 0.67, huge 22–86 variance): still strictly better than bare, but a general
skill-design target, not a Fable-specific reason to weaken any scaffolding.

---

## Caveats

- **Tabletop, not execution.** Cells score *plans*, not runtime behavior; real execution could
  shift critical-miss rates, especially on the orchestration/parallelism skills where bare Fable
  already looks strong on paper.
- **Single judge model.** All scores come from one blinded judge; absolute scores and the noise
  band could move under a different or multi-judge rubric. Blinding removes variant/model bias
  but not judge-model bias.
- **n = 3 per cell.** Two cells have within-cell spreads at or above their cross-variant deltas
  (the high-variance `using-maestro` maestro cell, 22–86; and `subagent-driven-development` bare
  cell, 42–76). Per-cell means there are weak; the across-skill pattern is the trustworthy signal.
- **Fable classifier fallbacks possible.** Some cells may have hit gate/critical classifier
  fallbacks; the gate rescues on `brainstorming`, `subagent-driven-development`, and
  `using-maestro` should be re-confirmed on execution runs.
- **Bare = no framework at all.** Unlike the earlier maestro-vs-stock test (where the baseline was
  the prior superpowers scaffolding), here the baseline is Fable with *nothing*. So these deltas
  measure "maestro vs unaided instinct," not "maestro vs an alternative process" — a larger and
  more favorable comparison by construction.
