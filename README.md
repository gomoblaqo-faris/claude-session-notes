# Claude Code Session Notes

A lightweight session-log pattern for [Claude Code](https://claude.com/claude-code) that preserves context across conversations.

Every session starts from nothing. You spend the first twenty minutes re-explaining which branch is real, what you already ruled out, and why the migration can't just be run. This fixes that with a folder and two words.

Each day gets its own dated note file. A `SESSION_LOG.md` symlink always points to the current day, giving Claude a stable path to read at every session start while keeping daily history as separate files.

```
your-project/
├── CLAUDE.md                            # Project conventions + session-log instructions
├── .gitignore                           # must contain notes/
└── notes/
    ├── SESSION_LOG.md -> note-YYYY-MM-DD.md   # symlink (always current)
    └── note-YYYY-MM-DD.md                      # dated session files
```

## One command

Say **"update note"**. That's the whole interface.

```
no notes/ folder?        → create it, create today's file, symlink it, write the log
symlink on an old date?  → roll it forward, carry Pending and Blocked, write the log
already current?         → write the log
```

There is no setup step, no init, no scaffold to remember. Every "you must run setup first" is a place the habit dies — answer a tired 1am request with a prerequisite and the terminal closes with the session unsaved.

## Install

Two files, both global. Copy them once and the pattern works in every project on the machine.

```bash
# The skill — does the work
mkdir -p ~/.claude/skills/session-notes
cp claude-skill/session-notes/SKILL.md ~/.claude/skills/session-notes/SKILL.md

# The rule — optional, but see below
cp claude-rule/session-notes.md ~/.claude/rules/session-notes.md
```

### Why both

They are not redundant. The difference is *when they load*:

| | loads | can it trigger itself? |
|---|---|---|
| **Rule** | every session, always, before you type | — it *is* the trigger |
| **Skill** | on demand; only its `description` is in context until invoked | no |

The session-start instruction — *read the log* — has to be in something already loaded. A skill can't ask to be invoked. So the rule gets the log read, and the skill does the work once something asks.

If you skip the rule, put the pointer in each project's `CLAUDE.md` instead (it's in `CLAUDE.md.tmpl`). One of the two has to be true, or your notes just sit there unread.

### Manual setup, no global install

```bash
cp /path/to/claude-session-notes/CLAUDE.md.tmpl ./CLAUDE.md
mkdir -p notes
echo "notes/" >> .gitignore
touch notes/note-$(date +%Y-%m-%d).md
ln -s note-$(date +%Y-%m-%d).md notes/SESSION_LOG.md
```

## Gitignore the folder first

**Before you write the first note.** While it's empty and the decision costs nothing.

Session logs collect client names, staff names, production details and half-formed reasoning — the things you'd never put in a repo. That's the entire reason the pattern is useful, and it only holds if committing them is impossible. `git rm --cached` later stops the bleeding but does not remove anything already in history.

## The sections that earn their place

- **Completed** stops the enthusiastic rebuild of something finished last week.
- **Pending** is the to-do list that survives death. A task nobody wrote down doesn't get rediscovered, because nobody knows to look for it.
- **Blocked** is the section with no other home. Dead ends aren't in the code — you don't commit your failures — and aren't in git history for the same reason. If nobody records "this doesn't work, here's why," the next session tries it again, in perfectly good faith, from zero, forever.
- **Key Decisions** holds the *why*. "Switched to Postgres" is a diary entry. "Chose Postgres over SQLite because we need concurrent writers" wins an argument with a future session.
- **Resume Instructions** is the actual product. Write it for a stranger — in about eight hours, that's you. Name the half-finished file. Name the failing test. "Continue the refactor" is a mood, not an instruction.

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

## Blocked
- [What isn't moving, and what it's waiting on]
- [Approach that was tried and does NOT work — and why]

## Files Modified (This Session)
| File | Changes |
|------|---------|
| path/to/file | Description |

## Key Decisions
1. **Decision:** Rationale

## Resume Instructions
[Context and next steps]
```

See `CLAUDE.md.tmpl` for the full version installed into new projects.

## Maintenance

A dangling symlink and a project that never used session notes look **identical from the inside**. The session just starts cold and says nothing. Check yours resolve:

```bash
find . -name SESSION_LOG.md -type l ! -exec test -e {} \; -print
```

Then check nothing leaked:

```bash
git ls-files | grep 'notes/note-'
```

## What this doesn't do

A note is not a transcript. It drops the reasoning, the wrong turns, and the shape of the thing you were holding in your head — roughly 95% of the session by volume.

What survives is the conclusions, which is the part you'd otherwise pay full price to work out again. The goal was never a longer session. It's being able to stop, sleep for three days, and pick up the part that mattered.

## Layout

```
claude-skill/session-notes/SKILL.md   the skill — canonical procedure
claude-rule/session-notes.md          the rule — always-loaded trigger
CLAUDE.md.tmpl                        per-project template
```

If the rule and the skill ever disagree, the skill is canonical.

## License

MIT — see [LICENSE](LICENSE).
