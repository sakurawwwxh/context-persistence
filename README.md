# Context Persistence

A Claude Code skill that persists project context across conversations.

## What it does

When a productive conversation ends, this skill:
1. Extracts key decisions, preferences, and pending work
2. Writes structured memory files to the project's `memory/` directory
3. Updates the `memory/MEMORY.md` index
4. Optionally updates `CLAUDE.md` with stable conventions

## Installation

### As a Slash Command (project-level)

Copy `.claude/commands/save-context.md` to your project's `.claude/commands/` directory.

Then use `/save-context` in any conversation to persist context.

### As a standalone Skill

Copy `SKILL.md` to your Claude Code skills directory, or use it directly by referencing the file.

## Usage

```
/save-context
```

Or tell Claude naturally:
- "save context"
- "remember this"
- "保存上下文"
- "记住这个决策"

## File structure

```
your-project/
├── CLAUDE.md              # Stable project conventions (optional)
├── memory/
│   ├── MEMORY.md          # Index of all memory files
│   ├── decision_*.md      # Architecture decisions
│   ├── user_*.md          # User preferences
│   ├── feedback_*.md      # Corrections and feedback
│   ├── pending_*.md       # Unfinished work
│   └── ref_*.md           # External references
```

## License

MIT
