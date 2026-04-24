# AGENTS.md — Compact Repo Operating Skeleton

> Purpose: give AI coding agents a stable, short operating guide for this repo. Keep this file high-signal. Delete rules that do not change behavior.

## 1. Project snapshot

- Project: `[name]`
- What it does: `[one sentence]`
- Primary users/buyers: `[who this serves]`
- Current priority: `[current goal or milestone]`
- Non-goals for now: `[what agents should not expand into]`

## 2. Repo map

- Main app/code: `[paths]`
- Tests: `[paths]`
- Docs/plans: `[paths]`
- Config/build files: `[paths]`
- Generated or vendor files to avoid editing: `[paths]`

## 3. Commands and verification

Use these commands when relevant. If a command is skipped, explain why.

- Install/setup: `[command]`
- Run app/dev server: `[command]`
- Tests: `[command]`
- Typecheck: `[command]`
- Lint/format: `[command]`
- Build: `[command]`
- Other required manual check: `[steps]`

## 4. Work loop for agents

Before editing:

1. Restate the task and non-goals.
2. Inspect relevant files before proposing changes.
3. Identify acceptance checks.
4. Make the smallest safe plan.
5. Call out assumptions and blockers.

While editing:

1. Keep changes scoped to the stated task.
2. Avoid drive-by refactors unless required.
3. Prefer clear, reviewable diffs over cleverness.
4. Update docs/tests when behavior changes.

Before final response:

1. Summarize files changed and why.
2. Report verification commands and outcomes.
3. List checks not run and why.
4. State residual risks.
5. Name the next smallest step.

## 5. Style and architecture rules

- Language/framework conventions: `[project conventions]`
- Error handling: `[expectations]`
- State/data model rules: `[expectations]`
- UI/API conventions: `[expectations]`
- Security/privacy constraints: `[constraints]`
- Performance constraints: `[constraints]`

## 6. Handoff template

When context is getting long or work is unfinished, write this handoff:

```md
## Agent handoff

- Task: ...
- Non-goals: ...
- Current state: ...
- Completed: ...
- Not done: ...
- Files touched: ...
- Commands run + outcomes: ...
- Decisions made: ...
- Risks/blockers: ...
- Next smallest step: ...
```

## 7. Failure review

When an agent run fails, classify it before changing rules:

- Context failure: what fact was missing or lost?
- Planning failure: what acceptance check or non-goal was unclear?
- Tool-use failure: what command/file/output was mishandled?
- Verification failure: what evidence was missing?
- Review failure: what made the diff hard to trust?

Add or edit one rule only if it would have prevented the failure. Keep this file compact.
