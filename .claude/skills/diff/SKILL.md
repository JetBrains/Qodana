---
name: diff
description: Show what changed in the Qodana YouTrack project (QD) over a time window (default "since yesterday") — resolved/closed, reopened, and newly created issues with their status changes — while filtering out bulk-relink noise. Use when asked what changed/what's new since yesterday/last N days, for a daily changelog, or a diff of QD issue statuses between two dates.
---

# diff — Qodana YouTrack change report

Report the status changes in the Qodana project on YouTrack (project key **QD**) over a time
window. Default window is **since yesterday** (calendar: yesterday 00:00 → now); accept an
explicit range or "last N days" if the user gives one.

## Tools

Use the YouTrack MCP tools (load their schemas with `ToolSearch` first if needed):
- `mcp__claude_ai_YouTrack__search_issues` — YouTrack query language.
- `mcp__claude_ai_YouTrack__get_issue` / `get_issue_comments` — only to explain a specific change in depth.

Determine "today" at runtime (e.g. `date -u`) before building date ranges; convert "yesterday"/
"last N days" to concrete `YYYY-MM-DD` bounds.

## Procedure

1. **Resolved/closed in the window** (the cleanest status change) — run:
   `project: QD resolved date: <from> .. <to> sort by: updated desc`
   Request custom fields `["Type", "State", "Assignee", "Product"]`. Page until `hasNextPage` is false.
   These are definitive (driven by `resolvedAt`): each is a transition to Done / Obsolete / Won't fix / Duplicate, etc.

2. **All updated in the window** — run:
   `project: QD updated: <from> .. <to> sort by: updated desc`
   Page through results. From this set, derive:
   - **Newly created** — `createdAt` falls inside the window (report with current/initial State).
   - **Reopened** — current State is `Reopened`.
   - **Candidate in-flight moves** — items whose State is an active/verification stage
     (`In progress`, `Reviewing`, `Design review`, `Waiting for QA`, `In Testing`) — report
     cautiously (see caveat; the API doesn't prove the exact transition).

3. **Detect bulk-edit noise** — clusters of issues sharing a near-identical `updatedAt`
   timestamp (same minute) are usually mass re-links/parent changes triggered by a newly
   created meta-issue or a taxonomy cleanup, **not** status changes. Identify the trigger
   (the new meta/epic created at that timestamp) and **exclude** these from the change lists,
   but mention them in a short "bulk edits" note for transparency.

## Output format

- **✅ Resolved / closed (N)** — group by product/theme; show `QD-XXXX — summary → <State>` (e.g. → Done, → Obsolete).
- **🔄 Reopened (N)** — if any.
- **🆕 Newly created (N)** — `QD-XXXX — summary — <initial State> (Product)`.
- **⚠️ Bulk edits (not real status changes)** — one short paragraph naming the trigger issue and the affected cluster, excluded from the above.
- Link issues as `https://youtrack.jetbrains.com/issue/QD-XXXX` when useful; state the exact window covered.

## Important caveats (always state these)

- YouTrack's search API **does not expose full state-transition history**, so this skill can
  reliably report **resolutions, reopens, and creations** (from `resolvedAt` / `createdAt` /
  current `State`), but mid-pipeline moves (e.g. → In Testing, → Waiting for QA) cannot be
  definitively distinguished from other edits — label them as candidates, not confirmed transitions.
- The search API **paginates without totals**; page through all results in the window rather than relying on the first page.
- Work only from real YouTrack data — never invent issues or changes.
- Offer to save the result as a dated changelog file, or to narrow to one product area.
