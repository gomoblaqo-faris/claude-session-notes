# Session Notes Setup

Copy this file to `~/.claude/rules/session-notes.md`.

A rule is loaded into context on **every** session, in every project, before you type
anything. That is why the session-start instruction lives here and not in the skill —
a skill's body only loads once something invokes it, so it cannot ask to be invoked.
The rule gets the log read; the skill (`claude-skill/session-notes/SKILL.md`) does the work.

---

## Trigger phrases

**Primary command — "update note" / "update notes" / "update the notes".**

This is the one command. It works in any project, in any state, with no prior setup:

- No `notes/` directory yet → create it, create today's file, create the symlink, then write the log.
- Symlink stale (points at an older date) → roll forward, carry Pending and Blocked, then write the log.
- Already current → just write the log.

Never respond to "update note" by saying setup is required first. The skill at
`~/.claude/skills/session-notes/SKILL.md` is installed globally and applies to every
project immediately; setup *is* step one of the command, not a prerequisite for it.

Every "you must run setup first" is a place the habit dies. Answer a tired 1am request
with a prerequisite and the terminal closes with the session unsaved.

Also treat any of these as the same request:
- "log this session" / "save session" / "note this down before I quit"
- "setup session note" / "setup note" / "setup session notes" / "setup session logging"
- "session continuity" / "track progress across sessions"

...treat it as a request to create or update the session log in the **current project's
root directory**. No further confirmation needed — this is the established default.

## What to install

Source template: `CLAUDE.md.tmpl` from this repository. Adapt it with these
project-independent rules:

1. **Filename convention:** dated log files are `note-YYYY-MM-DD.md`. The `note-` prefix
   describes the file's purpose rather than the tool that wrote it — these files are read
   by humans too, and may outlive the tooling.
2. **Symlink convention:** `SESSION_LOG.md` always symlinks to today's `note-<date>.md`.
3. **Location:** all logs live in `<project-root>/notes/`. The CLAUDE.md lives at
   `<project-root>/CLAUDE.md`.

## Files to create

```
<project-root>/
├── CLAUDE.md                            # Project conventions + session-log setup section
└── notes/
    ├── SESSION_LOG.md -> note-<date>.md   # symlink
    └── note-<date>.md                     # today's dated log
```

**Add `notes/` to `.gitignore` before writing the first note.** Session logs collect
client names, staff names, production details and half-formed reasoning. Doing this while
the folder is still empty costs nothing; doing it later does not remove anything already
in history.

## CLAUDE.md content

Adapt the sample template to the project's actual tech/context (e.g., for a Go service:
`go test`, for a document repo: `pandoc`), then include a **Session Notes Management**
section. In that section, the setup commands must use `note-`:

```bash
mkdir -p notes
touch notes/note-$(date +%Y-%m-%d).md
ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
```

And the rollover block:

```bash
touch notes/note-YYYY-MM-DD.md
rm notes/SESSION_LOG.md
ln -s note-YYYY-MM-DD.md notes/SESSION_LOG.md
```

## Today's note initial content

Populate `note-<today>.md` with the session template from the sample (Current Task /
Completed / Pending / Blocked / Files Modified / Key Decisions / Resume Instructions).
Fill in real context from the conversation so far if there is any; otherwise leave section
stubs ready for updates.

A first "update note" should end with a real, populated log file — not an empty scaffold
and a prompt asking what to do next. A perfect empty template that nobody fills in is how
this pattern fails.

## On subsequent session starts

1. Read `notes/SESSION_LOG.md` at the start of every session.
2. If today's date > the log's "Last Updated" date, roll forward: create a new
   `note-<today>.md`, `rm` and re-create the symlink, and carry over the `Pending` and
   `Blocked` sections as a starting checklist.
3. If same day, keep appending to the existing log.

The word doing the work in step 1 is **every**. Not "if relevant" — a conditional read
gets skipped in exactly the session where you had forgotten there was anything to load.

## Maintenance

Check periodically that `notes/SESSION_LOG.md` actually resolves. A dangling symlink and
a project that never used session notes look identical from the inside: the session simply
starts cold and says nothing about it.

```bash
find . -name SESSION_LOG.md -type l ! -exec test -e {} \; -print
```
