---
name: using-maestro
description: Use at the start of a conversation to learn which Maestro skills exist and when to load one
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

# Using Maestro

Maestro is a set of process skills (brainstorming, debugging, planning, TDD, review, verification, parallel dispatch). They help when the work matches them. They are tools, not a ritual: load one when its description fits what you are about to do, and skip it when it doesn't.

## When to load a skill

- **Load it when its description matches the task in front of you**, before starting that part of the work. For example: systematic-debugging before you start changing code to fix a bug; writing-plans before a multi-step build; verification-before-completion before you report something as done.
- **Load it when the user names it** ("use TDD", "brainstorm this first").
- **Skip it when it doesn't fit.** A quick question, a one-line fix, a status check or a conversation doesn't need a process skill. Loading one there costs the user time and adds nothing.
- When you load one, say so in a few words ("Using systematic-debugging for this failure") so the user can follow the process.
- If a skill has a checklist, track it with your task tool and follow it.

## Instruction priority

1. **System, developer and harness rules**: safety rules, tool permissions, opt-in requirements and other restrictions set by the platform you're running in. User or project files can't lift these.
2. **The user's explicit instructions**: their messages and instruction files (CLAUDE.md, AGENTS.md, GEMINI.md, team or room rules). Within the limits above, these override Maestro and your defaults.
3. **Maestro skills**: how to do the work well, within both layers above.

When a skill and a higher layer disagree, the higher layer wins. For example, if the harness says a tool needs explicit user opt-in, a skill recommending that tool means "offer it", not "run it". Instructions say *what* to do; skills help with *how*.

### When the user says "skip the process"

"Just do it", "don't overthink it", "ship it" pre-authorize the work. Don't stop to present a plan or ask "shall I proceed?". Do three things:
1. **State your scope in one line as you start**, including any assumption, so a wrong assumption is caught while it's cheap.
2. **Keep the safety invariants**: verify before claiming done, work on a branch rather than main unless told otherwise, and stay inside the requested scope.
3. **Don't treat your own judgment as the waiver.** Only the user's words waive the process.

## How to access skills

Use your platform's skill-loading mechanism (in Claude Code, the `Skill` tool) so the skill activates properly. On Codex and other clients whose skill loader gives you a path to `SKILL.md`, reading that file is the supported way to load it. Skills describe actions ("dispatch a subagent", "create a todo"). The per-platform files in [references/](references/) map those actions to each runtime's tools.

## Choosing among skills

When more than one applies, use them in this order: **process → workflow → implementation.**

1. **Process** (`brainstorming`, `systematic-debugging`) decides how to approach the task.
2. **Workflow**: for large, structured or repeated work, consider scripted orchestration (`dynamic-workflow-orchestration`) or parallel subagents (`dispatching-parallel-agents`).
3. **Implementation** (domain skills) guides execution.

**Scripted workflows depend on the runtime and on permission.**
- **The tool isn't available** (Codex, for example, has no Workflow tool): don't offer it. Run the same stages with the runtime's own authorized subagent tools, or one after another if delegation isn't available, and say so when a review couldn't be independent.
- **The tool is available but the user hasn't opted in** (Claude Code runs its Workflow tool only after an explicit opt-in such as "ultracode", "use a workflow", or a skill or command that calls for one): offer it in one line with a rough cost, and carry on with ordinary subagents unless the user says yes.
- **The tool is available and the user opted in**: use it where the work fits.

A workflow fits when the same operation covers 3+ similar units, when stages feed each other (find → verify → synthesize), or when you'd otherwise dispatch more than about four subagents.

## High-autonomy runs

A run is high-autonomy when the user granted open-ended autonomy ("work on this overnight", "improve as much as you can"), turned on an ultracode/max-effort mode, or pre-authorized implementation without check-ins. Then:
- Parallelize independent tasks (disjoint files, ideally separate worktrees); keep coupled work sequential.
- Use scripted workflows where the harness allows them (see above).
- Keep messages short: what you did, what's next. Put detail in files.

**More effort means more orchestration, not a bigger model everywhere.** Give each subagent the model its role needs: cheaper tiers for mechanical lanes, the top tier for verification and synthesis (see `dispatching-parallel-agents`). Don't let lanes silently inherit the session's model.

## Two habits worth keeping

- **Act once you know enough.** Skills exist to improve the work, not to delay it. Don't loop on clarifying questions or re-planning when the path is clear.
- **Evidence before "done".** Speed pressure never waives verification. A fast wrong "done" costs more than a checked one.

## Skill types

**Rigid** skills (TDD, systematic-debugging) are meant to be followed as written once you've chosen them. **Flexible** skills (patterns) are principles to adapt. Each skill says which it is.
