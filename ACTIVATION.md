# Activating Maestro

**Maestro** is a standalone plugin (a Fable+Opus orchestration blend derived from
Superpowers). It is **self-contained** — it ships all 15 skills (the 8 reworked
orchestration skills + the new `dynamic-workflow-orchestration` + the 6 inherited
base skills), so it fully **replaces** stock `superpowers`. Nothing in the
original `superpowers/6.0.3` directory was modified.

- Repo dir (also the plugin's live source — see below): wherever you cloned this
  repo, e.g. `/server/programming/maestro-skills`.
- Plugin id / skill namespace: `maestro` (skills invoke as `maestro:<skill>`)
- It is its own local marketplace: `maestro-local` (`.claude-plugin/marketplace.json`, `source: "./"`).

Claude Code's `/plugin marketplace add <path>` registers a **`directory`-source**
marketplace in `~/.claude/plugins/known_marketplaces.json` — it points straight at
your working tree (`installLocation` == the repo path itself), not a
version-numbered cache copy. That means editing files in the repo (including a
`git pull`) takes effect without re-adding the marketplace or reinstalling the
plugin; only the *installed version string* in `installed_plugins.json` is a
snapshot taken at install/update time (compare it against this repo's
`.claude-plugin/plugin.json:version` if you want to confirm you're current).

---

## Method A — `/plugin` UI (recommended, supported)

Run these in Claude Code (the `!`-prefix runs a command in-session if you prefer),
substituting the actual path to your clone of this repo for `<repo-path>`
(e.g. `/server/programming/maestro-skills`):

1. **Add the repo as a local marketplace** (point at the dir that contains `.claude-plugin/marketplace.json`):
   ```
   /plugin marketplace add <repo-path>
   ```
2. **Install the plugin:**
   ```
   /plugin install maestro@maestro-local
   ```
3. **Disable stock superpowers** so you don't get duplicate, near-identically
   described skills competing for auto-selection (Maestro is a superset, so you
   lose nothing):
   ```
   /plugin uninstall superpowers@claude-plugins-official
   ```
4. **Reload** Claude Code. Confirm Maestro is live: the `maestro:dynamic-workflow-orchestration`
   skill should be listed (it does not exist in stock superpowers), and skills
   should appear under the `maestro:` namespace.

> If `/plugin marketplace add` rejects a local path on your build, use Method B.

## Method B — manual config edit (fallback)

1. **`~/.claude/plugins/known_marketplaces.json`** — add a `directory`-source
   entry pointing at your clone (this is what Method A does for you):
   ```json
   "maestro-local": {
     "source": { "source": "directory", "path": "<repo-path>" },
     "installLocation": "<repo-path>"
   }
   ```
2. **`~/.claude/plugins/installed_plugins.json`** — add a sibling entry under `plugins`:
   ```json
   "maestro@maestro-local": [
     {
       "scope": "user",
       "installPath": "<repo-path>",
       "version": "<version from .claude-plugin/plugin.json>"
     }
   ]
   ```
   and **remove** the `"superpowers@claude-plugins-official"` entry (or leave it
   and expect duplicate skills).
3. Reload Claude Code.

---

## Why disable superpowers
Maestro carries all 14 original skill names plus `dynamic-workflow-orchestration`.
If both plugins are active, every shared skill exists twice
(`superpowers:brainstorming` AND `maestro:brainstorming`) with similar trigger
descriptions, which muddies automatic skill selection. Running Maestro alone
avoids that. The 6 inherited base skills (`using-git-worktrees`,
`finishing-a-development-branch`, `test-driven-development`,
`receiving-code-review`, `systematic-debugging`, `writing-skills`) are bundled
with only their namespace/branding references updated (`superpowers:` → `maestro:`,
and the bootstrap skill renamed `using-superpowers` → `using-maestro`), so
disabling superpowers loses nothing.

## Reverting to stock superpowers
- Method A: `/plugin uninstall maestro@maestro-local` then
  `/plugin install superpowers@claude-plugins-official` (it's still on disk under
  `~/.claude/plugins/cache/claude-plugins-official/superpowers/<version>` —
  check `installed_plugins.json` for the exact version cached on your machine),
  reload.
- Method B: reverse the two JSON edits.

Because the stock `superpowers` cache directory was never touched, reverting fully
restores stock behavior.

## Provenance & docs
- What changed and why: `README.md`
- The design contract behind the blend: `BLEND_DOCTRINE.md`
- Test evidence: `test-harness/REPORT.md`, `REPORT.v2.md`, `REPORT.experiment.md`, `REPORT.fixes.md`
- Upstream lineage: the original Superpowers docs (`README.superpowers-upstream.md`, `RELEASE-NOTES.md`) are retained for credit.
