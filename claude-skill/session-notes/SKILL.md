---
name: session-notes
version: 1.2.0
description: |
  Maintain dated session log files (notes/note-YYYY-MM-DD.md) with a
  SESSION_LOG.md symlink for context continuity across Claude Code conversations.
  PRIMARY TRIGGER: "update note" / "update notes" / "update the notes" — a single
  command that handles everything, whatever state the project is in: creates
  notes/ and the symlink if missing, rolls the symlink forward if it's a new day,
  then writes the current session's state into today's file. NO SEPARATE SETUP
  STEP IS EVER NEEDED — never ask the user to run setup first, just do it.
  Also fires on "setup session notes", "setup session log", "setup notes",
  "session continuity", "track progress across sessions", "create session log",
  "log this session", "save session", "note this down before I quit", or any
  request to resume work cleanly in the next conversation. Also use when starting
  a new day in a project that already has a notes/ directory and the symlink
  needs to roll forward to today's file.
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
---

# Session Notes

Dated session logs let Claude pick up project context cleanly across conversations. The pattern is two files:

- `notes/note-YYYY-MM-DD.md` — the actual log for that day (renamed each day)
- `notes/SESSION_LOG.md` — a symlink that always points to today's file

Why a symlink? It gives a stable filename to read at session start (`SESSION_LOG.md`) while preserving a dated history (`note-YYYY-MM-DD.md`). Without the symlink you'd have to teach every reader the date format.

The `note-` prefix (not `claude-`) is intentional: it describes the file's purpose (session notes) rather than the tool that wrote it. Humans may read these files too, and they may outlive the tooling.

---

## One command: "update note"

**The skill lives in `~/.claude/skills/`, so it is available in every project immediately. There is no per-project installation. A brand-new directory needs no setup step.**

When the user says **"update note"** (or "update notes", "log this session", "save session", or anything equivalent), run this single flow. Do not ask which case applies, do not ask permission to create the directory, and never reply "you need to run setup first" — detect the state and act.

```
1. Does notes/ exist?
   NO  → mkdir -p notes, create today's note-YYYY-MM-DD.md, create symlink.  [BOOTSTRAP]
   YES → continue.

2. Does notes/SESSION_LOG.md exist and resolve?
   NO / broken → (re)create it pointing at today's file, creating that file if needed.
   YES         → continue.

3. Does the symlink target match today's date?
   NO  → Daily rollover: create today's file, rm + recreate symlink, carry Pending
         forward (and Key Decisions still load-bearing).
   YES → continue. Do NOT roll over twice in one day.

4. Write the current session's state into today's file:
   Current Task, Completed, Pending, Blocked, Files Modified, Key Decisions,
   Resume Instructions. Merge with what's already there — never blank-overwrite
   a file that has content.

5. Confirm to the user in one line what happened, e.g.
   "Created notes/ and logged this session to note-2026-07-22.md"
   "Rolled forward to note-2026-07-22.md and logged this session"
   "Updated note-2026-07-22.md"
```

Steps 1–3 are the same regardless of which phrase the user used. The only difference between "first time in a new project" and "hundredth update on an old one" is how many of the early steps do any work.

**On session start** (as opposed to an explicit update request): if `notes/SESSION_LOG.md` exists, read it before doing anything else, and run steps 2–3 so the log you're reading is today's. Don't bootstrap unprompted in a project that has never used session notes — only an explicit request creates `notes/` for the first time.

If the user asks for the template only, output the **Session log template** section without touching the filesystem.

---

## Bootstrap (step 1 — automatic, not a user-facing step)

This is what "update note" does on its own when `notes/` is missing. It is never something the user has to run, ask for, or be told about in advance. Run it from the project root and carry straight on to writing the log:

```bash
mkdir -p notes
DATE=$(date +%Y-%m-%d)
touch "notes/note-${DATE}.md"
ln -s "note-${DATE}.md" "notes/SESSION_LOG.md"
```

Then write the **Session log template** (below) into `notes/note-${DATE}.md`, filling in any context you already know from the current conversation (Current Task, recent file changes, decisions). Leave unknown sections as stubs — they'll get filled in as work happens.

A first "update note" in a fresh project should therefore end with a real, populated log file — not an empty scaffold and a prompt asking what to do next.

If the project has a `CLAUDE.md`, add a short pointer so Claude reads the log at session start:

```markdown
## Session Notes

Read `notes/SESSION_LOG.md` at the start of every session for current task and pending work.
On a new day, see `~/.claude/skills/session-notes/SKILL.md` for the rollover procedure.
```

If no `CLAUDE.md` exists and the user wants Claude to auto-read the log, offer to create a minimal one — but don't create one unsolicited.

---

## Daily rollover (new day, project already set up)

When `notes/SESSION_LOG.md` exists and its target file's date is older than today:

```bash
TODAY=$(date +%Y-%m-%d)
# Skip if today's file already exists (idempotent)
if [ ! -f "notes/note-${TODAY}.md" ]; then
  touch "notes/note-${TODAY}.md"
fi
rm notes/SESSION_LOG.md
ln -s "note-${TODAY}.md" "notes/SESSION_LOG.md"
```

Then **carry over the Pending checklist** from yesterday's file as the starting checklist in today's file. Carry Blocked forward too — a dead end stays dead until something changes, and a blocker nobody re-reads is a blocker the next session walks straight into. Don't carry over Completed items (they're already done) or Files Modified (that section is per-session). Do carry over Key Decisions if they're still load-bearing for current work — otherwise leave them in the previous day's file as history.

Quick way to find the previous day's file:

```bash
ls -1t notes/note-*.md | head -2 | tail -1
```

---

## Session log template

Use this as the starting content for any new `note-YYYY-MM-DD.md`. Fill in real context where you have it; leave stubs where you don't.

````markdown
# Project Session Log
## Last Updated: YYYY-MM-DD

---

## Current Task
[What you're working on right now — one or two sentences]

---

## Completed
- [x] Task 1
- [x] Task 2

---

## Pending
- [ ] Task 3
- [ ] Task 4

---

## Blocked
- [What isn't moving, and what it's waiting on]
- [Approach that was tried and does NOT work — and why, so the next session doesn't retry it]

---

## Files Modified (This Session)
| File | Changes |
|------|---------|
| path/to/file.ts | Description of changes |

---

## Key Decisions
1. **Decision**: Rationale for the decision

---

## Environment Setup
```bash
# Required environment variables
VARIABLE_NAME=value
```

---

## Quick Reference Commands
```bash
# Common commands for this project
```

---

## Resume Instructions
[Context and next steps for continuing work — written so a fresh Claude session can pick up without re-asking the user]

---

*Update this file at the end of each session to maintain continuity.*
````

---

## Maintenance during a session

Update the log as work happens, not only at session end. The most valuable updates:

- **Current Task** — change it as the focus shifts (don't leave a stale "fixing auth bug" in the file when you've moved on to migrations).
- **Files Modified** — add a row each time a non-trivial file is changed. Skip throwaway tweaks.
- **Key Decisions** — log the *why*, not the *what*. "Chose Postgres over SQLite because we need concurrent writers" is useful; "Switched to Postgres" is not.
- **Blocked** — the section with no other home. When you establish that an approach is broken, write it down here with the reason. Dead ends aren't in the code (you don't commit failures) and aren't in git history (same reason), so if nobody records them the next session tries them again in perfectly good faith, from zero, forever. Also log what a task is waiting on — a person, a deploy, an answer.
- **Resume Instructions** — keep this current. If the session ended mid-task, the next Claude needs to know exactly where to pick up, which file is half-done, and what the failing test was.

Pending and Completed are usually maintained as work flows through — promote items from Pending to Completed as they finish.

---

## Common pitfalls

- **Forgetting to update the symlink on a new day.** Reading yesterday's file as if it were today's leads to confused context. Always check `ls -l notes/SESSION_LOG.md` to verify the target's date.
- **Hand-editing the symlink target.** Don't try to `mv` or rewrite the symlink in place — `rm` it and recreate. Many tools don't follow `ln -sf` reliably across filesystems.
- **Putting secrets in the log.** Treat session logs like documentation that may end up in a git repo. Put real env values in `.env` files, not the log.
- **Letting Pending grow unboundedly.** If something has been Pending for a week and isn't getting done, either delete it or move it to a separate `BACKLOG.md`. Stale Pending items pollute the resume context.

---

## Related

This skill complements the optional rule at `~/.claude/rules/session-notes.md`, which recognizes extra setup phrasings and points here for the actual procedure.

The division of labour matters. A **rule is always loaded** — every session, every project, before you type anything — which is where a session-start instruction has to live. A **skill loads on demand**: only its `description` sits in context until something invokes it, so it cannot tell Claude to do anything *before* it is invoked. The rule gets the log read; the skill does the work.

If the two ever disagree, the **skill is canonical** — update the rule to match.
