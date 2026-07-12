---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior"
---

# Brainstorming Ideas Into Designs

Turn an idea into a design through collaborative dialogue: understand the project, resolve the real ambiguity, present a design, get approval. Then hand off to writing-plans.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

The gate is absolute. What scales is the *depth* of work before it — never whether you pass through it.

**Pre-authorization satisfies the gate.** The approval belongs to the user, so the
user can grant it in advance: "just do it," "no process needed," "I trust you —
approve your own plan" means approval is already given. Do not stop to ask for it
again. The design obligation doesn't vanish — it compresses: open your response
with **one line stating what you're about to build and any assumption you're
making**, then build. What pre-authorization never waives: verification before
claiming done, working on a branch (unless the user says otherwise), and staying
inside the requested scope. And it must come from the *user* — your own judgment
that a task is "too simple for a design" never satisfies the gate.

## Scale effort to ambiguity

When you have enough information to act, act. Don't interrogate a clear request to manufacture thoroughness.

- **Clear, small task** ("add a `--quiet` flag that suppresses INFO logs"): no questions, no recon subagent. State a one-line design, get a yes, move on.
- **Ambiguous or consequential task**: explore properly, ask what you genuinely don't know, propose approaches, present a sectioned design.

"Simple" never means *skip the gate* — it means the design is one sentence and the approval is one word. Unexamined assumptions waste the most work on the tasks that looked obvious.

## Decompose large scope first

Before refining details, check scope. If the request spans multiple independent subsystems ("a platform with chat, file storage, billing, and analytics"), flag it immediately — don't burn questions on a project that needs splitting. Help the user break it into sub-projects: what the independent pieces are, how they relate, what order to build them. Then brainstorm the first sub-project normally. Each sub-project gets its own spec → plan → implementation cycle.

## Key Principles

- **Ask through the native question tool when you have one.** If your harness provides a structured question tool (e.g. `AskUserQuestion`), use it for every clarifying question: it gives the user multiple-choice options (plus a free-text escape) and parses reliably. Compose the options yourself — that's where the design thinking lives.
- **Sequence dependent questions; batch only independent ones.** The value of asking is that each answer shapes the next question. Ask one question (or one small independent batch) at a time; never front-load a questionnaire.
- **State assumptions instead of asking the obvious.** When the answer is clear from context, name your assumption and move on.
- **Multiple choice preferred** — options are easier to answer than open-ended prompts; fall back to open-ended only when the options aren't knowable.
- **Focus questions on purpose, constraints, and success criteria** — not implementation trivia you can decide yourself.
- **YAGNI ruthlessly** — remove unnecessary features from every design. Build only what the goal needs.
- **Explore alternatives** — propose 2-3 approaches before settling, unless there is genuinely one sane approach.
- **Incremental validation** — present the design in sections and get approval on each before moving on.
- **Be flexible** — go back and clarify whenever something stops making sense, rather than pushing forward on a shaky assumption.

## The flow

You MUST create a task for each of these items and complete them in order:

1. **Explore context** — files, docs, recent commits; follow existing patterns. For a large or unfamiliar codebase, dispatch a read-only recon agent instead of reading broadly yourself (see Exploring context).
2. **Resolve ambiguity** — only what's genuinely unclear (see Key Principles for the asking mechanism). Offer a visual surface just-in-time if a question is clearer shown than told (see Visuals).
3. **Propose 2-3 approaches** — trade-offs, lead with your recommendation and why. Skip only when there's genuinely one sane approach.
4. **Present the design** — sections scaled to complexity; get approval on each. If the user pushes back, revise and re-present until approved. (If you are working in plan mode, present the design there — the user's approval of the presented design carries this gate.)
5. **Write the spec** — `docs/maestro/specs/YYYY-MM-DD-<topic>-design.md`, then commit. (User's preferred spec location overrides.)
6. **Review the spec** — self-review inline; for a substantial spec, also dispatch a fresh-context verifier (see After approval).
7. **User reviews the spec** — wait for approval; if they request changes, fix, re-review, and ask again.
8. **Invoke writing-plans.**

**The terminal state is invoking writing-plans — the ONLY skill you invoke after brainstorming.** Not frontend-design, not any other implementation skill.

## Exploring context

For a small change in familiar code, just read the relevant files directly. For a large or unfamiliar codebase, keep your own context lean by dispatching a read-only recon subagent and working from its map. Use your harness's read-only agent type (e.g. `Explore`) if it has one — cheap-tier is correct for mapping work; otherwise a general subagent instructed to be read-only:

> "Map the parts of `<repo>` relevant to `<feature/area>`. Report: the directory layout that matters, the modules/files involved and each one's responsibility, the existing patterns and conventions to follow, the integration points this work would touch, and anything that looks fragile or oversized. IGNORE and never open: `.git/`, `node_modules/`, `venv/`/`.venv/`, `dist/`/`build/`, caches, lockfiles, and large binary/data/model-weight blobs. Return a structured map citing file paths and line ranges — do NOT paste large file contents."

**Done when** you have a structured map you can ground questions and the design on.

## Presenting the design

- Once you understand what you're building, present it. Scale each section: a sentence if straightforward, up to ~200-300 words if nuanced.
- Cover what matters for this task: architecture, components, data flow, error handling, testing. Ask after each section whether it's right; revise and re-present until approved.

**Design for isolation:** break the system into units with one clear purpose and well-defined interfaces, each understandable and testable on its own. For each: what does it do, how is it used, what does it depend on? Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work. You reason best about code you can hold in context at once, and your edits are more reliable when files are focused — a file growing large is a signal it does too much.

**In existing codebases:** explore structure first and follow it. Fold in targeted improvements where existing problems affect the work — the way a good developer improves code they touch. Don't propose unrelated refactoring; respect YAGNI and the current scope.

## After approval: spec → review → plan

**Write the spec** to `docs/maestro/specs/YYYY-MM-DD-<topic>-design.md` (user's preferred location overrides) and commit it.

**Spec self-review** — read it with fresh eyes and fix inline: placeholders ("TBD"/"TODO"/vague requirements)? Internal contradictions — and does the architecture match the features? Scope — one implementation plan, or does it need decomposing? Any requirement readable two ways? Pick one, make it explicit. Fix and move on — no re-review of your own pass.

**Fresh-context verifier (substantial specs)** — a verifier who never saw your reasoning catches gaps your self-review rationalizes past. For any spec beyond a short paragraph, dispatch a fresh subagent using the template in `skills/brainstorming/spec-document-reviewer-prompt.md`. Pass it the spec's file *path*, not its contents. It checks completeness, consistency, clarity, scope, and YAGNI and returns **Approved | Issues Found**. Fix the real issues it raises; treat its recommendations as advisory.

**User review gate** — ask the user to review the committed spec:
> "Spec written and committed to `<path>`. Please review it and let me know if you want any changes before we write the implementation plan."

Wait for the response. If they request changes, make them, re-run review, and ask again. Only once they approve, invoke writing-plans.

## Visuals

Offer a visual **just-in-time, never upfront**: the first time a question would genuinely be clearer shown than told (a real mockup/layout/diagram question, not just a UI *topic*). A question about a UI topic is not automatically a visual question — "what does personality mean here?" is conceptual (use text); "which wizard layout works better?" is visual.

**The offer MUST be its own message** — nothing else in it: no other questions, no design content, only the offer. Wait for the answer. If the user declines, stay text-only and don't re-offer. Accepting does NOT mean every question goes visual — decide per question: visual only when seeing beats reading; terminal for requirements, concepts, trade-offs, and text options.

**Prefer the harness's native artifact surface when it has one** (e.g. Artifacts: a hosted, self-contained page) — it needs no local server and works on a headless box. The bundled visual-companion browser server (`skills/brainstorming/visual-companion.md`) remains the fallback for live side-by-side interaction; note it requires a reachable browser — do not assume `--open` works on a headless/SSH machine.

## Rationalizations

| Excuse | Reality |
|--------|---------|
| "This task is too simple for a design" | Simplicity judgment belongs to the user. Simple = one-sentence design + one-word approval, not no gate. |
| "The user obviously wants me to just code it" | If they wanted that, they'd say it. Pre-authorization comes from their words, not your reading of their mood. |
| "I'll design as I go" | Design-as-you-go means the code becomes the spec. Unexamined assumptions cost the most on tasks that looked obvious. |
| "Let me explore the codebase first, then decide" | Exploring is step 1 OF the brainstorm. Do it inside the skill, not instead of it. |
| "They approved something like this before" | Approval doesn't transfer between designs. Each design gets its own yes. |
| "It's just a refactor / small fix" | Modifying behavior is creative work. The gate scales down; it never disappears. |
| "Asking questions will annoy them" | One well-chosen multiple-choice question costs seconds. Building the wrong thing costs the whole task. |

## Red Flags — STOP

- Code, scaffolding, or file edits before an approved design
- Invoking an implementation skill from inside brainstorming
- A design "approved" by your own judgment rather than the user's words
- Zero questions asked on a genuinely ambiguous request
- A questionnaire fired all at once on a request that needed a dialogue
- Interrogating a request that was already clear (see Scale effort to ambiguity)

**All of these mean: return to the flow, present the design, get the approval.**
