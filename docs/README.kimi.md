# Maestro for Kimi Code

Complete guide for using Maestro with [Kimi Code](https://github.com/MoonshotAI/kimi-code).

This is this fork's own doc, pointed at
[lucasmcoleman/maestro-skills](https://github.com/lucasmcoleman/maestro-skills) —
not upstream `obra/superpowers`. Maestro is not published to Kimi Code's plugin
marketplace; install it by pointing Kimi at this repository directly.

## Installation

```text
/plugins install https://github.com/lucasmcoleman/maestro-skills
```

This fork has no `dev` branch and no published GitHub releases yet — everything
lands on `main`. If a bare repository URL fails to resolve on your Kimi Code
version (some builds expect a tagged release), pin the branch explicitly:

```text
/plugins install https://github.com/lucasmcoleman/maestro-skills/tree/main
```

Kimi Code applies plugin changes to new sessions. After installing, updating, enabling, disabling, or reloading a plugin, start a fresh session with `/new`.

## How It Works

The Kimi plugin manifest lives at `.kimi-plugin/plugin.json`.

The manifest does three things:

1. Points Kimi Code at the existing `skills/` directory.
2. Loads `using-maestro` at session start through `sessionStart.skill`.
3. Provides Kimi-specific tool mapping through `skillInstructions`.

Kimi Code reads Maestro skills from this repository. There are no copied skills, symlinks, hooks, or extra runtime dependencies.

## Tool Mapping

Skills describe actions instead of hard-coding one runtime's tool names. On Kimi Code these resolve to:

- "Ask the user" / "ask clarifying questions" -> `AskUserQuestion`
- "Create a todo" / "mark complete in todo list" -> `TodoList`
- "Dispatch a subagent" -> `Agent`
- "Invoke a skill" -> Kimi Code's native `Skill` tool
- "Read a file" / "write a file" / "edit a file" -> `Read`, `Write`, `Edit`
- "Run a shell command" -> `Bash`
- "Search file contents" -> `Grep`
- "Find files by path or pattern" -> `Glob`
- "Fetch a URL" -> `FetchURL`
- "Search the web" -> `WebSearch`

## Updating

Reinstall to pick up new commits:

```text
/plugins install https://github.com/lucasmcoleman/maestro-skills
```

Start a fresh session with `/new` after updating. (Kimi Code's plugin manager
"update from marketplace" flow does not apply here since this fork isn't
listed in a marketplace.)

## Troubleshooting

### Plugin not loading

1. Run `/plugins info maestro` and check diagnostics.
2. Make sure the plugin is enabled.
3. Start a fresh session with `/new` after install or update.

### Bare repository URL install behaves unexpectedly

Some Kimi Code builds resolve a bare repository URL to its latest GitHub
release when one exists. This fork has no releases, so install behavior for a
bare URL is unverified — if it errors or grabs stale content, pin the branch
explicitly:

```text
/plugins install https://github.com/lucasmcoleman/maestro-skills/tree/main
```

### Skills not triggering

1. Confirm `/plugins info maestro` shows the plugin enabled.
2. Start a fresh session with `/new`.
3. Try the acceptance prompt: `Let's make a react todo list`. A working install should load `brainstorming` before writing code.
