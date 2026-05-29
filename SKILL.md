---
name: context-persistence
description: Persist project context across Claude Code conversations. Use this skill when the user says "save context", "remember this", "keep this in memory", "save to memory", "save decisions", "persist context", or at the end of a productive conversation to capture key decisions and architecture changes. Also triggers when the user asks to "summarize what we did" or "update project memory". Covers both Chinese and English triggers like "保存上下文", "记住这个", "写入记忆", "保存决策".
---

# Context Persistence

Maintain project knowledge across conversations by extracting key information and writing it to persistent files.

## Why this matters

Every conversation with Claude Code starts fresh. Without persistence, decisions made in one session are lost in the next. This skill bridges that gap by systematically capturing what matters and writing it to files that future sessions automatically load.

## What to capture

Not everything is worth saving. Apply this filter:

**Save:**
- Decisions with reasoning (why X over Y)
- Non-obvious constraints or business rules
- User preferences (language, style, workflow)
- Architecture choices that affect future work
- Unfinished tasks and known issues
- Environment setup that was hard to figure out

**Skip:**
- Information derivable from code (file structure, APIs, naming)
- Temporary debugging context
- Things already in CLAUDE.md or README
- Generic best practices

## Workflow

### Step 1: Locate the project root

Walk up from the current working directory looking for: `.git`, `CLAUDE.md`, `package.json`, `pom.xml`, `build.gradle`, `Cargo.toml`, `go.mod`, `pyproject.toml`.

If no project root exists, ask the user where to save. Never assume.

### Step 2: Extract and categorize

Review the conversation and group findings into categories:

| Category | File prefix | Type |
|----------|------------|------|
| Architecture decisions | `decision_` | project |
| User preferences | `user_` | user |
| Corrections / feedback | `feedback_` | feedback |
| External references | `ref_` | reference |
| Pending work | `pending_` | project |

### Step 3: Write memory files

For each finding, create a file in `<project-root>/memory/`:

```markdown
---
name: <short_identifier>
description: <one-line summary for future relevance matching>
type: <user|feedback|project|reference>
---

<content>
```

For `project` and `feedback` types, use this structure:
```
<Rule or fact>
**Why:** <motivation — constraint, incident, preference>
**How to apply:** <when/where this kicks in>
```

### Step 4: Update MEMORY.md index

`<project-root>/memory/MEMORY.md` is the index. Each entry is one line:

```markdown
- [Title](file.md) — one-line hook
```

Keep it under 200 lines. If an existing entry can be updated instead of creating a new file, update it.

### Step 5: Update CLAUDE.md (conditional)

Only touch CLAUDE.md when:
- A new **stable** convention was established (not a one-off decision)
- Architecture changed in a way that impacts all future work
- New build/test/deploy commands were introduced

If CLAUDE.md doesn't exist, ask the user before creating. Not every project needs one.

### Step 6: Report

Show what was saved, updated, and skipped:

```
Saved:
- memory/decision_caching.md — chose Redis for session storage
- memory/user_prefs.md — prefers Chinese comments

Updated:
- memory/MEMORY.md (+2 entries)

Skipped:
- CLAUDE.md (no stable changes)
```

## Duplicate detection

Before creating a new file, check if an existing memory file covers the same topic. If yes, update it instead of creating a duplicate. Match by semantic meaning, not exact wording.

## Language

Match the conversation language. If the user spoke Chinese, write memories in Chinese. If English, write in English. The frontmatter fields (name, description, type) always stay in English for consistency.

## Integration with Claude Code memory system

This skill works with Claude Code's built-in auto-memory at `~/.claude/projects/<project>/memory/`. The project-level `memory/` directory created by this skill is separate and lives inside the project repo — it's meant to be version-controlled and shared with the team.

If the user says "save this globally" or "remember for all projects", write to `~/.claude/CLAUDE.md` instead of the project memory.
