# pstack tutorial

A quick read on getting the most out of pstack. For installation, see the [README](README.md).

## 1. The one idea

pstack makes Claude **go deep before it goes fast**. It understands the problem first, proves it with a real run, and keeps the change small. You give it a **goal** and a **check that can pass or fail**, and it supplies the steps.

```
you:  /pstack:poteto-mode <goal>. done = <check>
          │
          ▼
   poteto-mode ── picks a playbook (bug-fix, feature, perf-issue, cmake-vcpkg, …)
          │          └─ reads the principles it applies, and names them in its reply
          ▼
   playbook steps ── call other skills as needed
          │          (architect, tdd, interrogate, swarm, cpp-best-practices, …)
          ▼
   verify on the real thing ── real command output, a test going from failing to passing, a sanitizer run
          ▼
   reply: what changed, the evidence, which principles shaped which decision
```

You almost never call the other skills yourself. `poteto-mode` routes to them.

## 2. Writing a good prompt

| Put in | Leave out |
|---|---|
| **The goal**: what's wrong or what you want | **The how**: leave room for a better approach |
| **The done check**: something that passes or fails | **A list of steps or skills**: the playbook's order is better |
| **The proof to show**: real output, before and after numbers | **Your theory of the cause**: hold it until Claude has restated the problem |
| **What you already know**: the symptom, the repro, a log | |
| **Constraints**: "repro first", "zero behaviour change", "let me review before proceeding" | |

"Make it faster" is weak. This is strong:

```
/pstack:poteto-mode exporting a 10,000-row report takes 9s on the release build.
trace it, fix the measured cause, show me before/after timings.
```

## 3. Five prompts to start with

**Bug:**
```
/pstack:poteto-mode the parser drops the last record of the input file. repro first, then fix and verify.
```
It reproduces the bug, narrows down the cause, lands a failing test before the fix (via `tdd`), and shows the output going from failing to passing.

**Feature:**
```
/pstack:poteto-mode add a "last used" date to saved items. the existing JSON output stays byte-identical. verify both.
```

**Understand before changing:**
```
/pstack:how does the import pipeline decide which parser to use?
/pstack:why is this setting a list instead of separate fields?
```

**C++ or build work:**
```
/pstack:poteto-mode add <library> via vcpkg. every CI preset builds from clean.
```
This runs the CMake vcpkg playbook and applies `cpp-best-practices`. It's also a good way to learn the advanced C++ rules: ask Claude to explain which rule changed each choice.

**Review before you ship:**
```
/pstack:interrogate the whole branch, skeptically. don't change anything. real bugs only.
```
Several models try to break your change, and a finding survives only if a run proves it.

## 4. Steering mid-run

- **Short follow-ups are whole prompts.** "do it", "continue", "keep going until done".
- **Say "new task"** when you switch topics. Otherwise Claude treats the message as the next step.
- **Name a principle to correct course.** "apply prove it works. show me the real output, not the build log." Claude has already read the rule, so the name is enough.
- **`/pstack:bro`** restates the last reply in plain words.
- **`/pstack:ketchup`** catches you up after you've been away from the chat, and lists every decision waiting on you.

## 5. Bigger moves

| When you want to | Use |
|---|---|
| Have several attempts at the same task, then combine the best parts | `/pstack:arena` |
| Run many parallel checks, one worker per package or file | `/pstack:swarm` |
| Settle types and module shape before writing code | `/pstack:architect` |
| Let it run while you're away | `/pstack:poteto-mode im stepping away. <goal> in a fresh worktree. done = <checks>. keep a decision log. /loop until done.` |
| Pick up a run you left | `/pstack:show-me-your-work catch me up` |
| Make pstack learn from a session | `/pstack:reflect` (approve only edits that would change a future decision) |
| Turn your own working habits into a skill | `/pstack:automate-me`, which writes a personal `<name>-mode` skill from your history |

More prompts worth copying are in [`recipes.md`](plugin/skills/poteto-help/references/recipes.md), and more on wording them in [`prompting.md`](plugin/skills/poteto-help/references/prompting.md).

## 6. Tips for cost and pace

- **Save `poteto-mode` for work that needs rigor.** It spawns subagents and review panels, and those cost tokens. For quick questions, ask plainly.
- **Turn down the models if runs cost too much.** Create `~/.claude/rules/pstack-models.md` with lines like `judgment and prose: opus high` or `swarm workers: sonnet high`. The roles and defaults are in [`models.md`](plugin/skills/poteto-mode/references/models.md).
- **When in doubt, ask the guide.** `/pstack:poteto-help <question>` maps any situation to the right skill or playbook, with an example prompt.

**A good first week:** use `poteto-mode` for every real bug or feature, `how`/`why` before touching unfamiliar code, and `interrogate` before each PR. Run `reflect` at the end of the week.
