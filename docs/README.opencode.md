# Maestro for OpenCode

Complete guide for using Maestro with [OpenCode.ai](https://opencode.ai).

This is this fork's own doc, pointed at
[lucasmcoleman/maestro-skills](https://github.com/lucasmcoleman/maestro-skills) —
not upstream `obra/superpowers`. Maestro has no published npm package (the name
`maestro` is already taken on the npm registry by an unrelated project), so
installation is git-backed, the same mechanism OpenCode uses for Superpowers
itself.

## Installation

Add maestro to the `plugin` array in your `opencode.json` (global or project-level):

```json
{
  "plugin": ["maestro@git+https://github.com/lucasmcoleman/maestro-skills.git"]
}
```

Restart OpenCode. The plugin installs through OpenCode's plugin manager and
registers all skills.

Verify by asking: "Tell me about your maestro"

OpenCode uses its own plugin install. If you also use Claude Code, Codex, or
another harness, install Maestro separately for each one.

### Migrating from the old symlink-based install

If you previously installed Superpowers or Maestro using `git clone` and symlinks, remove the old setup:

```bash
# Remove old symlinks
rm -f ~/.config/opencode/plugins/maestro.js
rm -rf ~/.config/opencode/skills/maestro

# Optionally remove the cloned repo
rm -rf ~/.config/opencode/maestro-skills

# Remove skills.paths from opencode.json if you added one for maestro
```

Then follow the installation steps above.

## Usage

### Finding Skills

Use OpenCode's native `skill` tool to list all available skills:

```
use skill tool to list skills
```

### Loading a Skill

```
use skill tool to load brainstorming
```

### Personal Skills

Create your own skills in `~/.config/opencode/skills/`:

```bash
mkdir -p ~/.config/opencode/skills/my-skill
```

Create `~/.config/opencode/skills/my-skill/SKILL.md`:

```markdown
---
name: my-skill
description: Use when [condition] - [what it does]
---

# My Skill

[Your skill content here]
```

### Project Skills

Create project-specific skills in `.opencode/skills/` within your project.

**Skill Priority:** Project skills > Personal skills > Maestro skills

## Updating

OpenCode installs Maestro through a git-backed package spec. Some OpenCode
and Bun versions pin that resolved git dependency in a lockfile or cache, so a
restart may not pick up the newest Maestro commit. If updates do not appear,
clear OpenCode's package cache or reinstall the plugin.

To pin a specific revision, use a commit SHA (this fork has no published
version tags yet, so a `#vX.Y.Z` ref like upstream Superpowers uses will not
resolve):

```json
{
  "plugin": ["maestro@git+https://github.com/lucasmcoleman/maestro-skills.git#<commit-sha>"]
}
```

## How It Works

The plugin does two things:

1. **Injects bootstrap context** via the `experimental.chat.messages.transform` hook, adding maestro awareness to every conversation.
2. **Registers the skills directory** via the `config` hook, so OpenCode discovers all maestro skills without symlinks or manual config.

### Tool Mapping

Skills speak in actions rather than naming any one runtime's tools. On OpenCode these resolve to:

- "Create a todo" / "mark complete in todo list" → `todowrite`
- `Subagent (general-purpose):` template → OpenCode's `task` tool with `subagent_type: "general"` (or `"explore"` for codebase exploration)
- "Invoke a skill" → OpenCode's native `skill` tool
- "Read a file" → `read`
- "Create a file" / "edit a file" / "delete a file" → `apply_patch`
- "Run a shell command" → `bash`
- "Search file contents" / "find files by name" → `grep`, `glob`
- "Fetch a URL" → `webfetch`

(Verified against the installed OpenCode CLI's tool inventory.)

## Troubleshooting

### Plugin not loading

1. Check OpenCode logs: `opencode run --print-logs "hello" 2>&1 | grep -i maestro`
2. Verify the plugin line in your `opencode.json` is correct
3. Make sure you're running a recent version of OpenCode

### Windows install issues

Some Windows OpenCode builds have upstream installer issues with git-backed
plugin specs, including cache paths for `git+https` URLs and Bun not finding
`git.exe` even when it works in a normal terminal. If OpenCode cannot install
the plugin, try installing with system npm and pointing OpenCode at the local
package:

```powershell
npm install maestro@git+https://github.com/lucasmcoleman/maestro-skills.git --prefix "$HOME\.config\opencode"
```

Then use the installed package path in `opencode.json`:

```json
{
  "plugin": ["~/.config/opencode/node_modules/maestro"]
}
```

### Skills not found

1. Use OpenCode's `skill` tool to list available skills
2. Check that the plugin is loading (see above)
3. Each skill needs a `SKILL.md` file with valid YAML frontmatter

### Bootstrap not appearing

1. Check OpenCode version supports `experimental.chat.messages.transform` hook
2. Restart OpenCode after config changes

## Getting Help

- Report issues: https://github.com/lucasmcoleman/maestro-skills/issues
- Main documentation: https://github.com/lucasmcoleman/maestro-skills
- OpenCode docs: https://opencode.ai/docs/
