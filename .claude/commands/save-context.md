# Save Context

Review the current conversation and persist important context for future sessions.

## What to extract

Scan the conversation for:

1. **Key decisions** — architecture choices, technology selections, design patterns agreed upon
2. **Architecture changes** — new modules, refactored structures, changed dependencies
3. **User preferences** — coding style, workflow habits, tool choices
4. **Unfinished work** — pending tasks, known issues, TODO items
5. **Important facts** — non-obvious constraints, business rules, environment details

Skip anything that can be derived from reading the code (file structure, function names, imports). Only save what would be lost if the conversation ended.

## Step 1: Identify the project root

Find the nearest parent directory that contains a `CLAUDE.md`, `package.json`, `pom.xml`, `build.gradle`, `.git`, or similar project marker. Use that as the project root.

If no project root is found, ask the user where to save.

## Step 2: Update memory files

Create or update `<project-root>/memory/` with the following structure:

### memory/MEMORY.md (index file)

Keep it concise — one line per entry, under 200 lines total:

```markdown
# Memory Index

- [Decision: use Redis for caching](decision_caching.md) — chose Redis over in-memory cache, 2024-01-15
- [User preference: Chinese comments](user_prefs.md) — code comments in Chinese, 2024-01-15
- [Pending: refactor auth module](pending_auth_refactor.md) — JWT to OAuth2 migration planned, 2024-01-15
```

### Individual memory files

Create separate files for each topic:

```markdown
---
name: decision_caching
description: Chose Redis over in-memory cache for session storage
type: project
---

## Decision
Use Redis for session caching instead of in-memory cache.

## Why
Need to support multiple server instances. In-memory cache doesn't share across processes.

## Date
2024-01-15
```

Use these types:
- `user` — user preferences and role info
- `feedback` — corrections and confirmations about approach
- `project` — decisions, plans, ongoing work
- `reference` — pointers to external resources

## Step 3: Update CLAUDE.md (only if needed)

Only update the project's `CLAUDE.md` if:
- There are new stable conventions (not temporary decisions)
- Architecture changed in a way that affects future work
- New commands or workflows were established

If CLAUDE.md doesn't exist yet, ask the user before creating it.

## Step 4: Report what was saved

List what was saved:

```
Saved 2 new memory files:
- memory/decision_caching.md — Redis for session storage
- memory/user_prefs.md — Chinese code comments

Updated:
- memory/MEMORY.md (added 2 entries)

Skipped:
- CLAUDE.md (no stable architecture changes)
```

## Language

Follow the user's language. If the conversation was in Chinese, write memory files in Chinese. If in English, write in English.
