# critical-review

Adversarial-collaboration code review of current changes. The plugin adds the `/critical-review` slash command to Claude Code — a structured review of work that was just generated (typically by Claude in an earlier turn).

## What it does

- Reads the working-tree diff (or a referenced PR / scoped path).
- If the conversation contains a plan (an `ExitPlanMode` result, or a numbered plan written before code), enumerates the plan as a checklist and judges each item ✅ Done / ⚠️ Deviated / ❌ Missing / ➕ Scope creep against the actual diff.
- Reads the diff with skeptical eyes — surfaces logic bugs, missing edge cases, security boundary issues, and project-rule violations from `CLAUDE.md`.
- Verifies suspicions before voicing them (greps, runs typecheck/tests where cheap).
- Outputs a structured review with **Summary**, **Issues** (severity-ranked), **Improvements**, **Plan check**, and **Verified** sections.
- Ends with a specific offer to fix the findings — never silently applies changes.

## Usage

```text
/critical-review                    # review the current working-tree changes
/critical-review #142               # review GitHub PR #142
/critical-review apps/web/app/**    # restrict to a path/glob
/critical-review some context...    # any other text is treated as freeform context
```

## Install

Via the [`power-skills`](https://github.com/LevanArabuli/power-skills) marketplace:

```text
/plugin marketplace add LevanArabuli/power-skills
/plugin install critical-review@power-skills
```

Or copy the command file directly:

```bash
curl -fsSL https://raw.githubusercontent.com/LevanArabuli/power-skills/main/plugins/critical-review/commands/critical-review.md \
  -o ~/.claude/commands/critical-review.md
```

## Why "adversarial collaboration"?

AI-generated code has predictable failure modes — plausible-looking implementations that don't actually do what their names suggest, plan steps quietly skipped, framework rules violated because the model pattern-matched on similar-but-different code from training. The most expensive bugs are in code that _looks_ correct. The default stance of this command is "show me" — assume the code is wrong until verified.

See [`commands/critical-review.md`](./commands/critical-review.md) for the full prompt.
