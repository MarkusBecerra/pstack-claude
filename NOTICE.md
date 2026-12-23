# Notice

This plugin is a modified port of **pstack** by Lauren Tan ("poteto"), published at
<https://github.com/cursor/plugins/tree/main/pstack> under the MIT License. The upstream
copyright and permission notice are kept in [`LICENSE-pstack`](LICENSE-pstack).

Ported from upstream commit `37a77f767cd0a409a746e00bff005f6a9166d218` (pstack 0.15.51).

## What changed from upstream

- Cursor tool and field names are rewritten to Claude Code's in the files themselves
  (`Task` to `Agent`, `AskQuestion` to `AskUserQuestion`, `readonly` subagents to `Explore`,
  cloud agents to `isolation: "worktree"`, `.cursor/` paths to `.claude/`), so no runtime
  adapter is needed.
- Model slugs are replaced by Claude Code `model` + `effort` roles in
  `plugin/skills/poteto-mode/references/models.md`, overridable in
  `~/.claude/rules/pstack-models.md`. Gemini panel seats became `sonnet`.
- References to the `cursor-team-kit` plugin and to Cursor's Origin forge, Bugbot setup,
  Custom Modes, and built-in skills point at Claude Code equivalents (`/simplify`, `run`,
  `skill-creator`, `/loop`, `subscribe_pr_activity`) or at `gh`.
- Removed: `setup-pstack`, `make-bot-ui`, `ketchup-video`, `statechart`,
  `create-formal-verification-skill`, `maintain-formal-verification-skill`, the `benny`
  automations, `docs/`, and the Claude Code adapter page.
- Added: `cpp-best-practices` and the `CMake vcpkg` playbook.
- `poteto-help` is rewritten for this catalog.
