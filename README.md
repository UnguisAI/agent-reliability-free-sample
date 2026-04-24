# Agent Reliability Free Sample

A small, copyable starting point for making AI coding-agent runs easier to plan, verify, review, and resume.

## Who this is for

Solo technical founders and AI-heavy indie builders who already use coding agents on real repositories and have felt one of these problems:

- the agent starts editing before the task and non-goals are clear,
- important repo conventions live only in chat history,
- the final answer says "done" without enough verification evidence,
- a long session gets compacted or reset and the next session cannot resume cleanly,
- a broad refactor sneaks into what should have been a small task.

## What this free sample includes

- `AGENTS.md` — a compact repo operating-file skeleton you can copy into a project and trim.
- `context-discipline-checklist.md` — a checklist for evaluating one AI coding-agent run.
- `dogfood-evidence.md` — a short internal before/after example showing how the skeleton changed one local operator repo's agent handoff discipline.
- `.github/ISSUE_TEMPLATE/agent-run-feedback.md` — an optional feedback template for reporting one scrubbed agent-run result if this is published as a GitHub repo.

This is intentionally not a giant prompt pack. The goal is a small reliability layer: stable repo instructions, explicit non-goals, acceptance checks, verification evidence, handoff notes, and concrete feedback about whether any of that helped.

## Suggested pilot

1. Copy `AGENTS.md` into a low-risk repo.
2. Replace bracketed placeholders with your actual project facts.
3. Delete any section that would not change agent behavior.
4. Run one small coding-agent task.
5. Use `context-discipline-checklist.md` to score whether the run became easier to review or resume.

A useful pilot should improve at least one of these:

- the agent finds relevant files and commands sooner,
- the plan is easier to review before code changes,
- skipped tests/checks are explicit instead of hidden,
- the final response gives clearer evidence,
- a future session can resume without rereading the full chat.

## Limits

This will not guarantee correct code, replace human review, or make every coding tool behave identically. It also is not external validation of a paid product. Treat it as a small experiment you can run on one repo.

## Feedback questions

If you try it, useful feedback is concrete. If this is a GitHub repo, you can use the included issue template (`.github/ISSUE_TEMPLATE/agent-run-feedback.md`) and keep private details out.

- What was the last AI-agent run that wasted more than 30 minutes?
- Did this skeleton help prevent context drift, missing checks, or bad handoff?
- Which section was useful enough to keep?
- Which section felt like process bloat?
- Would a fuller kit of templates, adapters, and worked examples be useful, or should this stay free?

## Free vs paid boundary

The free sample gives away the article, checklist, and compact repo operating-file skeleton. A possible fuller kit would include more complete planning, verification, handoff, postmortem, and tool-specific adapter files plus worked examples. No checkout or payment link is included in this draft.
