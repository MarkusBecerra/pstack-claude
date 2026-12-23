# pstack-claude

A Claude Code port of [pstack](https://github.com/cursor/plugins/tree/main/pstack), poteto's workflow plugin for Cursor: go deep first, write less but higher-quality code, and run parallel agents with confidence. This version speaks Claude Code natively, drops the Cursor-only parts, and adds C++ and CMake/vcpkg guidance. See [NOTICE.md](NOTICE.md) for exactly what changed.

## Install

In Claude Code on your machine:

```
/plugin marketplace add markusbecerra/pstack-claude
/plugin install pstack@pstack-claude
```

Then start a task with a goal and a check that can pass or fail:

```
/pstack:poteto-mode the CSV exporter drops the last row. fix it. done = a 3-row fixture exports exactly 3 rows.
```

`/pstack:poteto-help <question>` finds the right skill for a situation. For a short walkthrough of how to use it well, read [TUTORIAL.md](TUTORIAL.md).

### Cloud sessions

To load the plugin in Claude Code cloud sessions for a repository, add this to that repository's `.claude/settings.json` and commit it:

```json
{
  "extraKnownMarketplaces": {
    "pstack-claude": { "source": { "source": "github", "repo": "markusbecerra/pstack-claude" } }
  },
  "enabledPlugins": { "pstack@pstack-claude": true }
}
```

The marketplace repository is public, so cloud sessions can read it without any extra GitHub access.

## How it fits together

```mermaid
flowchart TD
    U["/pstack:poteto-mode + goal"] --> PM[poteto-mode]
    PM -->|matches task| PB["playbook<br/>(bug-fix, feature, perf-issue, cmake-vcpkg, ...)"]
    PM -->|reads and cites| PR["principle-* skills<br/>(24 one-rule skills)"]
    PB -->|routes to| WS["workflow skills<br/>architect, arena, swarm, interrogate,<br/>blast-radius, tdd, no-comments, unslop"]
    PB -->|spawns| PA["pstack:poteto-agent subagents<br/>model + effort from models.md"]
    WS -->|spawns| SA["general-purpose / Explore subagents<br/>isolation: worktree"]
    PB --> V["verify on the real artifact<br/>verify-* skill, run, Playwright, sanitizers"]
    V --> PRQ["Opening a PR"]
```

| Layer | What it is | Where |
| --- | --- | --- |
| Entry | `poteto-mode` picks a playbook and enforces the non-negotiables | `plugin/skills/poteto-mode/SKILL.md` |
| Playbooks | 23 step lists (Bug fix, Feature, Perf issue, Shipping, CMake vcpkg, ...) | `plugin/skills/poteto-mode/playbooks/` |
| Principles | 24 one-rule skills the mode reads and cites | `plugin/skills/principle-*/` |
| Workflow skills | Fan-out, review, explanation, and writing skills | `plugin/skills/<name>/` |
| Language rules | `cpp-best-practices`, `typescript-best-practices` | `plugin/skills/` |
| Agents | `poteto-agent` (delegate), `comment-sicko` (comment reviewer) | `plugin/agents/` |
| Models | Per-role `model` + `effort` defaults | `plugin/skills/poteto-mode/references/models.md` |

## Models

Every subagent gets a role, and each role maps to a Claude Code `model` and `effort`. Defaults: `opus xhigh` for code and judgment, `opus high` for swarm workers and verification, and a `fable` / `opus` / `sonnet` panel for `arena` and `interrogate`. Override any role in `~/.claude/rules/pstack-models.md`:

```
judgment and prose: opus high
swarm workers: sonnet high
```

## Skills

| Area | Skills |
| --- | --- |
| Entry and help | `poteto-mode`, `poteto-help` |
| Understand | `how`, `why`, `teach`, `in-your-own-words`, `reframe`, `sharpen`, `bro` |
| Design and review | `architect`, `blast-radius`, `interrogate`, `correct`, `figure-it-out`, `tdd`, `benchmark-checklist` |
| Parallel agents | `arena`, `swarm` |
| Writing | `unslop`, `technical-writing`, `no-comments`, `no-prose` |
| Context | `ketchup`, `recall`, `reflect`, `show-me-your-work`, `automate-me` |
| Verification | `create-verification-skill`, `maintain-verification-skill` |
| Language | `cpp-best-practices`, `typescript-best-practices` |
| Principles | 24 `principle-*` skills |

Claude can start `poteto-mode` itself when a task or your instructions call for it. Every other skill sets `disable-model-invocation`, so it loads only when you type it or `poteto-mode` reads it.

## Development

- `claude plugin validate .` checks the marketplace and plugin manifests.
- `cd plugin/skills/poteto-mode/scripts && bun install && bun test watch-pr` runs the PR watcher's tests. The watcher uses `gh`'s GraphQL API, so it works on your machine but not in Claude Code cloud sessions, where the Babysit playbook uses `subscribe_pr_activity` instead.
- A new skill goes in `plugin/skills/<name>/SKILL.md` and gets a row in `poteto-help`'s catalog.

## License

MIT. This repository's own changes are © Markus Becerra ([LICENSE](LICENSE)). The upstream pstack content is © Lauren Tan ([LICENSE-pstack](LICENSE-pstack)).
