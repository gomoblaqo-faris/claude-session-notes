# Claude Code Session Notes

A lightweight session-log pattern for [Claude Code](https://claude.com/claude-code) that preserves context across conversations.

Each day gets its own dated note file. A `SESSION_LOG.md` symlink always points to the current day, giving Claude a stable path to read on every session start while still keeping daily history as separate files.

```
your-project/
├── CLAUDE.md                            # Project conventions + session-log instructions
└── notes/
    ├── SESSION_LOG.md -> note-YYYY-MM-DD.md   # symlink (always current)
    └── note-YYYY-MM-DD.md                      # dated session files
```

## Why

- **Context preservation.** No re-explaining project state on every new conversation.
- **Progress tracking.** Each session ends with Completed / Pending / Key Decisions.
- **Clean resume.** Open a new session, read `notes/SESSION_LOG.md`, and pick up where you left off.
- **History preserved.** Old dated notes stay around — you can grep *when* a decision was made or *why*.

## Install

### For Claude Code users (recommended)

Copy the rule file once, and Claude will handle setup in any project from then on:

```bash
cp claude-rule/session-notes.md ~/.claude/rules/session-notes.md
```

Now in any project, saying **"setup note"**, **"setup session note"**, or **"adopt CLAUDE-sample"** will trigger Claude to install the pattern without further confirmation.

### Manual setup (any project)

From inside a project directory:

```bash
# 1. Drop the CLAUDE.md template at the project root
cp /path/to/claude-session-notes/CLAUDE.md.tmpl ./CLAUDE.md

# 2. Create the notes directory + today's file + symlink
mkdir -p notes
touch notes/note-$(date +%Y-%m-%d).md
ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
```

## Daily workflow

1. **Start of session.** Claude reads `CLAUDE.md`, then `notes/SESSION_LOG.md` for current state.
2. **During work.** Update `notes/SESSION_LOG.md` with completed tasks, pending items, key decisions.
3. **End of session.** Ensure the `Resume Instructions` block is clear for next time.
4. **New day.** Roll the symlink forward:
   ```bash
   touch notes/note-$(date +%Y-%m-%d).md
   rm notes/SESSION_LOG.md
   ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
   ```

## Session log template

```markdown
# Project Session Log
## Last Updated: YYYY-MM-DD

## Current Task
[What you're working on]

## Completed
- [x] Task 1

## Pending
- [ ] Task 2

## Files Modified (This Session)
| File | Changes |
|------|---------|
| path/to/file | Description |

## Key Decisions
1. **Decision:** Rationale

## Resume Instructions
[Context and next steps]
```

See `CLAUDE.md.tmpl` for the full version that gets installed into new projects.

## License

MIT — see [LICENSE](LICENSE).
