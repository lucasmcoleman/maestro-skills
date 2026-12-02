---
name: dynamic-workflow-orchestration
description: Use when an analyze/build/improve task needs many coordinated subagents — large or multi-target audits, codebase/framework migrations, parallel fan-out over a batch of files/repos/endpoints, or cross-cutting reviews
---

# Dynamic Workflow Orchestration

## Overview

The **Workflow tool** runs a small JavaScript script that fans work out to many
subagents — in parallel and in stages — and returns one structured result. You
write the script; the orchestrator stays lean while the heavy reading happens in
disposable subagent contexts. The runtime auto-saves the script and result to
disk, so a workflow is also a re-runnable, chainable tool.

**Core principle:** when the work is large, structured, or repeated, *author a
workflow* — don't hand-sequence subagents in chat. A workflow is code: it
parallelizes, enforces output schemas, refute-verifies findings, and re-runs
over a new batch by changing one argument.

The native Workflow tool's own documentation covers the mechanics — primitives
(`agent`/`parallel`/`pipeline`/`phase`/`log`), invocation (`script`/`scriptPath`/
`args`), resume, and concurrency caps. Read it; this skill does not restate it.
This skill adds what the tool docs don't enforce: **lane tiering, the verify
gates, the canonical shape, and the judgment calls** that make a workflow
trustworthy. In an ultracode/max-effort session, workflow-by-default is the
standing mode — but ultracode scales *orchestration*, never lane tier (below).

## Before you start: is a workflow available and allowed?

Check two things before authoring a script:
1. **The tool exists in this runtime.** The Workflow tool and its
   `agent()`/`parallel()`/`pipeline()` API are Claude Code features. Codex and
   other clients don't expose them. There, use the runtime's own subagent tools
   if it has them (see your platform file in `using-maestro/references/`), or
   run the stages one after another.
2. **The user has opted in.** Claude Code runs the Workflow tool only on
   explicit opt-in: "ultracode", "use a workflow", "fan out agents", or a skill
   or command that calls for one. Without it, offer the workflow in one line
   with a rough cost (lanes × model tier) and continue with ordinary subagents
   unless the user says yes.

The shape below (tiered lanes, verify gates, schemas) is still the right shape
for hand-dispatched subagents when a workflow isn't available.

## When NOT to author a workflow (graceful degradation)

**Read this BEFORE you write a single line of script.** Authoring a CORRECT
dynamic-workflow script is demanding. Choose the fallback when ANY of these
observable conditions holds:
- The task fits in **2–4 subagent dispatches** you can list right now — use
  **maestro:dispatching-parallel-agents**.
- Tasks **share state or edit the same files** and must run in order with
  per-task review — use **maestro:subagent-driven-development**.
- You cannot state, in one sentence each, the **termination condition** of every
  loop your script would contain — if you can't state it, the script will hang
  or silently cap; degrade to hand-sequenced dispatches.

A correct sequential approach beats a broken workflow every time. Coupled /
shared-state work stays sequential **inside** a workflow too — parallelize only
disjoint units.

## Tier every lane explicitly (never inherit in fan-outs)

Set `model:` on **every** `agent()` call, tiered to the lane's role. This is a
hard rule, and the skeleton below complies with it — so will any script you
derive from it.

| Lane role | Tier | Concretely (Claude harness) |
|---|---|---|
| Recon, sweeps, file location, mechanical transforms | cheap/fast | `Explore` agent type or `model:'haiku'` — NEVER for gating/verdict work |
| Well-specified work lanes: implementation, per-dimension audit, extraction | workhorse | `model:'sonnet'` — tiering down is deliberate, not a compromise |
| Every verify / judge / synthesis / adjudication lane | top tier, explicit | `model:'opus'` — verdict-authority is never left to inherit |

**Why explicit beats inherit:** when the session runs on a premium model, an
unset `model` silently upgrades that whole lane to the session's tier — a full
fan-out can ride onto the most expensive (or most rate-limited) pool by
accident. Some premium tiers draw from a **separate, scarcer quota** than
ordinary token spend; "token cost is not a constraint" says nothing about that
pool. A subagent lane gets the session's coordinator tier only with a stated
justification — never by omission.

**Agent-type trap:** search-tuned agent types (e.g. `Explore`) default to a
cheap/fast model of their own. Fine for locating files; wrong for verdicts. If a
verify/judge lane rides on such a type, override its model — verdict-authority
follows the *role*, not the agent type carrying it.

## The canonical shape

Every non-trivial audit/build/migrate workflow follows this arc — the skeleton
below implements each stage, with the *when/how/done* carried in its comments:

1. **Recon** — read-only `Explore` agents map each unit before heavy work.
2. **Fan out** — parallel domain-saturated work lanes per (unit × dimension);
   unknown-count discovery wraps in **loop-until-dry**.
3. **Adversarially verify** — fresh refute-by-default verifiers per serious
   finding, perspective-diverse, with an explicit reconciliation policy.
4. **Two-tier synthesis** — graded per-unit report, then one cross-unit roadmap.
5. **Capability pass** — when the goal is "make this better," not just "find
   defects": feasibility-checked improvements, not just a bug list.

## The skeleton (copy, then edit the tables and prompts)

```js
export const meta = {
  name: 'unit-audit',
  description: 'Recon -> loop-until-dry audit -> refute-gate -> completeness critic -> graded report -> roadmap, per unit',
  phases: [
    { title: 'Recon' }, { title: 'Audit' }, { title: 'Verify' },
    { title: 'Synthesize' }, { title: 'Roadmap' },
  ],
}

// ── Lane tiers: EVERY agent() call below carries an explicit tier choice —
// a model: pin, or agentType:'Explore' whose cheap default is the DELIBERATE
// choice for read-only recon (never for verdicts). Roles, not preferences:
// recon=Explore/cheap, work lanes=WORKHORSE, verify/judge/synth=TOP.
// Never delete a pin when adapting this.
const WORKHORSE = 'sonnet'   // well-specced work lanes
const TOP       = 'opus'     // every verdict/synthesis lane

// IGNORE blocklist — paste into every prompt so subagents stay cheap + on-target.
const IGNORE = `IGNORE entirely (do not read — bulk data/deps/caches): venv/ .venv/
node_modules/ __pycache__/ *.egg-info/ .git/ build/ dist/ data/ logs/ and binary
blobs (*.gguf *.safetensors *.bin *.pt *.onnx *.img *.zip). Read source, configs,
scripts, tests, docs only.`

// ── Loop-until-dry termination + no-silent-caps ceilings ──
// Real termination = K_EMPTY consecutive rounds with nothing new; MAX_ROUNDS is
// only a safety ceiling and hitting it is LOGGED, never silent.
const K_EMPTY    = 2
const MAX_ROUNDS = 6
const UNIT_CAP   = Infinity  // set a number to cap units/run; capWithLog records drops
const DIM_CAP    = Infinity

// No silent caps: trim to `max`, but log() EXACTLY what was dropped.
function capWithLog(items, max, label, nameOf = x => (x && x.name) || String(x)) {
  if (!max || items.length <= max) return items
  log(`CAP: ${label} limited to ${max}/${items.length}; SKIPPED (NOT processed): ${items.slice(max).map(nameOf).join(', ')}`)
  return items.slice(0, max)
}

// Cross-round identity of a finding — drives the seen-set diff in loop-until-dry.
const fingerprint = f => `${f.dimension}|${(f.location || '').toLowerCase()}|${(f.title || '').toLowerCase()}`

// Data-driven batch — ROOT and UNITS come from args, not hardcoding.
// Convention: optional leading { root: '/repo' } entry sets ROOT; other entries are units.
const ROOT = (args && args[0] && args[0].root) || '/path/to/target'
const DEFAULT_UNITS = [
  { name: 'svc-a', path: `${ROOT}/svc-a`, hint: 'known gotcha: X is intentional, do not report it' },
]
const unitArgs = (args || []).filter(a => !(a && a.root))
const rawUnits = unitArgs.length ? unitArgs.map(a => (typeof a === 'string' ? { name: a, path: a } : a)) : DEFAULT_UNITS
const UNITS = capWithLog(rawUnits, UNIT_CAP, 'units')

const DIMENSIONS = [
  { key: 'correctness', brief: 'Real bugs: broken invariants, races, edge cases, silently-ignored args. file:line evidence + concrete failure scenario.' },
  { key: 'security',    brief: 'Secrets on disk, injection, path traversal, missing authn, network exposure. Calibrate severity to the real threat model.' },
  // ...add architecture / quality-ops / etc.
]

const RECON_SCHEMA = { type:'object', additionalProperties:false,
  properties: { purpose:{type:'string'}, key_source_files:{type:'array',items:{type:'string'}},
    test_command:{type:'string'}, notes_for_auditors:{type:'string'} },
  required: ['purpose','key_source_files','notes_for_auditors'] }
const FINDINGS_SCHEMA = { type:'object', additionalProperties:false,
  properties: { strengths:{type:'array',items:{type:'string'}},
    findings:{type:'array',items:{type:'object',additionalProperties:false,
      properties:{ severity:{type:'string',enum:['critical','high','medium','low']},
        title:{type:'string'}, location:{type:'string'}, evidence:{type:'string'},
        impact:{type:'string'}, recommendation:{type:'string'} },
      required:['severity','title','recommendation'] }},
    summary:{type:'string'} },
  required:['findings','summary'] }
// VERDICT_SCHEMA judges a CLAIM (a finding) — single isReal is correct here.
// Reviewing implementation WORK uses the dual-verdict REVIEW_SCHEMA (Hard gates).
const VERDICT_SCHEMA = { type:'object', additionalProperties:false,
  properties:{ isReal:{type:'boolean'}, reasoning:{type:'string'},
    adjustedSeverity:{type:'string',enum:['critical','high','medium','low','not-a-bug']} },
  required:['isReal','reasoning','adjustedSeverity'] }
const COMPLETENESS_SCHEMA = { type:'object', additionalProperties:false,
  properties:{ missed:{type:'array',items:{type:'string'}}, contradictions:{type:'array',items:{type:'string'}} },
  required:['missed','contradictions'] }
const CAPABILITY_SCHEMA = { type:'object', additionalProperties:false,
  properties:{ gaps:{type:'array',items:{type:'object',additionalProperties:false,
    properties:{ capability:{type:'string'}, value:{type:'string',enum:['transformative','high','medium','low']},
      feasibility:{type:'string',enum:['easy','moderate','hard','blocked']}, approach:{type:'string'} },
    required:['capability','value','feasibility','approach'] }} },
  required:['gaps'] }
const REPORT_SCHEMA = { type:'object', additionalProperties:false,
  properties:{ health_grade:{type:'string'}, exec_summary:{type:'string'},
    top_priorities:{type:'array',items:{type:'string'}}, report_markdown:{type:'string'} },
  required:['exec_summary','top_priorities','report_markdown'] }

// Perspective-diverse verification: MULTIPLE verifiers on the SAME finding, each
// with a DISTINCT angle, in parallel; reconcile votes (majority OR any-flag).
const VERIFY_ANGLES = [
  { key:'reachability', ask:'Is the bad path actually REACHABLE from a real entry point? Trace the call chain. If you cannot reach it, isReal=false.' },
  { key:'guard',        ask:'Is it ALREADY GUARDED (validation, try/catch, an upstream check, a documented invariant) or intentional per CLAUDE.md? If so, isReal=false.' },
  { key:'correctness',  ask:'Does the logic chain REPRODUCE the claimed failure step-by-step against the real code? If it does not reproduce, isReal=false.' },
]
async function verifyFinding(u, f) {
  // Angles are independent -> parallel. Verifiers are VERDICT lanes -> TOP tier, pinned.
  const verdicts = (await parallel(VERIFY_ANGLES.map(an => () => agent(
    `Skeptical ${an.key} verifier. A reviewer claims this ${f.severity} issue in ${u.name} at ${f.location || '?'}:\n` +
    `TITLE: ${f.title}\nCLAIM: ${f.evidence || f.title}\n${IGNORE}\n` +
    `YOUR ANGLE: ${an.ask}\nRead the ACTUAL code. Default isReal=false unless YOUR angle confirms it. Return the structured object.`,
    { phase:'Verify', label:`verify:${u.name}:${an.key}:${(f.title || '').slice(0,30)}`, schema:VERDICT_SCHEMA, model:TOP })
  ))).filter(Boolean)
  const realVotes = verdicts.filter(v => v.isReal).length
  // Reconciliation — pick ONE policy per workflow:
  //   MAJORITY (below): real only if > half agree -> fewer false positives.
  //   ANY-FLAG: swap in `realVotes >= 1` — REQUIRED for safety/security-critical
  //   claims; when unsure which applies, default to ANY-FLAG.
  const isReal = realVotes >= Math.ceil(verdicts.length / 2)
  return { ...f, isReal, verifierVotes: `${realVotes}/${verdicts.length} angles`, verdicts }
}

// Pipeline: each unit flows recon -> loop-until-dry(audit+verify) -> completeness -> synth.
const reports = await pipeline(UNITS,

  // ── STAGE 1 · RECON ── independent across units; Explore = cheap tier BY TYPE,
  // which is correct for a read-only mapping lane (never for a verdict lane).
  (u) => agent(
    `RECON for an audit. Unit: ${u.name} at ${u.path}. ${u.hint || ''}\n${IGNORE}\n` +
    `Map purpose, the most-important source files an auditor should read, how to run tests, ` +
    `and notes_for_auditors (gotchas, what's intentional). Return the structured object.`,
    { phase:'Recon', label:`recon:${u.name}`, schema:RECON_SCHEMA, agentType:'Explore' }),

  // ── STAGES 2-5 per unit ── depends on THIS unit's recon only; units run concurrently.
  async (recon, u) => {
    // Capability pass is independent of the audit loop -> start now, await at synth.
    // Generation lane (feasibility gets verified downstream) -> WORKHORSE.
    const capabilityPromise = agent(
      `Capability strategist for ${u.name} at ${u.path}.\n${IGNORE}\n` +
      `What would make this dramatically better? Concrete approaches with honest ` +
      `easy/moderate/hard/blocked feasibility; verify API claims via docs, don't assume. Return the structured object.`,
      { phase:'Audit', label:`capability:${u.name}`, schema:CAPABILITY_SCHEMA, model:WORKHORSE })

    const DIMS = capWithLog(DIMENSIONS, DIM_CAP, `dimensions for ${u.name}`, d => d.key)

    // ---- LOOP UNTIL DRY ----
    // `seen` carries finding fingerprints ACROSS rounds; a round's `fresh` diff of
    // nothing new increments emptyRounds; K_EMPTY consecutive empties terminates.
    const seen = new Set()
    const confirmed = [], refuted = [], minor = []
    let emptyRounds = 0, round = 0
    while (emptyRounds < K_EMPTY && round < MAX_ROUNDS) {
      round++
      // AUDIT round — dimensions are independent -> parallel. Specced audit lanes -> WORKHORSE.
      const audits = await parallel(DIMS.map(d => () => agent(
        `Senior ${d.key} auditor for ${u.name} at ${u.path} (audit round ${round}).\n` +
        `Recon notes: ${recon?.notes_for_auditors || 'none'}\n` +
        `Start with: ${(recon?.key_source_files || []).join(', ') || 'discover them'}\n${IGNORE}\n` +
        `YOUR DIMENSION: ${d.brief}\n` +
        (round > 1 ? `Earlier rounds already logged some findings — hunt for DIFFERENT, deeper ones; don't repeat.\n` : '') +
        `Read the actual code; ground every finding in file:line evidence. ` +
        `Severity: critical=data loss/crash in normal use; high=wrong results in realistic use; ` +
        `medium=edge case; low=polish. Note real strengths too. Return the structured object.`,
        { phase:'Audit', label:`${u.name}:${d.key}:r${round}`, schema:FINDINGS_SCHEMA, model:WORKHORSE })
      ))
      const roundFindings = audits.filter(Boolean)
        .flatMap((a, i) => (a.findings || []).map(f => ({ ...f, dimension: DIMS[i].key })))
      const fresh = roundFindings.filter(f => !seen.has(fingerprint(f)))
      fresh.forEach(f => seen.add(fingerprint(f)))
      if (fresh.length === 0) {
        emptyRounds++
        log(`${u.name} round ${round}: 0 new findings (empty round ${emptyRounds}/${K_EMPTY})`)
        continue
      }
      emptyRounds = 0
      log(`${u.name} round ${round}: ${fresh.length} new findings`)
      // VERIFY — refute-gate the fresh SERIOUS findings; findings independent -> parallel.
      const serious = fresh.filter(f => f.severity === 'critical' || f.severity === 'high')
      const verdicts = (await parallel(serious.map(f => () => verifyFinding(u, f)))).filter(Boolean)
      for (const r of verdicts) (r.isReal ? confirmed : refuted).push(r)
      fresh.filter(f => f.severity !== 'critical' && f.severity !== 'high').forEach(f => minor.push(f))
    }
    if (round >= MAX_ROUNDS && emptyRounds < K_EMPTY)
      log(`CAP: ${u.name} hit MAX_ROUNDS=${MAX_ROUNDS} before going dry (last round STILL surfaced ` +
          `new findings); audit may be INCOMPLETE — raise MAX_ROUNDS or accept the gap. ` +
          `Real termination is ${K_EMPTY} consecutive empty rounds, not this ceiling.`)

    // COMPLETENESS CRITIC — its only job is what the sweep MISSED. Judge lane -> TOP, pinned.
    const completeness = await agent(
      `Completeness critic for the audit of ${u.name} at ${u.path}.\n${IGNORE}\n` +
      `Dimensions we ran: ${DIMS.map(d => d.key).join(', ')} over ${round} round(s).\n` +
      `Confirmed findings: ${JSON.stringify(confirmed.map(f => ({ title:f.title, location:f.location, dimension:f.dimension })))}\n` +
      `Your ONLY job is to catch what we missed. Answer: (1) Did we run all dimensions this unit needs? ` +
      `(2) Find contradictions between findings. (3) What did we miss — whole files/areas/entry points never audited? ` +
      `Return {missed:[...], contradictions:[...]}.`,
      { phase:'Verify', label:`completeness:${u.name}`, schema:COMPLETENESS_SCHEMA, model:TOP }) || { missed:[], contradictions:[] }
    if (completeness.missed.length || completeness.contradictions.length)
      log(`${u.name}: completeness critic flagged ${completeness.missed.length} gap(s), ${completeness.contradictions.length} contradiction(s)`)

    // SYNTHESIS — graded per-unit report. Synthesis lane -> TOP, pinned.
    const capability = await capabilityPromise
    const report = await agent(
      `Lead author: synthesize a graded audit report for ${u.name} (${round} audit round(s)).\n` +
      `Confirmed serious: ${JSON.stringify(confirmed)}\nMinor: ${JSON.stringify(minor)}\n` +
      `Capability gaps: ${JSON.stringify(capability?.gaps || [])}\n` +
      `Completeness — gaps the critic flagged: ${JSON.stringify(completeness.missed)}; ` +
      `contradictions to resolve: ${JSON.stringify(completeness.contradictions)}\n` +
      `Produce report_markdown (identity + grade; exec summary; what's right; findings by severity with file:line; ` +
      `a "Coverage gaps & open questions" section from the completeness critic; ` +
      `capability roadmap by value-to-effort; ordered next steps). Don't invent findings. Return the structured object.`,
      { phase:'Synthesize', label:`report:${u.name}`, schema:REPORT_SCHEMA, model:TOP })
    log(`${u.name}: ${confirmed.length} confirmed / ${refuted.length} refuted across ${round} round(s)`)
    return { name: u.name, confirmed, refuted, minor, capability, completeness,
      ...(report || { exec_summary:'synth failed', top_priorities:[], report_markdown:'' }) }
  })

const ok = reports.filter(Boolean)

// ── ROADMAP ── the ONE stage needing ALL units' reports (a justified barrier).
// Cross-unit adjudication -> TOP, pinned.
phase('Roadmap')
const roadmap = await agent(
  `Principal engineer. Below are per-unit audit summaries. Write a cross-unit prioritized roadmap (markdown): ` +
  `at-a-glance table (unit | grade | crit/high count | one-line verdict), cross-cutting themes, a single ranked ` +
  `list of highest-leverage work tagged by unit + effort S/M/L (security/data-loss at top), quick wins, ` +
  `and a "Coverage gaps" note aggregating each unit's completeness critic.\n` +
  ok.map(r => `\n## ${r.name} — ${r.health_grade || 'n/a'}\n${r.exec_summary}\nTop: ${JSON.stringify(r.top_priorities)}` +
    `\nCoverage gaps: ${JSON.stringify(r.completeness?.missed || [])}`).join(''),
  { phase:'Roadmap', label:'roadmap', model:TOP, schema:{ type:'object', additionalProperties:false,
    properties:{ roadmap_markdown:{type:'string'} }, required:['roadmap_markdown'] } })

return { reports: ok, roadmap_markdown: roadmap?.roadmap_markdown || '(roadmap synthesis failed)' }
```

Handling `agent()` failures when adapting: `agent()` returns `null` on failure —
use `.filter(Boolean)` when iterating a collection of results (drop failures,
keep going); use `|| { ...fallback }` when a later stage needs a defined shape
from a single result. Always pass a `schema` so the next stage can consume the
result programmatically.

## Context hygiene (the part that keeps it cheap)

- **IGNORE blocklist in every subagent prompt** (the `IGNORE` constant above).
- **Explore recon first** so later agents get a curated `key_source_files` list
  instead of re-globbing the world.
- **File handoffs, never bulk paste.** Hand a path; let the subagent read it.
  The exception is small structured handoffs *between stages* (a finding's
  claim/location passed to its verifier) — cheap and necessary.
- **Inject domain expertise** into each prompt: known gotchas, "don't report
  what CLAUDE.md documents as intentional," severity calibration. Lean on
  schemas for *shape*, saturate the prose for *judgment* — a workhorse-tier
  subagent needs the judgment spelled out, not implied.

## Reusability — a workflow is a tool, not a one-off

- **Write the script to a stable project path** (e.g. `.claude/workflows/audit.js`)
  and invoke via `scriptPath` — decoupled from any single run.
- **Re-invoke `scriptPath` + `args` over a new batch.** Parameterize
  `UNITS`/`ROOT` from `args` (the skeleton's `args && args.length` guard), not
  hardcoding. One script, many runs.
- **Chain into campaigns.** Feed one workflow's structured result (e.g.
  confirmed findings) as the `args` of the next (a verify-then-fix workflow).
  Audit → fix-plan → implement-and-verify is three chained workflows.
- **Resume** long runs from the on-disk run JSON rather than re-running the sweep.

## Hard gates (never trimmed)

- **Refute-by-default verify gate** is mandatory wherever quality matters: a
  finding is not "real" until a fresh verifier reproduces its logic chain in the
  actual code.
- **No completion claims without fresh evidence.** The workflow's own summary must
  be grounded in this run's tool results / structured outputs — audit each claim
  against an actual stage result, never fabricate status
  (**maestro:verification-before-completion**).
- **Never start implementation on main/master without explicit consent.** If a
  workflow *writes* code (migration/fix campaigns), it works on a branch/worktree
  per **maestro:using-git-worktrees**; design-changing work clears
  **maestro:brainstorming**'s approval gate first.
- **Per-task review loop = TWO verdicts (spec compliance + code quality).** When a
  workflow *reviews implementation work* (any stage that wrote code — a fix,
  migration, or build task), the reviewer subagent must return SEPARATE verdicts:
  one for **spec compliance** (does it meet every stated requirement?) and one for
  **code quality** (is it correct, clear, safe?). Never collapse them into a single
  pass/fail. A finding-*refute* gate may stay single-`isReal` (it judges a claim,
  not a deliverable); a review-*of-work* must be dual-verdict, and the task is NOT
  done until BOTH pass — re-dispatch fix→re-review up to 3 rounds; if still
  failing after 3, the task is NOT done — `log()` it as unresolved and surface it
  in the final result for the human, never silently mark it complete:

  ```js
  const REVIEW_SCHEMA = { type:'object', additionalProperties:false, properties:{
    spec:    { type:'object', additionalProperties:false,
      properties:{ pass:{type:'boolean'}, violations:{type:'array',items:{type:'string'}} }, required:['pass','violations'] },
    quality: { type:'object', additionalProperties:false,
      properties:{ pass:{type:'boolean'}, issues:{type:'array',items:{type:'string'}} }, required:['pass','issues'] },
  }, required:['spec','quality'] }

  // EXPLICIT, NAMED cap so the loop ALWAYS terminates — hitting it is LOGGED, never silent.
  // This ceiling is NOT the success condition: the REAL termination is bothPass (spec && quality).
  const MAX_REVIEW_ATTEMPTS = 3

  const completed = [], unresolved = []
  let attempt = 0, review = null, bothPass = false
  while (true) {
    attempt++
    // Reviewer = verdict lane -> TOP tier, pinned. Never inherit, never workhorse.
    review = await agent(
      `Fresh-context reviewer for task "${task.name}". The implementer changed: ${task.changedFiles.join(', ')}.\n${IGNORE}\n` +
      `SPEC the work had to meet:\n${task.spec}\n` +
      `Return TWO independent verdicts: (1) spec — does it meet EVERY requirement (list violations); ` +
      `(2) quality — is the code correct/clear/safe (list issues). Read the ACTUAL diff. Return the structured object.`,
      { phase:'Review', label:`review:${task.name}:try${attempt}`, schema:REVIEW_SCHEMA, model:'opus' })
    if (!review) { log(`${task.name}: reviewer agent FAILED on try ${attempt} — cannot confirm done, treat as NOT done`); break }
    bothPass = review.spec.pass && review.quality.pass
    if (bothPass) { log(`${task.name}: review PASSED (spec+quality) on try ${attempt}`); break }
    if (attempt >= MAX_REVIEW_ATTEMPTS) {
      log(`CAP: ${task.name} hit MAX_REVIEW_ATTEMPTS=${MAX_REVIEW_ATTEMPTS} with verdicts STILL FAILING ` +
          `(spec ${review.spec.pass?'PASS':'FAIL'} / quality ${review.quality.pass?'PASS':'FAIL'}); task is NOT done. ` +
          `Remaining spec violations ${JSON.stringify(review.spec.violations)}; ` +
          `quality issues ${JSON.stringify(review.quality.issues)}. Recording as UNRESOLVED — do NOT claim completion.`)
      break
    }
    log(`${task.name} review try ${attempt}: spec ${review.spec.pass?'PASS':'FAIL'} / quality ${review.quality.pass?'PASS':'FAIL'} — back to fix`)
    // Fix lane = well-specced work -> workhorse, pinned.
    await agent(
      `Fix these review findings for "${task.name}": spec violations ${JSON.stringify(review.spec.violations)}; ` +
      `quality issues ${JSON.stringify(review.quality.issues)}. Apply the fixes. Return the structured object.`,
      { phase:'Fix', label:`fix:${task.name}:try${attempt}`, model:'sonnet', schema:{ type:'object', additionalProperties:false,
        properties:{ done:{type:'boolean'} }, required:['done'] } })
  }
  // bothPass is the gate result the caller MUST honor: complete ONLY when true.
  if (bothPass) completed.push(task.name)
  else unresolved.push({ task: task.name, attempts: attempt,
    specViolations: review?.spec?.violations || ['reviewer failed'],
    qualityIssues:  review?.quality?.issues  || [] })
  // ...and the workflow's return MUST carry it to the human, never fold it into done:
  //   return { completed, unresolved, ... }
  ```

## Quality knobs (the rationale behind the skeleton's structure)

- **Loop until dry** — unknown-count discovery iterates until a pass yields
  nothing new; a fixed round count misses the tail.
- **No silent caps** — every cap `log()`s exactly what was dropped so it lands
  in the run JSON; an unaudited unit must be visible.
- **Perspective-diverse verify** — fresh-context verifiers with distinct angles
  beat both self-critique and N identical refuters.
- **Completeness critic** — one agent whose only job is what the sweep missed.
- **Grade, don't just list** — per-unit health grade + severity counts make the
  cross-unit roadmap rankable.
- **Seek capability, not just defects** — half an audit's value is "what should
  this become," feasibility-checked.
