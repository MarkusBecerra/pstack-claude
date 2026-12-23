# Models per role

Every subagent pstack spawns names a model and an effort, passed as the `Agent` tool's `model` (`opus`, `sonnet`, `haiku`, `fable`) and `effort` (`low`, `medium`, `high`, `xhigh`) fields.

## Defaults

| Role | Value |
| --- | --- |
| `feature, refactoring` | `opus xhigh` |
| `bug-fix` | `opus xhigh` |
| `perf-issue` | `opus xhigh` |
| `hillclimb` | `opus xhigh` |
| `judgment and prose` | `opus xhigh` |
| `swarm workers` | `opus high` |
| `arena runners` | `fable high, opus high, sonnet high` |
| `arena cross-judge pool` | `sonnet high, opus high` |
| `interrogate reviewers` | `fable high, opus high, sonnet high` |

Verification always runs on the `swarm workers` value.

## Overrides

A user overrides a role by writing `~/.claude/rules/pstack-models.md`. Claude Code loads every file in `~/.claude/rules/` into each new session, so the lines are already in context. If they are not, read the file. The file has no frontmatter and one line per role, in the same shape as the table:

```
# pstack model configuration. One line per role. Delete a line to fall back to the default.
judgment and prose: opus high
swarm workers: sonnet high
arena runners: fable high, opus high, sonnet high
```

A role with no line keeps its default. A value of `inherit` runs the role on the session model: omit `model` and `effort`. A panel value is a list, and one subagent runs per entry, so the list length sets the count.

## Rules

- No role runs above `xhigh`. Never pass `max` unless the user asked for it in this session.
- If the `Agent` tool rejects a value, never pass it again. Fall back to the role's default, then omit `model` and say so.
- The arena cross-judge must differ from every runner whose work it judges. Try the pool's entries in order and take the first whose model was not a runner. If none qualifies, use the first entry and say so.
