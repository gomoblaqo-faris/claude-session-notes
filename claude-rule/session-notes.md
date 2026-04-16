# Session Notes Setup

Copy this file to `~/.claude/rules/session-notes.md` so Claude Code recognizes setup phrases in any project.

---

## Trigger phrases

When the user says any of:
- "setup session note"
- "setup note"
- "setup session notes"
- "setup session logging"
- "adopt CLAUDE-sample" / "adopt ~/Mobile/CLAUDE-sample.md"

...treat it as a request to install the session-logging pattern below in the **current project's root directory**. No further confirmation needed.

## What to install

Adapt the project's CLAUDE.md to include a Session Notes Management section, and create:

```
<project-root>/
├── CLAUDE.md                            # Project conventions + session-log instructions
└── notes/
    ├── SESSION_LOG.md -> note-<date>.md   # symlink
    └── note-<date>.md                     # today's dated log
```

## Conventions

1. **Filename:** dated log files are `note-YYYY-MM-DD.md` (NOT `claude-YYYY-MM-DD.md`).
2. **Symlink:** `SESSION_LOG.md` always points to today's note.
3. **Location:** all logs in `<project-root>/notes/`.
4. **Scope:** each invocation affects only the current project. Do not touch other projects' notes.

## Commands

Setup:
```bash
mkdir -p notes
touch notes/note-$(date +%Y-%m-%d).md
ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
```

Daily rollover:
```bash
touch notes/note-$(date +%Y-%m-%d).md
rm notes/SESSION_LOG.md
ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
```

## Initial note content

Populate `note-<today>.md` with the standard session template (Current Task / Completed / Pending / Files Modified / Key Decisions / Resume Instructions). Fill in real context from the current conversation if there is any; otherwise leave section stubs.

## On subsequent session starts

1. Read `notes/SESSION_LOG.md` at session start.
2. If today's date > the log's "Last Updated" date, roll forward (new dated file, re-symlink) and carry over the `Pending` section as a starting checklist for today.
3. If same day, keep appending to the existing log.
