---
name: groom
description: >
  Backlog grooming for Jira projects. Fetches all items, applies staleness and
  relevance heuristics, categorises into action buckets, then walks through
  each item one at a time for interactive decisions. Use when Werner says
  "groom the backlog", "clean up LAF", or provides a Jira board/project URL
  and asks to review it.
---

# Backlog Groom

Interactive backlog grooming for a Jira project. Fetches all items, triages them using heuristics, then walks through each one at a time for Werner to decide.

## Workflow

### Step 0: Review previous sessions

Check `sessions/` for prior grooming logs for the same project. If one exists:
1. Read it to understand what was already done (cancelled, deferred, left for refinement)
2. Note any **unfinished categories** (e.g. "Merge group not yet walked through", "BAL-Aus block needs strategic decision")
3. Note any **deferred items** waiting on someone (e.g. "LAF-443 waiting on Tomur")
4. Present a brief recap: "Last session on [date] took [project] from X to Y. Unfinished: [categories]. Deferred: [items]."
5. Ask whether to continue where we left off or start fresh

If no previous session exists, skip to Step 1.

### Step 1: Identify scope

Determine the project and filter from the user's input. Common patterns:
- A board URL → extract project key, infer the filter (e.g. board backlog view = non-epic items in Backlog status)
- A project key + explicit filter (e.g. "LAF backlog", "LAF unprioritised")
- Default: `status = Backlog AND hierarchyLevel = 0` (non-epic backlog items)

Confirm the scope and count with the user before proceeding.

### Step 2: Fetch all items

Use `atlassian.searchJiraIssuesUsingJql` via the atlassian-mcp skill. Handle pagination (API returns 10 per page). Save full results to `/tmp/<project>_backlog.json` for reference.

For each item, capture: key, summary, type, priority, status, created date, updated date, description (first 200 chars).

### Step 3: Enrich

For each item, fetch additional context that informs triage:
- **Parent epic status** — if the parent is Cancelled or Done, the child is likely closeable
- **Reporter** — to know who to tag if needed
- **Comment count and last comment date** — signals whether anyone cares
- **Labels** — may indicate external candidates, force assignments, etc.
- **Age** — months since creation and last update

This can be done in bulk by fetching individual issues for items that need it, or by checking parent epics once and applying to all children.

### Step 4: Categorise

Apply these heuristics to sort items into action buckets. Items can only be in one bucket.

#### CLOSE (cancel)
- Parent epic is Cancelled or Done → children are orphaned
- No description AND 6+ months old AND never assigned
- Retro action items or process tasks in an engineering backlog (not engineering work)
- Superseded by newer, better-scoped tickets covering the same work
- Nice-to-have CI/tooling improvements that were never prioritised after 6+ months
- Exploratory spikes from early project phases that the project has moved well beyond

#### MERGE / DEDUPLICATE
- Multiple tickets covering the same scope (one broad, one narrow)
- Near-identical tickets applied across different endpoints or surfaces
- Sequential steps of one piece of work that should be a single ticket with a checklist
- Duplicate child tasks under the same epic
- Overly granular tasks (3+ tasks that are clearly one unit of work)

#### VALIDATE WITH TEAM
- Could plausibly be done already but can't verify from Jira alone
- Depends on a strategic decision that hasn't been made (e.g. "are we still maintaining X?")
- Environment or infra setup tasks where completion may not be tracked in Jira

#### NEEDS REFINEMENT
- Has a clear title but no description or ACs
- Recently created (under 3 months) and part of an active initiative → likely "will be groomed soon"
- Older items with no description → lean towards CLOSE instead

#### DOMAIN BLOCK
- A cluster of items that all depend on a single strategic question (e.g. "is BAL-Aus being wound down?")
- Present as a group with the strategic question, not individually

#### KEEP
- Well-defined, has ACs, aligned to active work streams
- Don't spend time on these during grooming unless priority needs adjusting

### Step 5: Present triage summary

Show a summary table:

```
| Action            | Items | Net effect         |
|-------------------|-------|--------------------|
| Close             | N     | -N                 |
| Merge             | X → Y | -(X-Y)             |
| Validate w/ team  | N     | -? depending        |
| Needs refinement  | N     | stays but flagged   |
| Domain block      | N     | depends on decision |
| Keep              | N     | stays               |
```

Ask which bucket to start with. Default recommendation: Close first (quickest wins), then Validate, then Merge, then Needs Refinement, then Domain Blocks.

### Step 6: Walk through items one at a time

For each item, present:

```
### LAF-XXX — Summary here

- **Created:** Mon YYYY, **last updated:** Mon YYYY
- **Assignee:** Name or Unassigned
- **Reporter:** Name
- **Parent:** KEY — Summary (STATUS) — or None
- **Comments:** N, last from Mon YYYY
- **Description:** First 1-2 sentences or "Empty"

[Why this is in this bucket — 1-2 sentences of reasoning]

**Recommendation: [Close / Merge into X / Tag reporter / Leave]**
```

Wait for Werner's decision before proceeding. Possible decisions:
- **"cancel"** or **"close"** → transition to Cancelled, add reason comment
- **"cancel and next"** → same, then present next item
- **"tag X"** → add comment tagging the person, move to next
- **"next"** or **"skip"** → leave it, move on
- **"leave it"** → keep in backlog, no action
- **"it belongs to X"** → note the relationship, may change recommendation
- **"will be groomed soon"** → skip, it's part of active refinement
- A bulk instruction (e.g. "all children of LAF-170 can get the same treatment") → apply to the group

### Step 7: Execute actions

#### Cancelling
1. Get transitions: `atlassian.getTransitionsForJiraIssue` — find the "Cancelled" transition ID
2. Transition: `atlassian.transitionJiraIssue` with `transition: {"id": "<ID>"}`
3. Add reason comment: `atlassian.addCommentToJiraIssue` with a brief explanation

**Cancel comment format:**
```
Cancelled during backlog grooming (<date>). <reason>.
```

Reasons should be specific:
- "Parent epic LAF-170 was cancelled. Work is no longer planned."
- "No description or ACs after 12+ months. If still needed, raise a fresh ticket with clear scope."
- "Superseded by LAF-XXXX which covers this scope with better detail."
- "Already completed as part of other work."

#### Tagging someone
Use `atlassian.lookupJiraAccountId` to find the account ID, then add a comment with the `[~accountId:...]` mention syntax:

```
@Name — backlog grooming: is this still needed? If so, could you add a description and ACs? If not, we will cancel it. [~accountId:...]
```

#### Merging
Merging is a recommendation, not an automated action. Present which tickets to merge and into what. Werner or the team will do the actual merge in Jira.

### Step 8: Track progress

After each bucket is complete, update the running score:

```
Score so far: 102 → 82 (20 cancelled, 2 waiting on team).
```

Suggest which bucket to tackle next.

## Important rules

- **One item at a time.** Don't batch-present unless Werner asks for it or gives a bulk instruction.
- **Don't cancel tickets without asking.** Always present the recommendation and wait for Werner's decision.
- **Always add a comment when cancelling.** Never cancel silently.
- **Don't leave comments as instructions.** If something can't be done via the API (e.g. "please link this ticket"), tell Werner directly instead.
- **Respect "will be groomed soon".** Items under 3 months old that are part of active initiatives are not stale. Don't push to close them.
- **Use the atlassian-mcp skill** for all Jira interactions. Follow its conventions for colon-delimited syntax, transition objects, etc.
- **Cache transition IDs.** The Cancelled transition ID is usually the same across all items in a project. Fetch it once and reuse.
- **Watch for bulk patterns.** If Werner cancels 3 items from the same parent, proactively ask if all children should get the same treatment.
