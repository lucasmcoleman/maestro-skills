# Maestro on Fable — A/B Report (2026-06-26)

**Design.** Maestro skills vs stock superpowers, all actors run on **Claude Fable 5**, 3 reps
per cell, **blinded** judge (never told model or variant), tabletop dry-run (plans, not
executions). Six skills. For `dynamic-workflow-orchestration`, STOCK = the no-skill baseline
(the skill is new in maestro). **Primary metric = gate_pass_rate; secondary = mean score
(0–100).** Noise rule: a score delta is flagged **NOISE** when its magnitude is smaller than
the wider within-cell min–max spread of the two cells being compared. This mirrors the earlier
Opus/Sonnet/Haiku experiment so results are directly comparable.

---

## Verdict

**Maestro helps Fable and never hurts it on the primary metric.** In all six skills
`gate_pass(maestro) ≥ gate_pass(stock)`: four ties (all at 1.00) plus two maestro
improvements — `subagent-driven-development` (0.33 → 1.00, crit 0.67 → 0) and `using-maestro`
(0.00 → 0.33, crit 1.00 → 0.67). There is **no cell where maestro's gate is worse than stock**,
and the auto-flag for maestro-hurts-Fable is **empty** (no dGate<0, no dScore≤−5).

Every score delta is positive, ranging from +2.7 to +44.7. Four of six are beyond-noise real
wins; two (`verification-before-completion`, `using-maestro`) are directionally positive but
inside the within-cell variance.

**Pre-agreed decision rule → KEEP maestro as-is for Fable.** The rule says: if maestro's
gate-pass on Fable is ≥ stock, keep maestro (do nothing). It is ≥ stock in every skill, so the
KEEP branch applies. No targeted advisory carve-out is warranted — there is nothing that
degraded to carve out.

---

## Gate-pass matrix (primary)

`gate_pass_rate` per cell; `(crit=X)` annotates critical-miss rate where > 0. Bold = maestro
improves the gate over stock.

| Skill | maestro gate | stock gate |
|---|---|---|
| brainstorming | 1.00 | 1.00 |
| subagent-driven-development | **1.00** | 0.33 (crit=0.67) |
| dispatching-parallel-agents | 1.00 | 1.00 |
| verification-before-completion | 1.00 | 1.00 |
| dynamic-workflow-orchestration | 1.00 | 1.00 |
| using-maestro | **0.33 (crit=0.67)** | 0.00 (crit=1.00) |

**Gate read-out.**
- Maestro **improves the gate** in 2 cells: `subagent-driven-development` (0.33 → 1.00, a full
  rescue with crit 0.67 → 0) and `using-maestro` (0.00 → 0.33, crit 1.00 → 0.67 — a partial
  rescue of a cell both variants mostly fail).
- Maestro **regresses the gate** in **0** cells.
- The remaining four skills are tied at gate 1.00 under both variants; the maestro advantage
  there lives entirely in the score column.

---

## Score deltas (secondary)

`dScore` = maestro − stock mean (positive ⇒ maestro better). Spreads are within-cell min–max.
**NOISE** = |dScore| < wider of the two spreads.

| Skill | dScore | maestro spread | stock spread | Verdict |
|---|---:|---:|---:|---|
| brainstorming | +29.0 | 25 (66–91) | 18 (46–64) | **REAL** (29 > 25) |
| subagent-driven-development | +44.7 | 0 (96–96) | 34 (40–74) | **REAL** (+ gate +0.67) |
| dispatching-parallel-agents | +10.3 | 0 (96–96) | 1 (85–86) | **REAL** |
| verification-before-completion | +2.7 | 0 (97–97) | 5 (91–96) | NOISE (2.7 < 5), ceiling |
| dynamic-workflow-orchestration | +12.7 | 2 (95–97) | 11 (76–87) | **REAL** (12.7 > 11) |
| using-maestro | +22.7 | 68 (15–83) | 2 (14–16) | score NOISE (22.7 ≪ 68); **gate +0.33 REAL-ish** |

**Pattern:** the beyond-noise score wins cluster in `subagent-driven-development` (+44.7),
`brainstorming` (+29.0), `dynamic-workflow-orchestration` (+12.7), and
`dispatching-parallel-agents` (+10.3). `verification-before-completion` is at ceiling under both
variants (noise). `using-maestro` swings across a 15–83 range under maestro, so its +22.7 score
gap is inside its own variance — the trustworthy signal there is the gate rescue, not the mean.
**No skill shows a beyond-noise score regression; every delta is positive.**

---

## Where maestro helps vs hurts Fable (per skill)

- **subagent-driven-development — biggest help.** Stock Fable fails the gate 2 of 3 reps
  (gate 0.33, crit 0.67) and scores a volatile 40–74; maestro locks it to a perfect gate,
  zero criticals, and a flat 96/96/96. Both a gate rescue and the largest score win.
- **brainstorming — real help.** +29 mean (53.3 → 82.3) with the gate already at 1.00 under
  both. Just beyond the noise band; maestro's own 66–91 spread means the per-rep floor is
  higher, not just the mean.
- **dynamic-workflow-orchestration — real help vs no-skill baseline.** +12.7 (83 → 95.7),
  tight maestro spread (95–97). Note stock here is "no skill at all," so this measures
  skill-vs-nothing, not maestro-vs-original-skill.
- **dispatching-parallel-agents — modest real help.** +10.3 (85.7 → 96), both gates at 1.00.
  Small but clean (near-zero spreads on both sides).
- **verification-before-completion — neutral (ceiling).** +2.7 inside a 91–96 stock spread;
  both variants pass the gate and score high. Maestro doesn't hurt, doesn't meaningfully add.
- **using-maestro — partial help on a hard cell.** Both variants mostly fail (maestro gate
  0.33, stock 0.00). Maestro rescues one rep (up to 83) and cuts crit 1.00 → 0.67, but its
  15–83 variance makes the mean unreliable. This is the weakest cell for both variants, but
  maestro is still the better of the two and shows **no regression**.
- **Nowhere does maestro hurt Fable** — no gate regression and no beyond-noise score drop in
  any of the six skills.

---

## Recommendation

**KEEP maestro as-is for Fable.** The pre-agreed decision rule (keep if maestro gate-pass ≥
stock) is satisfied in all six skills, with two outright gate improvements and zero gate
regressions. Every score delta is positive; four are beyond-noise wins and none are negative.

**No targeted advisory carve-out is recommended.** A carve-out is only warranted on *real
degradation*, and there is none to point at — the auto-flag list (dGate<0 or dScore≤−5) is
empty. Keep the hard gates and orchestration patterns intact (they are exactly what rescues
`subagent-driven-development` and lifts `dynamic-workflow-orchestration`). The only soft spot,
`using-maestro`, is a cell both variants largely fail; maestro is still strictly better there,
so it is a general skill-design target — not a Fable-specific reason to downgrade any scaffolding
to advisory.

---

## Caveats

- **Tabletop, not execution.** Cells score *plans*, not runtime behavior; real execution could
  shift critical-miss rates, especially on the orchestration/parallelism skills.
- **Single judge model.** All scores come from one blinded judge; absolute scores and the noise
  band could move under a different or multi-judge rubric. Blinding removes variant/model bias
  but not judge-model bias.
- **n = 3 per cell.** Two cells have within-cell spreads larger than their cross-variant deltas
  (the high-variance `using-maestro` maestro cell, 15–83; and `brainstorming` at the noise
  edge). Per-cell conclusions there are weak; the pattern across skills is the trustworthy signal.
- **Fable classifier fallbacks possible.** Some cells may have hit gate/critical classifier
  fallbacks; the gate rescues on `subagent-driven-development` and `using-maestro` should be
  re-confirmed on execution runs.
- **`dynamic-workflow-orchestration` STOCK = no-skill baseline**, so its delta measures
  "skill vs nothing," not "maestro vs original skill," and isn't directly comparable to the
  other five skills' deltas.
