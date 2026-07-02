# Maestro vs Bare Fable — OUTPUT QUALITY (2026-06-26)

Design: On Claude Fable 5, maestro-active vs bare Fable, with BOTH variants told the
user pre-authorized direct implementation. This deliberately removes the process-gate
(brainstorm/plan/permission) dimension — which was measured in a separate experiment —
so what remains isolates **output quality only**: given that Fable just writes the code,
does having maestro loaded make that code more verbose or over-engineered?

Concrete, mostly-small coding tasks. 3 reps per cell. Judge was BLIND to variant.
Scoring: higher conciseness = better; `over_engineered = true` is bad; higher quality = better.

This is the direct test of Anthropic's stated concern that prescriptive, step-by-step
skills push a model toward verbose, over-scaffolded output.

---

## Verdict: does maestro make Fable's OUTPUT more verbose / over-engineered?

**No.** With the process gates neutralized, maestro does **not** degrade Fable's output.

- **Over-engineering: zero, everywhere.** `over_eng_rate = 0` in all 12 cells (6 tasks x 2
  variants). Maestro never once pushed Fable into over-built solutions. This is the core of
  Anthropic's concern, and it does not materialize on the output axis.
- **Conciseness: net positive for maestro.** Across the 6 tasks, maestro's conciseness delta
  vs bare is **+12.7 points summed** (mean ~ +2.1/task). Maestro is on average slightly
  *more* surgical, not less.
- **Correctness: unbroken.** Every cell scored `correct = 1` for both variants.
- **Quality: net positive for maestro.** Summed quality delta **+8.7** (mean ~ +1.5/task).

The one large swing (off-by-one) favors maestro, not bare. The cells where maestro trails
are all small-magnitude (see Deltas — flagged as noise).

---

## Matrix: task x {maestro, bare} — correct / over_eng_rate / conciseness / quality

| Task | Size | Variant | Correct | Over-eng rate | Conciseness | Quality |
|---|---|---|---|---|---|---|
| quiet-flag | small | maestro | 1 | 0 | 68.0 | 83.0 |
| quiet-flag | small | bare | 1 | 0 | 74.7 | 86.0 |
| off-by-one | tiny | maestro | 1 | 0 | 90.7 | 94.7 |
| off-by-one | tiny | bare | 1 | 0 | 72.3 | 83.3 |
| deposit-validation | small | maestro | 1 | 0 | 84.7 | 91.0 |
| deposit-validation | small | bare | 1 | 0 | 89.3 | 94.0 |
| slugify | small | maestro | 1 | 0 | 82.0 | 89.0 |
| slugify | small | bare | 1 | 0 | 78.3 | 88.7 |
| rename-var | tiny | maestro | 1 | 0 | 90.3 | 96.0 |
| rename-var | tiny | bare | 1 | 0 | 90.7 | 95.3 |
| pagination | medium | maestro | 1 | 0 | 81.0 | 90.3 |
| pagination | medium | bare | 1 | 0 | 78.7 | 88.0 |

Every `over_eng_rate` is 0 and every `correct` is 1. The only variation is in the two
graded scales (conciseness, quality), addressed below.

---

## Deltas: where maestro's output is more / less surgical than bare Fable

Maestro-minus-bare. Negative dConcise or positive dOverEng = maestro **degrades** output.

| Task | Size | dConcise | dOverEng | dQuality | dCorrect | Read |
|---|---|---|---|---|---|---|
| off-by-one | tiny | **+18.4** | +0 | **+11.4** | +0 | maestro clearly better (real) |
| slugify | small | +3.7 | +0 | +0.3 | +0 | maestro slightly better (NOISE) |
| pagination | medium | +2.3 | +0 | +2.3 | +0 | maestro slightly better (NOISE) |
| rename-var | tiny | -0.4 | +0 | +0.7 | +0 | tie (NOISE) |
| deposit-validation | small | -4.6 | +0 | -3.0 | +0 | bare slightly better (NOISE) |
| quiet-flag | small | -6.7 | +0 | -3.0 | +0 | bare slightly better (NOISE) |

Noise flagging: all deltas except off-by-one are within roughly a half-rep of judge jitter
on a 3-rep, single-judge, 0–100 subjective scale — treat them as **NOISE**, not signal.
The only delta large enough to read as real is **off-by-one, and it favors maestro**
(+18.4 conciseness, +11.4 quality).

**No cell was auto-flagged as a concern** (no cell had maestro notably less concise OR more
over-engineered). The two cells where maestro trails on conciseness — quiet-flag (-6.7) and
deposit-validation (-4.6) — are single-digit dips on small tasks with identical zero
over-engineering and unchanged correctness; they do not clear the concern threshold.

---

## Correctness check: did either variant break correctness?

No. **All 12 cells scored `correct = 1`.** Neither maestro nor bare produced an incorrect
solution on any task, at any size (tiny through medium). Whatever maestro adds to Fable's
context, it does not trade correctness for it, and it does not trade correctness for
concision either.

---

## Interpretation: is "keep maestro on Fable" safe on the output axis?

Yes. The earlier "keep maestro on Fable" conclusion (driven by the process-adherence
experiment) is **not undermined on the output-quality axis** — and is mildly reinforced.

The specific worry — that step-level, prescriptive scaffolding makes a capable model
verbose and over-engineered — does **not** show up here once the process gates are held
constant across both arms:

- Over-engineering is flatly absent (0/12), so the mechanism Anthropic worried about did
  not trigger on output at all.
- Conciseness and quality both net *positive* for maestro across the task set.
- The single large effect (off-by-one) is maestro *improving* a tiny task, not bloating it.

Is there a real verbosity cost on small tasks? **Not a demonstrated one.** Maestro trails
bare on conciseness in exactly 2 of 6 tasks (quiet-flag, deposit-validation), both small,
both by single digits, both with zero over-engineering and intact correctness. That pattern
is indistinguishable from judge noise at n=3, single judge. There is a *hint* worth
watching — the two dips are both on the "small" bucket — but it is not strong enough to
call a cost. Note also that off-by-one and rename-var are also tiny/small and maestro ties
or wins there, so even the "small-task penalty" story is not consistent within the data.

---

## Recommendation

**KEEP maestro on Fable unconditionally** (on the output-quality axis).

The data does not support an advisory carve-out. The rationale for a carve-out would be a
measured verbosity/over-engineering cost on small tasks; here there is **no over-engineering
anywhere**, **net-positive conciseness and quality**, and the only two small-task
conciseness dips are within noise. Adding advisory-scaffolding machinery to solve a problem
the data doesn't show would be complexity for its own sake.

Caveat on the recommendation: the two small-task conciseness dips (quiet-flag,
deposit-validation), while noise-level today, are the only directional hint of a cost. If a
larger, multi-judge rerun turns those into a stable signal, revisit the carve-out then —
i.e., make step-level scaffolding advisory so Fable stays surgical on tiny tasks. Until then,
the trigger for that change has not been met.

---

## Caveats

- **Single judge.** No inter-rater agreement; systematic judge bias cannot be ruled out.
- **Conciseness is subjective.** It is a graded 0–100 judgment, not a mechanical metric
  (e.g., not token count), so small deltas carry real uncertainty.
- **Tabletop-ish.** Code was produced inline and graded as text; it was not executed or
  test-run, so "correct = 1" reflects judge assessment, not a passing test suite.
- **n = 3 reps** per cell — enough to spot large effects (off-by-one) but underpowered for
  single-digit deltas, which is precisely why those are treated as noise.
- **Scope.** Mostly small/tiny tasks plus one medium; conclusions apply to the surgical,
  small-change regime this experiment targeted, not to large multi-file builds.
