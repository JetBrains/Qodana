---
name: qodana-status-overview
description: Produce a current "what's going on now" status overview of the Qodana YouTrack project (QD) by querying active issues across in-flight statuses and grouping them by lifecycle stage and theme. Use when asked what's happening now in Qodana, for a status/standup snapshot, release-progress check, or a breakdown of QD issues by status.
---

# Qodana status overview

Generate a snapshot of what is currently happening in the Qodana project on YouTrack
(project key **QD**), organized so a reader immediately understands the state of play.

## Tools

Use the YouTrack MCP tools (load their schemas first with `ToolSearch` if not already available):

- `mcp__claude_ai_YouTrack__get_issue_fields_schema` — enumerate the project's `State` values.
- `mcp__claude_ai_YouTrack__search_issues` — fetch issues (YouTrack query language).
- `mcp__claude_ai_YouTrack__get_issue` — only if you need to explain a specific issue in depth.

## The QD status vocabulary (lifecycle stages)

Group the raw `State` values into these buckets — this grouping is the backbone of the report:

- **Intake / triage** (not started): `Submitted`, `Auto triage`, `To be discussed`, `Backlog`, `Open`, `Reopened`
- **Active development**: `In progress`, `Design review`, `Reviewing`
- **Verification** (code done, being checked): `Waiting for QA`, `In Testing`, `Acceptance Testing`
- **Completed**: `Done`, `Closed`
- **Closed without a fix / terminal**: `Can't reproduce`, `Duplicate`, `Incomplete`, `Won't fix`, `Obsolete`, `Wait for reply`, `As designed`, `Answered`

Re-run the schema tool to confirm the list is current before relying on it — states change over time.

## Procedure

1. **Confirm the status list** with `get_issue_fields_schema` (projectKey `QD`).
2. **Pull the active pipeline** — run these searches, each `sort by: updated desc`, and request
   the custom fields `["Type", "State", "Assignee", "Product"]`:
   - `project: QD State: {In progress} sort by: updated desc`
   - `project: QD State: {Waiting for QA}, {In Testing}, {Acceptance Testing}, {Design review}, Reviewing sort by: updated desc`
   - `project: QD State: Submitted, {To be discussed}, {Auto triage} sort by: updated desc`
   - Optionally, recent movement overall: `project: QD updated: -7d sort by: updated desc`
     (if a `#Unresolved` filter returns nothing, drop it — that combination can fail).
3. **Note recency** — check the `updatedAt` of the results so you can state the window the
   snapshot covers (e.g. "all updated in the last 5 days").
4. **Group and theme** — within each lifecycle bucket, cluster issues by `Product` / subject
   (e.g. OpenGrep/PQC/DFA security engine, Cloud FE/BE, Code Provenance, telemetry/Diogen,
   analytics) and surface the dominant workstreams, citing issue IDs.

## Output format

- Lead with the **status vocabulary grouped by lifecycle stage** (the list the user can scan).
- Then **"What's going on now," one section per active bucket** (In progress / Verification /
  Intake), each with its dominant themes and representative `QD-XXXX` issues (with summaries).
- End with a **one-line read** of the overall center of gravity (e.g. which release push and
  which product areas dominate).
- Reference issues as `QD-XXXX — summary (State, Assignee)`; link as
  `https://youtrack.jetbrains.com/issue/QD-XXXX` when useful.

## Important caveats (always state these)

- The search API **paginates without totals**, so exact project-wide counts per status are not
  available cheaply. Report active buckets as "20+" (when `hasNextPage` is true) rather than
  inventing precise counts, and say the figures reflect the most recently updated issues.
- Work only from real YouTrack data — never invent issues or statuses.
- Offer to save the result (e.g. `status-overview.md`) or drill into one bucket.
