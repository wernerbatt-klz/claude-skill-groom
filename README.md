# claude-skill-groom

A [Claude Code](https://claude.ai/code) skill for interactive Jira backlog grooming.

Fetches all backlog items from a Jira project, applies staleness and relevance heuristics to categorise them into action buckets (close, merge, validate, refine, keep), then walks through each item one at a time for interactive decisions.

## Setup

1. Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p .claude/skills/groom
cp SKILL.md .claude/skills/groom/
```

2. The skill uses [Atlassian MCP](https://www.npmjs.com/package/mcp-remote) via `mcporter` for Jira access. You'll need that configured separately.

3. Create a `sessions/` directory alongside `SKILL.md` to store grooming session logs (these are local, not part of the skill itself).

## Usage

```
/groom
```

Or just ask Claude to groom a backlog:

- "groom the LAF backlog"
- "clean up the LAF project"
- Paste a Jira board URL

## What it does

1. Fetches all backlog items (handles pagination)
2. Enriches with parent epic status, reporter, comment activity, age
3. Categorises into action buckets using heuristics
4. Presents a triage summary
5. Walks through each item one at a time
6. Executes decisions (cancel with reason, tag reporter, recommend merge)
7. Tracks progress

## Heuristics

The skill flags items for closure when:
- Parent epic is Cancelled or Done
- No description and 6+ months old
- Retro action items sitting in an engineering backlog
- Superseded by newer, better-scoped tickets
- CI/tooling nice-to-haves never prioritised after 6+ months
- Exploratory spikes the project has moved well beyond

It flags items for merging when:
- Multiple tickets cover the same scope
- Near-identical tickets across endpoints
- Sequential steps that should be one ticket with a checklist
- 3+ tasks that are clearly one unit of work

## Session logs

The skill supports reviewing previous grooming sessions stored in `sessions/<PROJECT>-<DATE>.md`. These track what was cancelled, deferred, or left unfinished so you can pick up where you left off.

Session logs are local to your project and should not be committed to this repo (they contain project-specific details).
