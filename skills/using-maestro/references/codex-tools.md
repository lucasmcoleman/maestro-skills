# Codex Tool Mapping

Use the tools and permissions exposed by the current Codex session. Follow
higher-priority harness and project instructions when they restrict an action.

| Action skills request | Codex equivalent |
|----------------------|------------------|
| Read, search, or list files | The available shell tool, such as `exec_command` |
| Create / edit / delete a file | `apply_patch` where available |
| Run a shell command | The available shell tool, such as `exec_command` |
| Read a URL or search the web | Use an available web tool or connector. CLI web search can be configured as `live`, `cached`, or `disabled`. |
| Invoke a skill | Use Codex's skill catalog. In the CLI, use `$` or `/skills` to select a skill explicitly. Codex loads the selected skill from its `SKILL.md`. |
| Dispatch one or more subagents | `spawn_agent` when exposed and authorized. Keep parallel scopes independent. |
| Wait for a subagent result | `wait_agent` when exposed |
| Send a follow-up or close a completed agent | Use the session's exposed controls. `followup_task` and `close_agent` are surface-dependent. Interrupting a running agent is a separate action. |
| Track tasks | `update_plan` when available |

## Instructions file

When a skill mentions "your instructions file", on Codex this is **`AGENTS.md`** at the project root. Codex also reads `~/.codex/AGENTS.md` for global context, and an `AGENTS.override.md` (in the project tree or `~/.codex/`) takes precedence when present. Codex walks from the project root down to the current working directory, concatenating `AGENTS.md` files it finds along the way, up to `project_doc_max_bytes` (32 KiB by default).

## Personal skills directory

For personal skills shared across repositories, use `~/.agents/skills/`. Each
skill has its own directory containing a `SKILL.md` with `name` and
`description` frontmatter. See [Codex skill loading](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills).

## Workflow and subagent availability

Claude Code's JavaScript `Workflow` tool and its `agent()` API are specific to
that harness. In Codex, use exposed and authorized subagent tools to perform
the same stages. When delegation is unavailable or restricted, run the stages
sequentially and say if the review could not be independent.

Use the current session's tools and instructions to determine whether you can
delegate. Codex CLI 0.171.0 marks the old `multi_agent` feature key deprecated.
See [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
for current configuration and triggering behavior.

## Choosing a subagent model

Choose a model available to your client and account. Check the model picker
or use `codex debug models` where available. The following slugs are examples
from the [Codex model catalog](https://learn.chatgpt.com/docs/models).

| Lane | Example |
|------|---------|
| Narrow scans, extraction, or mechanical transformations | `gpt-6-luna` |
| Routine implementation or well-scoped audits | `gpt-6.2-sol` |
| Demanding verification, adjudication, or synthesis | `gpt-6.2-astra` |
| Visual reasoning and UI checks | `gpt-6.1-terra` |

For each delegated lane, specify the available model explicitly when the
session supports an override. Choose a supported reasoning effort for the task
and record the actual model used. If you cannot select a model, report the
limitation and use the inherited model only when the task's instructions allow
it. Check reasoning effort and model availability against the Codex client,
since the API catalog can differ.

## Environment Detection

Skills that create worktrees or finish branches should detect their
environment with read-only git commands before proceeding:

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → already in a linked worktree (skip creation)
- `BRANCH` empty → detached HEAD (cannot branch/push/PR from sandbox)

See `using-git-worktrees` Step 0 and `finishing-a-development-branch`
Step 1 for how each skill uses these signals.

## Codex App Finishing

When the sandbox blocks branch/push operations (detached HEAD in an
externally managed worktree), the agent commits all work and informs
the user to use the App's native controls:

- **"Create branch"** — names the branch, then commit/push/PR via App UI
- **"Hand off to local"** — transfers work to the user's local checkout

The agent can still run tests, stage files, and output suggested branch
names, commit messages, and PR descriptions for the user to copy.
