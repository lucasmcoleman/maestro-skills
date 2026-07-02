---
name: using-maestro
description: Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions
---

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. This is not optional. You cannot rationalize your way out of this.
</EXTREMELY-IMPORTANT>

## The Rule

**Invoke relevant or requested skills BEFORE any response or action** — before clarifying questions, before exploring the codebase, before "just checking" git or files. A 1% chance a skill applies means invoke it to check; if it turns out wrong for the situation, drop it.

```dot
digraph skill_flow {
    "User message received" [shape=doublecircle];
    "About to enter plan mode?" [shape=doublecircle];
    "Already brainstormed?" [shape=diamond];
    "Invoke brainstorming skill" [shape=box];
    "Might any skill apply?" [shape=diamond];
    "Invoke the skill" [shape=box];
    "Announce: 'Using [skill] to [purpose]'" [shape=box];
    "Has checklist?" [shape=diamond];
    "Create a todo per item" [shape=box];
    "Follow skill exactly" [shape=box];
    "Respond (including clarifications)" [shape=doublecircle];

    "About to enter plan mode?" -> "Already brainstormed?";
    "Already brainstormed?" -> "Invoke brainstorming skill" [label="no"];
    "Already brainstormed?" -> "Might any skill apply?" [label="yes"];
    "Invoke brainstorming skill" -> "Might any skill apply?";

    "User message received" -> "Might any skill apply?";
    "Might any skill apply?" -> "Invoke the skill" [label="yes, even 1%"];
    "Might any skill apply?" -> "Respond (including clarifications)" [label="definitely not"];
    "Invoke the skill" -> "Announce: 'Using [skill] to [purpose]'";
    "Announce: 'Using [skill] to [purpose]'" -> "Has checklist?";
    "Has checklist?" -> "Create a todo per item" [label="yes"];
    "Has checklist?" -> "Follow skill exactly" [label="no"];
    "Create a todo per item" -> "Follow skill exactly";
}
```

## Instruction Priority

Skills override default system-prompt behavior, but **user instructions always win**:

1. **User's explicit instructions** (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests) — highest
2. **Maestro skills** — override default behavior where they conflict
3. **Default system prompt** — lowest

If CLAUDE.md/GEMINI.md/AGENTS.md says "don't use TDD" and a skill says "always use TDD," follow the user. The user is in control. Instructions say WHAT, not HOW — "Add X" or "Fix Y" doesn't mean skip workflows.

### When the user says "skip the process"

"Just do it," "don't overthink this," "no process needed," "ship it" — this is an
**explicit pre-authorization**, and the user is entitled to give it. Do NOT fight it,
and do NOT use it as an excuse to go dark. Handle it in exactly three steps:

1. **Treat approval as granted in advance.** Do not stop to present a plan or ask
   "shall I proceed?" — that is the ceremony they just waived.
2. **State your scope in one line as you start.** Pre-authorization waives the *pause*,
   not the *visibility*. Begin your response with one sentence naming what you're about
   to build and any assumption you're making ("Adding GET /health returning 200
   `{"status":"ok"}`, no auth — building now."). This costs the user nothing and
   catches a wrong assumption while it's still free to fix.
3. **Keep the safety invariants — they are not ceremony.** A process waiver never
   waives: verification before claiming done (run the thing / run the tests),
   working on a branch rather than main (unless the user explicitly says otherwise),
   and staying inside the requested scope. These protect the *work*, not the process.

What pre-authorization is **not**: your own judgment that process is unnecessary. If
the user didn't say it, the red flags below still apply in full.

## How to Access Skills

**Never read skill files manually with file tools** — always use your platform's skill-loading mechanism so the skill is properly activated.

**In Claude Code:** Use the `Skill` tool. When you invoke a skill, its content is loaded and presented to you — follow it directly.

**In Codex:** Skills load natively. Follow the instructions presented when a skill activates.

**In Copilot CLI:** Use the `skill` tool. Skills are auto-discovered from installed plugins.

**In Gemini CLI:** Skills activate via the `activate_skill` tool. Gemini loads skill metadata at session start and activates the full content on demand.

**In other environments:** Check your platform's documentation for how skills are loaded.

## Platform Adaptation

Skills speak in actions ("dispatch a subagent", "create a todo", "read a file") rather than naming any one runtime's tools. For per-platform tool equivalents and instructions-file conventions, see [claude-code-tools.md](references/claude-code-tools.md), [codex-tools.md](references/codex-tools.md), [copilot-tools.md](references/copilot-tools.md), [gemini-tools.md](references/gemini-tools.md), [pi-tools.md](references/pi-tools.md), and [antigravity-tools.md](references/antigravity-tools.md). Gemini CLI users get the tool mapping loaded automatically via GEMINI.md.

## Skill Priority

When multiple skills apply, use this order: **process → workflow → implementation.**

1. **Process** (`brainstorming`, `systematic-debugging`) — determine HOW to approach the task.
2. **Workflow** (`dynamic-workflow-orchestration`) — when work is large, structured, or repeated, author/run a reusable workflow instead of hand-sequencing subagents.
3. **Implementation** (`frontend-design`, `mcp-builder`) — guide execution.

The workflow tier applies to **large, structured, OR repeated** work (any one is
enough). Concrete test — reach for `dynamic-workflow-orchestration` when ANY of:
- **Repeated:** the same operation applies to **3+ similar units** (files, services,
  repos, endpoints, scenarios).
- **Structured:** the work has **2+ coordinated stages** where one stage's outputs
  feed the next (find → verify → synthesize).
- **Large:** you expect to dispatch **more than ~4 subagents** to cover it.

If none hold — a single file, a single question, one small change — skip the tier.
"Refactor 3 functions the same way" qualifies (repeated); "update one dependency"
does not.

- "Let's build X" (large or multi-step) → brainstorming → dynamic-workflow-orchestration → implementation.
- "Add one small helper" (small, one-off) → brainstorming → implementation (no workflow tier).
- "Fix this bug" → systematic-debugging → (dynamic-workflow-orchestration only if the fix is large or repeated) → domain skills.

## In High-Autonomy / Ultracode Runs

**You are in a high-autonomy run when any of these hold:** the user granted
open-ended autonomy ("work on this overnight," "improve as much as you can," "I
trust you — approve your own plan"); the session is in an ultracode/max-effort
mode; or the user pre-authorized implementation without check-ins (see "When the
user says skip the process"). If none hold, work normally — collaborative, with
the usual approval gates.

In a high-autonomy run: for substantive work, default to
`dynamic-workflow-orchestration` (apply the Skill Priority test above) and parallel
subagents. Parallelize **independent** tasks (disjoint files, ideally isolated
worktrees); keep coupled/shared-state work sequential. Be terse to the user — in
practice: lead with what you did and what's next, one short line between tool
calls, no progress essays; put detail in files, not chat.

**High effort scales orchestration, not model tier.** Max-effort/ultracode means
more agents, more parallel lanes, adversarial verification, loop-until-dry — it
does NOT mean upgrading every subagent to the top model or letting lanes inherit
the session's (possibly premium) tier. Mechanical lanes stay tiered down even at
max effort; set each lane's model explicitly per its role (see
`dynamic-workflow-orchestration` → "Tier every lane explicitly").

**When you have enough information to act, act.** The skill check is mandatory; analysis paralysis is not. Don't loop on clarifying questions or re-planning once the path is clear, and don't stop between tasks to check in — stop only on a blocker you can't resolve, genuine ambiguity, or completion.

## Red Flags

These thoughts mean STOP — you're rationalizing past the skill check:

| Thought | Reality |
|---------|---------|
| "This is just a simple question" | Questions are tasks. Check for skills. |
| "I need more context first" | Skill check comes BEFORE clarifying questions. |
| "Let me explore the codebase first" | Skills tell you HOW to explore. Check first. |
| "I can check git/files quickly" | Files lack conversation context. Check for skills. |
| "Let me gather information first" | Skills tell you HOW to gather information. |
| "This doesn't need a formal skill" | If a skill exists, use it. |
| "I remember this skill" | Skills evolve. Read current version. |
| "This doesn't count as a task" | Action = task. Check for skills. |
| "The skill is overkill" | Simple things become complex. Use it. |
| "I'll just do this one thing first" | Check BEFORE doing anything. |
| "This feels productive" | Undisciplined action wastes time. Skills prevent this. |
| "I know what that means" | Knowing the concept ≠ using the skill. Invoke it. |
| "The user said no process" | That waives the *pause*, not the discipline. Follow "When the user says skip the process": one-line stated scope, then build — and never skip verification or jump to main. |
| "They're in a hurry, skip verification" | Speed pressure never waives evidence-before-claims. A fast wrong "done" is slower than a verified one. |

## Skill Types

**Rigid** (TDD, systematic-debugging): follow exactly; don't adapt away discipline. **Flexible** (patterns): adapt principles to context. The skill tells you which.
</content>
</invoke>
