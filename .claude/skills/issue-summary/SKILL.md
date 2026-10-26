---
name: issue-summary
description: Produce a digestible, human-readable narrative summary of Qodana YouTrack (QD) issues — synthesizing what is actually going on by theme and meaning, not a list of issue numbers and headers. Use when asked to summarize/explain/make sense of a set of QD issues (a change window, a status snapshot, a product area, or a release) in plain prose a non-engineer can follow.
---

# issue-summary — plain-language synthesis of Qodana issues

Turn a set of Qodana YouTrack issues (project key **QD**) into a short, readable summary that
explains **what is going on and why it matters** — in prose, not a catalog. The reader should
understand the situation without clicking a single issue.

## Input

Works on any issue set the user cares about. If the scope isn't given, ask or infer:
- a **change window** (e.g. "since yesterday" — you may reuse the `diff` skill's queries),
- a **status snapshot** (e.g. what's active now — you may reuse `qodana-status-overview`),
- a **product area** (OpenGrep, Cloud, CLI, Code Provenance, …), or
- a **release** (e.g. 263 / 2026.3).

Gather the raw issues with the YouTrack MCP `search_issues` tool (load its schema with
`ToolSearch` if needed), requesting `["Type", "State", "Assignee", "Product"]`. Read enough of
each issue's summary/description (and comments, via `get_issue`, where the substance isn't
obvious from the title) to describe what it actually *is* — not just restate its headline.

## How to write the summary (this is the point of the skill)

Do **not** produce a list of `QD-XXXX — title` lines. Instead:

1. **Open with the big picture** — one short paragraph: what phase the team is in and the
   overall thrust of the activity (e.g. "final grind before the 263 release — mostly
   stabilizing built work while a few new worries surfaced").
2. **Cluster by theme and explain the meaning** — group related issues into a few narrative
   buckets (e.g. "infrastructure hardening", "getting severity right", "new worries"). For each,
   explain in plain language *what the problem was, what changed, and why it matters to users or
   the release* — synthesize across issues rather than enumerating them.
3. **Translate jargon** — render technical specifics in human terms (e.g. "a bug where the CLI
   unpacked a broken install and ran anyway", not "ignores tar exit code"). Cite issue IDs
   sparingly and inline, in parentheses, as supporting evidence — never as the backbone.
4. **Call out what's newly worrying** — surface the items that still need attention before they
   become blockers, and say why they matter (e.g. rule false positives undercut the linter's
   core quality promise).
5. **Flag misleading signals** — if bulk re-links or mass edits inflate the apparent activity,
   explain the illusion so the reader isn't misled.
6. **End with a one-sentence takeaway** — the whole situation compressed into a single line.

Tone: clear, calm, explanatory — understandable by a non-engineer (PM, writer, manager). A
light narrative framing is fine if it aids understanding, but clarity and accuracy come first;
never sacrifice correctness for storytelling.

## Guardrails

- Work only from real YouTrack data — never invent issues, states, or outcomes.
- Prefer substance over coverage: it is better to explain the few things that matter than to
  mention everything.
- Distinguish confirmed facts (resolutions, creations) from inferred ones; don't overstate
  mid-pipeline transitions the API can't prove.
- Offer to save the summary to a dated file, or to go deeper on any one theme.
