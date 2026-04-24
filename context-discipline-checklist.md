# Context-Discipline Checklist for AI Coding-Agent Runs

Use this checklist to evaluate one coding-agent session. The goal is not more process; the goal is fewer avoidable failures and cleaner review.

## Before the agent edits files

- [ ] The exact task is stated in one or two sentences.
- [ ] Non-goals are explicit: what should not change.
- [ ] Relevant repo instructions are in files (`AGENTS.md`, `CLAUDE.md`, Cursor rules, etc.), not only in chat.
- [ ] The agent identifies likely files/directories before editing.
- [ ] The agent states assumptions and asks only blocking questions.
- [ ] Acceptance checks are chosen before implementation.
- [ ] A rollback or safe-stop condition is named for risky changes.

## During implementation

- [ ] The agent works against the plan instead of exploring indefinitely.
- [ ] New scope is parked unless required for the stated task.
- [ ] Broad/refactor changes are justified before being made.
- [ ] Tool outputs or file findings are summarized with enough evidence to review.
- [ ] If context gets long/noisy, the agent writes a short handoff instead of pushing through blindly.

## Before the agent says “done”

- [ ] The final response lists files changed and why.
- [ ] Tests/build/lint/typecheck/manual checks are listed with exact commands or explicit “not run” reasons.
- [ ] Known residual risks are named.
- [ ] The result is tied back to the original acceptance checks.
- [ ] The next smallest step is obvious.

## Handoff quality

A new session should be able to resume from the handoff without reading the whole chat. The handoff should include:

- [ ] current task state,
- [ ] completed work,
- [ ] not-done work,
- [ ] evidence gathered,
- [ ] commands already run,
- [ ] decisions made,
- [ ] next action.

## Score the run

Rate 1–5:

- Plan clarity: ___ / 5
- Context relevance: ___ / 5
- Verification evidence: ___ / 5
- Reviewability: ___ / 5
- Handoff quality: ___ / 5

Keep the repo operating file if at least two scores improve compared with your normal agent workflow.

## Failure classification

If the run went badly, mark the primary failure type:

- [ ] Context failure — agent lacked or lost important project facts.
- [ ] Planning failure — task/non-goals/acceptance checks were unclear.
- [ ] Tool-use failure — agent ran the wrong command, skipped inspection, or misread output.
- [ ] Verification failure — final answer claimed success without enough evidence.
- [ ] Review failure — human could not quickly understand what changed or why.

Update one repo instruction or checklist item based on the failure. Do not respond by dumping a giant new prompt into every session.
